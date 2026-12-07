---
name: flutter-design
description: Flutter / Dart を設計・実装・リファクタする時に読む。抽象化と分割・状態の置き場所・Widget・型・境界・エラー・非同期・見た目・テストの判断基準と事例集。
---

# Flutter 設計思想

これは既定値であり、ユーザーの明示的な指示が常に優先する。フレームワークやパッケージが形を規定している場所(Widget のライフサイクル、Riverpod の `build`、go_router の route 定義)はそのパッケージで最も自然な形で書き、自分が設計する境界にここの規則を適用する。説明ではなく判断基準とその理由だけを置く。思考を広げるためのケースライブラリとして使う。

## 1. 調べてから書く

- 自分の知識はカットオフで止まっている。Dart は構文そのものが変わり続け(コンストラクタの書き方、パターン、省略記法)、Riverpod や freezed は major ごとに API が変わる。`pubspec.yaml` の SDK 制約と `pubspec.lock` の版を見て、その版の公式ドキュメントとリリースノートを確認し、使える最新の書き方で書く。
- 優先順: Dart / Flutter 標準 > 公式や Flutter Favorite のパッケージ > モダンで人気があり要件に合うパッケージ > 自作。pub.dev で最新版・公開日・likes・publisher を確認する。利用が極端に少ない、更新が止まっている場合はユーザーに相談する。
- 既定のスタック: 状態は `hooks_riverpod`(`riverpod_generator` でコード生成、`riverpod_lint`)・`flutter_hooks`・`flutter_use`・`provider`。モデルは `freezed`・`json_serializable`。ルーティングは `go_router`・`go_router_builder`。
- hook を自作する前に `flutter_hooks` と `flutter_use` を、Widget を自作する前に Flutter 標準を調べる。
- lint の指摘は直す。`// ignore:` で黙らせない。

## 2. アーキテクチャの姿勢

- レイヤードは意識するがクリーンアーキテクチャほど強くしない。効果(通信・保存・ログ)は葉に、純粋な変換とドメインの規則はモデルとそのメソッドに、配線は Riverpod の provider に置く。それ以上の層は作らない。
- テストのための依存性逆転はしない。`abstract class XRepository` と `XRepositoryImpl` の対は、差し替え先が 1 つしかないのに 2 箇所を保守することになる。Dart はすべてのクラスが暗黙の interface を持つので、テストでは `implements` した fake を Riverpod の override で差し込めば足りる。interface を作るのは実装が実際に複数あるときだけ。
- UseCase クラスをすべての操作に用意しない。単純な取得や保存は Notifier から直接呼ぶ。複数のデータ源をまたぐ手順に名前が要るときだけ作る。API の形とアプリが扱う形が同じ間は、DTO とドメインモデルを分けない。
- マイグレーションはしない。破壊的変更は許容する。
- 差分を小さくするためにコードを書かない。既存コードに継ぎ足さず新しい要件から設計し直す。既存の命名や構造は尊重しすぎず、今の変更で触れる範囲で合わなくなったらリネームや移動を躊躇しない。レビューしやすい小さな変更より、一貫した状態に一気に持っていくことを優先する。
- 設計し直す過程で居場所を失った抽象(呼び出し元が 1 つの helper、そのためだけの引数クラスや enum)は呼び出し元に inline する。行数が減るのは目標ではなく、抽象が要件に追従した兆候。
- 安全寄りに倒さない。型が保証している値への `?.`・`?? ''`・`?? []`、フォールバック、後方互換のための分岐を書かない。エラーを飲み込まず、壊れたら大きく壊す。

## 3. 分割の唯一の基準は抽象化

