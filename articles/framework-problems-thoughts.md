---
title: "なぜフレームワークを使用すると後から変更が難しくなるのか"
emoji: "🤔"
type: "idea" # tech: 技術記事 / idea: アイデア
topics: ["フレームワーク", "Web"]
published: true
---

## はじめに

現代の開発では, Next.jsやNuxt.js, NestJS, Spring Bootなど様々なフレームワークが使用されています.  
しかし, しばしばフレームワークを用いた開発は **最初は順調でも, 後から変更が難しくなる** と言われています.

Clean Architecture や Clean Code などの書籍で有名な Robert C. Martin 氏はフレームワークの問題点について, 動画で以下のように述べています.

> You have to understand that frameworks are not made for your benefit.
> They are made for the author's benefit.
> フレームワークというものは、あなたの利益のために作られているわけではない、ということを理解しなければならない。
> それらは作者の利益のために作られているのだ。

> In order to use a framework, you must make a huge commitment to them.
> You're going to be coupling your code into those frameworks at a really detailed level.
> フレームワークを使用するためには、それに対して非常に大きなコミットメントをしなければならない。
> あなたのコードを、そのフレームワークにかなり詳細なレベルで結合させることになるのだ。

> Frameworks have lovely ability to make the first month of a project easy.
> but then they make the next years of the project difficult.
> フレームワークには、プロジェクトの最初の1か月を楽にしてくれる素晴らしい力がある。
> しかしその後の何年にもわたる期間を、逆に難しくしてしまうのだ。