- 関数・クラス・Widget・hook・provider のすべてで、テストのため、ネストや行数のために分割しない。見た目は可読性に直結せず、本質的でない分割は引数を汚す。抽象化以外の理由で分けなければ粒度は自然に揃う。
- 抽象化とは、切り出したものの名前が「何をするか」の契約になり、使う側が中身を知らずに使えること。名前が手順の要約にしかならず、使う側が中身を意識し続けるなら、それはただの分割。使用箇所の数は無関係で、1 箇所しか使わなくても抽象化はするし、2 箇所で使うだけなら共通化(コード量を減らすこと)であって抽象化ではない。共通化のための分割はせず、重複のまま置く。
- 典型は「知識を持たない抽象」。ドメインの型を一切 import せず、可変部分を引数や型引数で受け取る形にできるもの。例えばページングは、何を取得するかを受け取れば、対象 API を知らない Notifier と Widget になる。
- 似ているが寿命や失敗方針が違うコードは重複させる。共通化すると方針の違いがフラグとして引数に漏れる。
- コンパイラが各分岐を検査できる明示的な列挙は、データ駆動の賢さより良い。例えば enum から表示名への変換は、`Map` で表引きするより `switch` 式で並べる方が、追加時に漏れをコンパイラが指摘する。同型の文が並ぶことは分割の理由にならない。
- `build` が長いことは分割の理由にならない。`_buildHeader()` のような Widget を返すメソッドは作らない。分けるなら Widget クラスにする(`const` にでき、再構築の範囲が切れ、自分の `context` を持つ)。

## 4. クラスと型

- 文脈(設定・接続・操作対象・可変状態)を共有する操作群はクラス。文脈を持たない純粋な変換は、対象の型のメソッドか extension、どちらにも属さなければトップレベル関数。
- `final` が既定。モデルは不変で、変更は `copyWith` で新しい値を作る。コレクションを破壊的に変更しない。可変状態が要るときは Notifier かファイル private なクラスの内部に閉じ込め、外からはメソッドしか見えない形にする。
- 公開メンバーの型は書き、ローカル変数は推論に任せる。`dynamic` は使わない。
- 値を持たない選択肢は `enum`(選択肢ごとの固定値は enhanced enum のフィールド)。選択肢ごとに持つデータが違うなら `sealed`。その場限りの複数値は record で、名前を持つ概念になったらクラスにする。
- 分岐は `default` も `_` も書かない網羅的な `switch`。選択肢を足すと全消費側がコンパイルエラーになる。
- 検証済みの値は extension type か値オブジェクトで未検証の値と型で区別し、生成する入口を 1 つにする。例えば検証済みのメールアドレスを専用の型にしておけば、ただの `String` は渡せない。

## 5. 境界と検証

- 外部データ(HTTP・ローカル保存・deep link・プラットフォームチャネル・環境変数)は入口で 1 回だけ型に変換し、下流は型を信頼する。`Map<String, dynamic>` を下流に流さず、下流で `is` 判定や `as` キャストをしない。
- `fromJson` が境界の検証。必ず返ってくるフィールドは non-null で宣言し、欠けていたら `fromJson` で落とす。nullable にして下流で `??` で埋めない。
- ドメイン知識なしにできる変換(日付文字列、enum の値、既定値)は `JsonConverter` や `@JsonKey` で `fromJson` の中に閉じ込め、下流は生の形を見ない。独自フォーマットや複雑な変換は持ち込まない。
- API クライアントが OpenAPI などから生成されているなら、生成コードが境界。手書きで二重に定義しない。
- 増えうる種類(通知の種別など)は、未知の値を受ける選択肢を union に明示的に持たせ、捨てずに観測できるようにする。
- 生成されたファイル(`*.g.dart`、`*.freezed.dart`)は直接直さない。元を直して生成し直す。

## 6. 状態の置き場所