@[card](https://www.youtube.com/watch?v=evmZTh7l6UE)

これらの発言は直感的には理解できるものの, **なぜフレームワークが長期的な変更を難しくするのか** についてはあまり語られていないように感じます。
そこで本記事では 上記の "なぜ" にフォーカスして原因を考えていきたいと思います.  
なにかご意見があればコメント欄で教えていただければ幸いです.

## フレームワークのメリット

フレームワークの問題点について考える前に, まずはそのメリットについて考えていきましょう.

フレームワークを利用することの主なメリットは以下の通りだと思います.

1. ボイラープレートコードの削減
2. 依存関係の単純化
3. 強制的な設計の統一

例えば, Next.js (App Router) であれば, 以下のファイルを配置すると, `http://localhost:3000` にアクセスした際に `Hello World!` と表示されるページが配置されます.

```ts: app/page.tsx
export default function Page() {
  return <h1>Hello World!</h1>
}
```

この実装手法では, 開発者はルートページに何が表示されるかだけを記述すればよく, どのようにルーティングを行うかのロジックを意識せずに開発を進めることができます.
そのうえ, `app/` 以下のディレクトリ構造がそのままルーティング構造になるため, 命名や配置で迷うことも少なくなります.

また, Spring Bootであれば, 以下のようなクラスを作成することで, `http://localhost:8080/hello` にアクセスされた際に文字列を返すようなエンドポイントを作成できます.

```java: Application.java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {
  public static void main(String[] args) {
    SpringApplication.run(Application.class, args);
  }
}
```

```java: HelloController.java
@RestController
public class HelloController {
    @GetMapping("/hello")
    public String hello() {
        return "Hello World!";
    }
}
```

開発者自身が `HelloController` のインスタンスを作成し, パスを照合して適切に動作させるためのロジックを記述する必要はありません.
また, `@RestController` アノテーションのように, クラスの役割に合わせてアノテーションを付与し実装を進めていくことになるので, 人によって実装方法が変わる余地がありません.

またフレームワークは（一般的には）必要かつ安定して動作する依存関係を含んでいるので, 開発者が依存関係で悩むこともありません.

このようにフレームワークは

- 開発者が書くコードを減らし
- 設計をある程度統一し
- 依存関係の調整も肩代わりしてくれる

非常に便利な仕組みです.

## なぜフレームワークは長期開発には向いていないと言われるのか？

ここからが記事の本題です.

結論から言えば、フレームワークの問題点は **ボイラープレートコードをどのように削減しているか** にあると考えています.

フレームワークは単に便利な関数群を提供してコード量を減らしているのではありません.
実際には、アプリケーションの実行手続きの一部を隠蔽することで, 開発者が書くコードを減らしています.

Spring を例にすると

- サーバーの起動処理
- リクエストの受け取り方
- ルーティングの解決順序
- トランザクションの開始と終了
- 例外の処理方法

といった処理はフレームワークの内部に隠れています.

そして私たちはそれらを直接書かなくて済む代わりに, フレームワークが定義した実行モデルの上でコードを書くことになります.

そしてこの **実行手続きの隠蔽** こそが, 長期的な変更を難しくする原因ではないかと考えています.

## 具体例：Spring Boot のトランザクション管理

フレームワークが "実行手続きを隠蔽している" とはどういうことでしょうか.  
Spring Boot を例に考えてみます.

### 開発初期

ユーザー登録処理を行う機能を以下のように実装しました.

```java: UserService.java
@Service
public class UserService {
    private final UserRepository userRepository;

    @Autowired
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Transactional
    public void registerUser(User user) {
        userRepository.save(user);
    }
}
```

この実装は特に問題なく動作します.

### しかし要件変更が入る

クライアントから以下のような要求がありました.

> ユーザー登録機能において, ユーザーが登録された後に歓迎メールが送信されるようにしてほしい.

この要件を満たすための処理の流れ自体はシンプルです.

1. `db.begin()` トランザクション開始
2. `userRepository.save(user)` ユーザー情報保存
3. `db.commit()` コミット
4. `emailService.sendWelcomeEmail(user)` メール送信（外部サービス）

そして, このようなシンプルで手続き的な処理をするためのコードは本来そこまで複雑にはならないはずです.

なので, この要件を満たすために以下のように実装を修正しました.

```java: UserService.java
@Service
public class UserService {
    private final UserRepository userRepository;
    private final EmailService emailService;

    @Autowired
    public UserService(UserRepository userRepository, EmailService emailService) {
        this.userRepository = userRepository;
        this.emailService = emailService;
    }

    @Transactional
    public void registerUser(User user) {
        userRepository.save(user);

        emailService.sendWelcomeEmail(user); // 外部サービスへリクエストを送信
    }
}
```

この実装は一見正しそうに見えます. そして実際, サービスが小規模な場合は問題なく動作します.

ですが, この実装には一見して分からない重大な落とし穴があります.
それは以下の二点です.

- `@Transactional` アノテーションの性質上, `sendWelcomeEmail(user)` のリクエストが完了するまでトランザクションが長時間保持されてしまう.
- コミットに失敗した場合に, 作成されたユーザー情報はロールバックされるがメールは送信されてしまう.

つまり、この実装の実行順序は `save → sendMail → コミット` になってしまいます。

この問題を解決するにはコミット後にメールを送信する必要があるので, 以下のように実装を修正すれば正常に動作します.

```java: UserService.java
@Service
public class UserService {
    private final UserRepository userRepository;
    private final EmailService emailService;

    private final ApplicationEventPublisher publisher;

    @Autowired
    public UserService(UserRepository userRepository, EmailService emailService, ApplicationEventPublisher publisher) {
        this.userRepository = userRepository;
        this.emailService = emailService;
        this.publisher = publisher;
    }

    @Transactional
    public void registerUser(User user) {
        userRepository.save(user);

        publisher.publishEvent(new UserCreatedEvent(user)); // イベントを発行
    }
}
```

```java: UserEventListener.java
@Component
public class UserEventListener {
    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handle(UserCreatedEvent event) {
        emailService.sendWelcomeEmail(event.getUser());
    }
}
```

このように, 実際は Spring の作法を理解して `@TransactionalEventListener` を使用したコードを記述する必要があります.

なぜこうなってしまうのでしょうか.
それは **制御の所有権を開発者自身ではなくSpringが持っているから**です.
コミットのタイミングは私たちのコード上には表れていません.

`@Transactional` はコミットの処理を自動で行ってくれます.
しかしその代わりに, トランザクションの境界はフレームワーク内部に隠れます.

そのため, "トランザクション完了後にメールを送りたい" という単純な仕様であっても, 私たちは Spring の実行モデルを理解し, その作法に従ってコードを書く必要が出てきます.

もし制御の所有権を自分たちが持っていれば, 要件の変更に対応するためには以下の工程を踏めばOKです.

1. 自分たちのコードの制御の流れを理解する.
2. コードを書き換える

先ほどの要求変更の例であれば, **単に「処理の順序を入れ替えるだけ」** で完了します.

```java: UserService.java（UnitOfWorkパターンを想定）
tx.begin();

try {
    userRepository.save(user);

    tx.commit(); // ここで明示的にコミット
} catch (Exception e) {
    tx.rollback(); // エラーが出たらロールバック
    throw e;
}

emailService.sendWelcomeEmail(user); // コミット後にメールを送る
```

しかし, 制御の所有権がフレームワーク側にあると, 要件の変更に対応するためには以下の工程を踏む必要があります.

1. 自分たちのコードの制御の流れを理解する.
2. フレームワーク側の制御の流れ（または実行モデル）を理解する.
3. コードを書き換える（フレームワークの制約あり）

フレームワークは "最初の実装" を速くします。
しかし, 実行順序が隠れることで, 変更時に必要な理解が "自分たちのコード" から "フレームワークの実行モデル" に広がります.

この理解コストの増加が, 長期的に変更を難しくする要因の一つだと考えています.

## おわりに

本記事では, フレームワークが長期的な開発を難しくする構造的な原因について考察しました.

1. フレームワークはボイラープレートを削減する代わりに, **実行手続き（制御フロー）を隠蔽する**.
2. 要件変更時には, 隠蔽されたフロー（フレームワークのメンタルモデル）を理解し, それに従った実装が必要になる場合がある.
3. 結果として, 本来シンプルなはずの修正が, フレームワークの制約によって複雑化してしまう.

結論として, 私は **実行手続きの隠蔽** こそが, 後の修正を難しくする最大の要因であると考えています.

みなさんはフレームワークについてどう思われますか？

- "まさにこの問題で, 些細な仕様変更に何日も費やしたことがある"
- "それでも, チーム開発ではフレームワークの規約がある方がメリットが大きい"
- "最近はあえてフレームワークを使わず, ライブラリを組み合わせる方針にシフトしている"

など, 肯定・否定問わず, ぜひコメント欄でご意見や現場での体験談を聞かせていただけると嬉しいです.