- 状態の寿命と読み手で決める。1 つの Widget に閉じるなら hooks。複数の Widget が 1 つの UI 部品として共有するなら provider。Widget ツリーと無関係に生きるアプリのデータとロジックなら Riverpod。親から子へ 1 階層渡すだけならコンストラクタ引数。迷ったら狭いほうを選ぶ。広げるのは後からできる。
- Riverpod の担当は、サーバーから取得したデータとそのキャッシュ、認証、設定、依存の注入。UI の都合(コントローラ、フォーカス、選択中のタブ、開閉)は置かない。`@riverpod` で書き、読むだけなら関数、変更があるなら Notifier にして、そのメソッドを唯一の変更入口にする。
- 既定は自動破棄。`keepAlive` は画面を離れても保持する理由を説明できるときだけ。`build` の中は `ref.watch`、コールバックの中は `ref.read`、状態変化に応じた副作用(画面遷移、SnackBar)は `ref.listen`。必要な部分だけを `select` で読む。
- 複数の provider から画面用の値を作るときは、それらを `ref.watch` する派生 provider にする。Notifier に写しを持たせると同期がずれる。
- Notifier に `BuildContext` を渡さない。Notifier から画面遷移しない。
- provider パッケージの担当は UI だけで、ドメインのデータや I/O を載せない。`InheritedWidget` や `InheritedNotifier` を手書きする代わりに使う。サブツリーごとに値を変えるために Riverpod の `ProviderScope` を入れ子にしない。Riverpod の override は起動時の注入とテストに使う。
- provider の主な用途は Compound Components。親が状態を配り、子はツリー上の親を見つけて協調する。使う側が子を自由に並べられるので、親に `showDivider` や `headerBuilder` のような引数を足す必要がない。状態のクラスをファイル private にすれば、部品の公開 API は Widget だけになる。

```dart
// accordion.dart
class _AccordionState extends ChangeNotifier {
  Object? _openId;

  bool isOpen(Object id) => _openId == id;

  void toggle(Object id) {
    _openId = _openId == id ? null : id;
    notifyListeners();
  }
}

class Accordion extends StatelessWidget {
  const new({required this.children, super.key});

  final List<Widget> children;

  @override
  Widget build(BuildContext context) => ChangeNotifierProvider(
    create: (_) => _AccordionState(),
    child: Column(children: children),
  );
}

class AccordionItem extends StatelessWidget {
  const new({
    required this.id,
    required this.title,
    required this.body,
    super.key,
  });

  final Object id;
  final Widget title;
  final Widget body;

  @override
  Widget build(BuildContext context) {
    final isOpen = context.select<_AccordionState, bool>((s) => s.isOpen(id));
    return Column(
      children: [
        InkWell(
          onTap: () => context.read<_AccordionState>().toggle(id),
          child: title,
        ),
        if (isOpen) body,
      ],
    );
  }
}
```

```dart
Accordion(
  children: [
    AccordionItem(id: 'shipping', title: Text(t.shipping), body: const ShippingInfo()),
    const Divider(),
    AccordionItem(id: 'returns', title: Text(t.returns), body: const ReturnPolicy()),
  ],
)
```

- `provider` と `hooks_riverpod` は `Provider` や `Consumer` など同じ名前を export する。同じファイルで両方を import するときは `provider` 側を `show` で絞る。
- `StatefulWidget` は hooks で表せないときだけ。基底クラスは必要なものだけ選ぶ(どちらも不要なら `StatelessWidget`、Riverpod だけなら `ConsumerWidget`、hooks だけなら `HookWidget`、両方なら `HookConsumerWidget`)。
- 解放が必要なもの(各種コントローラ、`FocusNode`、購読)は対応する hook で作る。取得と解放が 1 行になる。`useEffect` の依存キーを省略しない。データ取得を `useFuture` と `useMemoized` で組まない(キャッシュ・再取得・エラーは Riverpod が持っている)。

## 7. Widget の分割と共通化

- Widget は見た目ではなく責務で分ける。役割・権限・モードが違う UI は別の Widget にし、`role` や `type` や複数の `bool` で責務を切り替える 1 つの Widget にしない。同じ判定が 1 つの Widget の中に複数ある、`bool` の引数が機能ではなくモードを表している、新しい役割を足すと無関係な分岐まで確認が要る、はその兆候。

```dart
// 避ける: 役割を引数で受け、中で切り替える
class ProductDetail extends StatelessWidget {
  const new({required this.product, required this.role, super.key});

  final Product product;
  final Role role;

  @override
  Widget build(BuildContext context) => Column(
    children: [
      Text(product.name),
      Text(product.description),
      if (role == Role.buyer) const AddToCartButton(),
      if (role == Role.seller) const EditProductButton(),
    ],
  );
}

// 役割ごとの Widget にし、本当に同じ部分だけを共有する
class BuyerProductDetail extends StatelessWidget {
  const new({required this.product, super.key});

  final Product product;

  @override
  Widget build(BuildContext context) => Column(
    children: [
      ProductBasicInfo(product: product),
      const AddToCartButton(),
    ],
  );
}

class SellerProductDetail extends StatelessWidget {
  const new({required this.product, super.key});

  final Product product;

  @override
  Widget build(BuildContext context) => Column(
    children: [
      ProductBasicInfo(product: product),
      const EditProductButton(),
    ],
  );
}
```

- Widget は 2 種類。汎用部品はドメインの型を import せず、Riverpod を読まず、値とコールバックを引数で受ける(§3 の「知識を持たない抽象」の Widget 版)。機能の Widget は 1 つの機能・役割・ワークフローを表す。slot や引数の名前は、汎用部品なら位置(`leading`、`trailing`)、機能の Widget なら機能(`showEditButton`、`stockWarning`)。
- ルートが分かれているなら、ルートごとに別のページ Widget を呼ぶ。例えば作成と編集は別ページにし、タイトル・初期値・送信処理はページが持つ。フォームを共有するのは項目と検証が本当に同じときだけで、フォームは値と `onSubmit` を受けるだけにする。

```dart
class CreateProductPage extends ConsumerWidget {
  const new({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) => ProductForm(
    title: t.createProduct,
    initialValue: const ProductDraft.empty(),
    onSubmit: (draft) => ref.read(productListProvider.notifier).create(draft),
  );
}

class EditProductPage extends ConsumerWidget {
  const new({required this.product, super.key});

  final Product product;

  @override
  Widget build(BuildContext context, WidgetRef ref) => ProductForm(
    title: t.editProduct,
    initialValue: product.toDraft(),
    onSubmit: (draft) =>
        ref.read(productListProvider.notifier).update(product.id, draft),
  );
}
```

- データの種類で UI が決まるときは、境界で 1 回だけ `switch` して種類ごとの Widget に渡す。同じ判定をアイコン・タップ処理・メニューに散らさず、親と子で二重に判定しない。

```dart
class StorageItemRow extends StatelessWidget {
  const new({required this.item, super.key});

  final StorageItem item;

  @override
  Widget build(BuildContext context) => switch (item) {
    Folder() && final folder => FolderRow(folder: folder),
    File() && final file => FileRow(file: file),
  };
}
```

- 見た目が似ているだけでは共通化しない。共通化するのは、要件が同じ概念として語り、デザインが同じ部品として扱い、API が同じ形で返すとき。例えば購入者向けの履歴と管理者向けの注文管理は、似ていても別の Widget。
- 差が小さく、分けると中身のない Widget ができるなら、機能名の引数を 1 つか 2 つ足す。それ以上増えるなら分割するか Compound Components にする。

## 8. エラー

- 既定は throw。自前の Result 型を定義して返す設計をしない。Dart の標準は例外であり、`AsyncValue` も例外を前提にしている。
- `Error` はバグなので catch しない。`Exception` は起こりうる失敗。catch は `on XException` で型を指定し、裸の `catch (e)` ですべてを飲み込まない。
- 例外クラスは用途で決める。誰も型で catch しないなら文脈を補間した `Exception` で足りる。UI が失敗の種類で分岐するなら、境界で `sealed` な例外に変換し `switch` で網羅する。包むときは元の例外とスタックトレースを残す。
- 読み取りの失敗は provider から throw し、UI は `AsyncValue` の loading・error・data をすべて描く。値がある前提で取り出したり、空のリストで埋めたりしない。

```dart
return switch (ref.watch(cartProvider)) {
  AsyncData(:final value) => CartView(cart: value),
  AsyncError(:final error) => ErrorView(error: error),
  AsyncLoading() => const LoadingView(),
};
```

- 操作(保存・削除・送信)の失敗は、表示中のデータを消さずにその場でユーザーに伝える。操作の失敗で一覧の `state` をエラーに置き換えない。伝え方は処理ごとの事情ではなくアプリの方針であることが多いので、既定ではイベントハンドラごとに try-catch を書かず、方針を 1 箇所に持って処理本体だけを渡す(付録参照)。
- その方針に収まらない失敗(この操作だけ別の画面へ誘導する、入力欄にエラーを出す)は、共通の仕組みにフラグや分岐を足して吸収せず、その場に try-catch を書く。無理に共通化すると、個別の事情が方針の引数に漏れる。
- 捕まえなかったエラーはアプリの最上位(`FlutterError.onError` と `PlatformDispatcher.instance.onError`)の 1 箇所に集めて報告する。
- 再試行は失敗方針を自分が所有するときだけ。Riverpod は版によって失敗した provider を自動で再試行するので、既定を調べて方針を `ProviderScope` で明示する。HTTP クライアントや上流が既に持つ方針を自分の層で二重に持たない。

## 9. 非同期

- 待たない `Future` を放置しない。待たないなら `unawaited()` で明示し、その失敗が別の場所で扱われることを確認する。
- `await` をまたいだ後は、`context.mounted` や `ref.mounted` を確認してから `context`・`ref`・`state` に触る。
- リソース(購読、タイマー、コントローラ)を取得したら、その場で解放を登録する。Widget の中では hook、provider の中では `ref.onDispose`。取得と解放が離れた場所にあると、片方だけが変更される。
- 画面を離れたら不要になる通信は、provider の破棄時にキャンセルする。
- 二重送信は、実行中であることを状態として持ち、その間は操作を無効にして防ぐ。
- 並行に走らせた処理が複数失敗したら、最初の 1 つだけでなく全部を把握する(record や `Iterable` の `.wait`)。

## 10. 見た目

- 色・文字・余白・角丸・影は `Theme` から取る。Widget に `Color(0xFF…)` や `fontSize` を直接書かない。標準にない値は `ThemeExtension` に定義する。部品の種類ごとの見た目は `ThemeData` の component theme で決め、使う場所ごとに `style` を上書きしない。ダークモードとブランド変更が 1 箇所で済む。
- 優先順: Material の標準 Widget > 標準 Widget の組み合わせ > 自作の描画。自作すると、アクセシビリティ・キーボード操作・テーマ対応を自分で持つことになる。
- 大きさは親の制約と中身から決める。固定の `width` / `height` より `Expanded`・`Flexible`・制約・余白。文字を入れる箱の高さを固定しない(文字サイズの拡大で溢れる)。
- 画面全体のレイアウトは画面幅で、部品のレイアウトは `LayoutBuilder` が渡す親の制約で切り替える。端末の種類や向きで分岐しない。`MediaQuery.of` 全体でなく `MediaQuery.sizeOf` のように必要な項目だけを読む(キーボードの開閉などで再構築されない)。
- 長いリストは `builder` で遅延構築する。スクロールを入れ子にするための `shrinkWrap` は使わず、`CustomScrollView` と sliver で 1 つのスクロールにまとめる。
- アニメーションの優先順: 暗黙的アニメーション(`AnimatedXxx`、`TweenAnimationBuilder`) > コントローラによる明示的アニメーション > 自作。時間とカーブはテーマ側の定数にし、アニメーションを減らす OS 設定を尊重する。
- 画面は読み込み中・空・エラー・データありをすべて描く。
- アクセシビリティは後付けにしない。タップ領域は 48dp 以上、アイコンだけのボタンには `tooltip`、意味を持つ画像には semantic label。色だけで状態を伝えない。
- 文言は i18n に通す。アセットは生成された型付きアクセサで参照し、パス文字列を書かない。
- `const` にできる Widget は `const` にする。それ以上の最適化(`RepaintBoundary`、キャッシュ)は DevTools で計測してから。

## 11. テスト

- 本質的でないテストを書かない。外部パッケージや生成コードのテストになるテストを書かない。integration でやるべきものを unit でやらない。
- 純粋ロジック(モデルのメソッド、変換、検証)は網羅し、配線(`main`、ルート定義、依存を組み立てるだけの provider)はテストしない。
- Notifier は `ProviderContainer` で動かし、葉(API クライアントや保存先)だけを override で fake に差し替える。途中の層を mock しない。
- Widget test はユーザーから見える振る舞い(何が表示され、操作すると何が起きるか)を検証する。Widget の型や内部状態でなく、表示文字列や semantic label で探す。
- golden test は汎用部品に限る。ページ全体の golden は無関係な変更で壊れ続ける。
- 時間は実際に待たず、テストの時計を進める。
- テストのために設計を変えない。テストのための interface・分割・`@visibleForTesting` を足さない。

## 12. 命名・ファイル

- ディレクトリは層を大枠にし、その中を機能名で分ける: `lib/presentation/ui/<機能>/`、`lib/presentation/providers/`、`lib/domain_model/<機能>/`、`lib/infrastructure/<機能>/`、`lib/design_theme/`、`lib/design_ui/`、`lib/router/`。
- 1 概念 1 ファイル。ただし private はファイル単位なので、そのファイルでしか使わない Widget やクラスは `_` を付けて同じファイルに置く。Compound Components の部品群と状態は 1 ファイル。
- 何でも再 export するファイルは作らない。パッケージでは `lib/src/` を非公開とし、公開するものだけを明示して `export` する。
- ファイルは `snake_case.dart`。ページは `XPage`、ルートは `XPageRoute`、Notifier は `XNotifier`、例外は `XException`。provider の名前は生成されるものをそのまま使う。

## 付録: 発想の引き出し

規則ではなく、要件に当たったときに思い出す発想。状況 → 発想 → なぜ、の順。

- 同じ方針(失敗の伝え方、実行中の無効化、確認、計測)を多くのイベントハンドラに適用したい → 方針を 1 回設定し、処理本体を受け取ってコールバックを返す形にする。状態を持たないなら関数、実行中かどうかのような状態を持つなら hook が返すオブジェクトにする → 呼び出し側は本体だけを書けばよく、方針の変更が 1 箇所で済む。同じ形の try-catch や `isLoading` の上げ下げが並んでいたら、この形にできる。

```dart
// 状態を持たない: 関数を受けて関数を返す
onPressed: guard(() => ref.read(cartProvider.notifier).add(product)),

// 状態を持つ: hook が方針と状態を持つ
final action = useAction(policy);

FilledButton(
  onPressed: action.isPending
      ? null
      : action.run(() => ref.read(cartProvider.notifier).add(product)),
  child: Text(t.addToCart),
)
```

- 部品の引数が `showX`、`xBuilder`、`xStyle` と増え続ける → Compound Components に分解し、使う側が子を並べる形にする → 組み合わせを部品が知らなくて済む。
- リストの行が親の再構築のたびに全部作り直される → 行を独立した Widget にし、行が自分の id で必要な値だけを `select` する → 変わった行だけが再構築される。
- 検索欄の入力に応じて結果を出したい → 入力中の文字列は hooks、間引いた後の検索語を引数にした provider で結果を取る → 入力は UI の状態、結果はアプリのデータで、寿命が違う。
- 読み込み中・エラー・データの描き分けが各ページに同じ形で並ぶ → `AsyncValue<T>` と data 用の builder を受ける汎用部品にする → ドメインを知らない抽象であり、エラー表示の方針が 1 箇所になる。
- 保存に成功したら前の画面に戻りたい → イベントハンドラで `await` し、`context.mounted` を確認してから戻る → Notifier は画面遷移を知らなくてよい。
- 操作の結果をすぐ画面に反映したい → 先に `state` を更新し、失敗したら元の値に戻して投げ直す → 成功時は待ち時間がなく、失敗は通常の経路でユーザーに伝わる。
- 同じキーの取得が同時に複数走る → 引数付きの provider にして取得を任せる → 同じ引数なら同じ `Future` を共有し、二重に取得しない。
- 画面をまたいで同じデータを更新したい → 各画面が同じ provider を watch し、変更は Notifier のメソッドか `ref.invalidate` で行う → 画面同士が互いを知らなくて済む。
- ある画面でだけ見た目を変えたい → その画面のサブツリーを `Theme` で包んで component theme を上書きする → 個々の Widget に `style` を配らなくて済む。
- 何階層も上の UI 状態を、途中の Widget が引数で受け継いでいる → その範囲を 1 つの部品と見なせるなら provider で配り、見なせないなら状態を読む Widget を葉に移す → 途中の Widget が関係ない引数を持たなくなる。
