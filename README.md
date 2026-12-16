# 개발노동자 샘플코드 / サンプルコード

YouTube 채널 [개발노동자 (@nethub2026)](https://www.youtube.com/@nethub2026) 영상에서 다룬 주제의 실행 가능한 샘플코드 모음입니다.
C# / .NET / GitHub 관련 주제를 중심으로, 한국어판·일본어판 영상과 함께 제공합니다.
각 주제 폴더에는 영상 내용을 자세히 정리한 README와, 직접 실행해 볼 수 있는 샘플코드가 들어 있습니다.

YouTubeチャンネル「개발노동자 (@nethub2026)」の動画で扱ったテーマの、実行可能なサンプルコード集です。
C# / .NET / GitHub 関連テーマを中心に、韓国語版・日本語版動画と合わせて提供します。
各テーマフォルダには、動画内容を詳しくまとめたREADMEと、実際に実行できるサンプルコードが入っています。

## 영상 목록 / 動画一覧

| 주제 / テーマ | 한국어 | 日本語 | 샘플코드 / サンプル |
|---|---|---|---|
| ASP.NET Core 미들웨어 파이프라인 심층 분석 | [YouTube](https://youtu.be/h-EaLk5IG24) | [YouTube](https://youtu.be/V2IHe-cWJOM) | [aspnetcore-middleware](./aspnetcore-middleware) |
| IIS 보안 이슈 총정리 (2026년 12월) | [YouTube](https://youtu.be/2WAkAPUTzBQ) | [YouTube](https://youtu.be/Y2YKzjZqjL8) | [iis-security-2026](./iis-security-2026) |
| Java와 C# SAST·DAST 제대로 쓰기 | [YouTube](https://youtu.be/BOvCcQPWQvU) | [YouTube](https://youtu.be/hpNOtxVqJWA) | [sast-dast-java-csharp](./sast-dast-java-csharp) |
| GitHub Actions 보안 총정리 (Secret·OIDC·GitHub App) | [YouTube](https://youtu.be/XOf9leBZizk) | [YouTube](https://youtu.be/4f6QTFoENZI) | [github-actions-secrets](./github-actions-secrets) |
| AI 에이전트 실무 활용법 | [YouTube](https://youtu.be/jETrax2P_30) | [YouTube](https://youtu.be/a6IuZZwwlr4) | [ai-agent-productivity](./ai-agent-productivity) |

---

## 1. ASP.NET Core 미들웨어 파이프라인 심층 분석

- 한국어판: https://youtu.be/h-EaLk5IG24
- 日本語版: https://youtu.be/V2IHe-cWJOM
- 샘플코드: [aspnetcore-middleware](./aspnetcore-middleware)

ASP.NET Core의 모든 HTTP 요청은 미들웨어 파이프라인을 통과합니다.
이 영상에서는 파이프라인이 실제로 어떻게 조립되고 동작하는지를 처음부터 끝까지 정리합니다.

다루는 내용:

- **미들웨어 개념과 양파 모델**: `RequestDelegate` 체인이 등록 순서대로 겹겹이 감싸지고, 요청은 바깥에서 안으로, 응답은 안에서 바깥으로 되돌아오는 구조
- **체인 조립 원리**: `Use`로 등록한 미들웨어가 역순으로 합성되어 하나의 델리게이트가 되는 과정
- **`Use` / `Run` / `Map` 분기 규격**: 다음 미들웨어를 호출하는 `Use`, 종단 처리인 `Run`, 경로 접두사로 파이프라인을 가르는 `Map`의 차이와 사용처
- **자동 추가 미들웨어와 권장 순서**: `WebApplication`이 자동으로 끼워 넣는 미들웨어(라우팅, 인증/인가 등)와, 예외 처리 → HTTPS 리다이렉션 → 정적 파일 → 라우팅 → 인증 → 인가 → 엔드포인트로 이어지는 권장 실행 순서. 순서를 바꾸면 왜 인증이 뚫리거나 정적 파일이 안 나오는지
- **단락(short-circuit) 제어**: `next`를 호출하지 않고 그 자리에서 응답을 끝내는 패턴(헬스 체크, API 키 검사 등)과 주의점
- **`HasStarted` / `OnStarting`**: 응답이 시작된 뒤에는 헤더를 바꿀 수 없다는 함정과, 응답 시작 직전에 헤더를 붙이는 `OnStarting` 사용법
- **사용자 지정 미들웨어 두 가지 방식**: 규칙 기반(convention-based, 싱글턴처럼 재사용되므로 요청별 상태를 필드에 두면 안 됨)과 `IMiddleware` 팩터리 기반(요청마다 새 인스턴스, scoped 서비스 주입 가능)의 수명 규칙 차이
- **본문 스트림의 함정**: 요청 본문은 기본적으로 한 번만 읽을 수 있고, 미들웨어에서 먼저 읽었다면 `EnableBuffering()`으로 되감을 수 있게 해야 한다는 점

### 日本語

ASP.NET CoreのすべてのHTTPリクエストはミドルウェアパイプラインを通過します。
この動画では、パイプラインが実際にどう組み立てられ、どう動くのかを最初から最後まで整理します。

内容:

- **ミドルウェアの概念と玉ねぎモデル**: `RequestDelegate`チェーンが登録順に重なり、リクエストは外から内へ、レスポンスは内から外へ戻る構造
- **チェーンの組み立て原理**: `Use`で登録したミドルウェアが逆順に合成され、1つのデリゲートになる過程
- **`Use` / `Run` / `Map` の分岐仕様**: 次を呼ぶ`Use`、終端処理の`Run`、パス接頭辞で分岐する`Map`の違いと使い分け
- **自動追加ミドルウェアと推奨順序**: `WebApplication`が自動で挿入するミドルウェアと、例外処理 → HTTPSリダイレクト → 静的ファイル → ルーティング → 認証 → 認可 → エンドポイントという推奨順序
- **短絡（short-circuit）制御**: `next`を呼ばずにその場でレスポンスを終えるパターンと注意点
- **`HasStarted` / `OnStarting`**: レスポンス開始後はヘッダーを変更できない落とし穴と、`OnStarting`の使い方
- **カスタムミドルウェア2方式**: 規約ベース（シングルトンのように再利用されるため、リクエストごとの状態をフィールドに持たない）と`IMiddleware`ファクトリーベース（リクエストごとに新しいインスタンス）の寿命ルールの違い
- **ボディストリームの落とし穴**: リクエストボディは基本的に一度しか読めず、`EnableBuffering()`で巻き戻し可能にする必要がある点

---

## 2. IIS 보안 이슈 총정리 (2026년 12월)

- 한국어판: https://youtu.be/2WAkAPUTzBQ
- 日本語版: https://youtu.be/Y2YKzjZqjL8
- 샘플코드: [iis-security-2026](./iis-security-2026)

2026년 12월, 마이크로소프트 IIS 관련 취약점 3건이 연달아 공개됐습니다.
무슨 일이 있었는지, 각 취약점이 왜 위험한지, 내 서버가 해당되는지 확인하는 법,
패치 적용 순서와 로그 점검 지표, 그리고 앞으로의 해결책까지 정리합니다.

다루는 내용:

- **타임라인**: 12월 8일 정기 보안 업데이트와 12월 10일 긴급(out-of-band) 업데이트로 이어진 경위
- **NemesIIS (CVE-2026-142748, CVSS 9.8)**: .NET Framework ASP.NET 동적 컴파일 파이프라인의 코드 주입(CWE-94) 취약점. 인증 없이 특수하게 만든 HTTP 요청만으로 웹 애플리케이션 권한의 원격 코드 실행이 가능하고, 패치 당일 밤부터 실제 공격이 시작됐습니다. 현대 .NET(.NET Core 계열)은 영향 없음
- **iis2bleed (CVE-2026-145705, CVSS 7.5)**: HTTP.sys가 HTTP/2·HTTP/3 범위(range) 요청을 처리할 때의 out-of-bounds read로, IIS 파일 캐시를 넘어 `web.config` 같은 파일 내용이 유출될 수 있는 문제
- **경로 우회 (CVE-2026-105519, CVSS 8.1)**: IIS의 경로 동등성(path equivalence) 처리 오류로 애플리케이션 접근 제한을 우회할 수 있는 취약점. ASP.NET Forms 인증과 설정 기반 접근 제한을 쓰는 앱이 주로 영향받고, 실제 악용이 확인돼 긴급 패치가 나왔습니다
- **내 서버 해당 여부 확인법**: .NET Framework 버전, Windows/Windows Server 버전, IIS 노출 여부, Forms 인증 사용 여부 점검
- **패치 순서와 로그 점검**: 인터넷에 노출된 IIS부터 패치하는 순서, IIS/HTTPERR 로그에서 찾아야 할 공격 지표(인코딩된 따옴표 `%e2%80%9c` 등)
- **임시 조치와 침해 대응**: 패치 전 WAF/요청 필터링으로 막는 법, 이미 침해됐을 가능성을 전제로 한 점검
- **앞으로의 해결책**: 레거시 .NET Framework에서 현대 .NET으로의 마이그레이션, IIS 노출 최소화, 패치 자동화와 모니터링

출처: [CERT-EU 보안 권고 2026-024](https://cert.europa.eu/publications/security-advisories/2026-024), CSA Singapore 보안 권고, TechSpot 보도

### 日本語

2026年12月、Microsoft IIS関連の脆弱性3件が相次いで公開されました。
何が起きたのか、各脆弱性がなぜ危険なのか、自サーバーが該当するか確認する方法、
パッチ適用順序とログ点検指標、そして今後の解決策まで整理します。

内容:

- **タイムライン**: 12月8日の定期セキュリティ更新と12月10日の緊急（out-of-band）更新に至る経緯
- **NemesIIS（CVE-2026-142748、CVSS 9.8）**: .NET Framework ASP.NET動的コンパイルパイプラインのコードインジェクション（CWE-94）。認証なしで細工したHTTPリクエストだけでWebアプリケーション権限の任意コード実行が可能で、パッチ当日の夜から実際の攻撃が始まりました。現代の.NET（.NET Core系）は影響なし
- **iis2bleed（CVE-2026-145705、CVSS 7.5）**: HTTP.sysがHTTP/2・HTTP/3のRangeリクエストを処理する際のout-of-bounds readで、IISファイルキャッシュを超えて`web.config`などの内容が漏れる問題
- **パス迂回（CVE-2026-105519、CVSS 8.1）**: IISのパス等価性（path equivalence）処理の不備でアプリケーションのアクセス制限を迂回できる脆弱性。ASP.NET Forms認証と設定ベースのアクセス制限を使うアプリが主に影響を受け、実際の悪用が確認され緊急パッチが出ました
- **自サーバーの該当確認**: .NET Frameworkバージョン、Windows/Windows Serverバージョン、IIS公開状況、Forms認証の使用有無
- **パッチ順序とログ点検**: インターネット公開IISから先にパッチする順序、IIS/HTTPERRログで探すべき攻撃指標（エンコードされた引用符`%e2%80%9c`など）
- **一時措置と侵害対応**: パッチ前のWAF/リクエストフィルタリング、すでに侵害されている可能性を前提にした点検
- **今後の解決策**: レガシー.NET Frameworkから現代.NETへの移行、IIS公開の最小化、パッチ自動化と監視

---

## 3. Java와 C# SAST·DAST 제대로 쓰기

- 한국어판: https://youtu.be/BOvCcQPWQvU
- 日本語版: https://youtu.be/hpNOtxVqJWA
- 샘플코드: [sast-dast-java-csharp](./sast-dast-java-csharp)

보안 도구를 붙였는데 경고만 수백 개 쌓이고 아무도 안 보는 상황, 익숙하시죠?
Java와 C# 프로젝트에서 SAST(정적 분석)를 어떻게 붙이고 CI에서 어떻게 굴려야 하는지,
SQL 인젝션·XSS·IDOR를 막는 좋은 코드는 실제로 어떻게 생겼는지,
그리고 DAST를 External(외부)과 Internal(내부)로 나눠서 각각 무엇을 검사해야 하는지 실무 기준으로 정리합니다.

다루는 내용:

- **SAST란 무엇인가**: 코드를 실행하지 않고 소스/바이트코드에서 취약 패턴을 찾는 정적 분석의 원리와 한계
- **Java에서 SAST 붙이기**: CodeQL, SonarQube, SpotBugs/FindSecBugs, Semgrep의 특징과 선택 기준
- **C#에서 SAST 붙이기**: Roslyn 애널라이저, .NET 보안 분석 규칙, CodeQL C# 쿼리
- **CI 통합과 오탐 관리**: PR 단계에서 막을 규칙과 경고로만 둘 규칙을 나누는 법, 베이스라인으로 기존 경고를 동결하고 신규 유입만 막는 운용
- **좋은 코드 vs 나쁜 코드**: 파라미터화 쿼리로 SQL 인젝션 막기, 출력 인코딩으로 XSS 막기, 소유권 검사로 IDOR 막기, 비밀(시크릿)을 코드에 하드코딩하지 않기 — Java/C# 코드로 비교
- **DAST란 무엇인가**: 실행 중인 애플리케이션에 실제 요청을 보내 검사하는 동적 분석, 대표 도구 OWASP ZAP
- **External DAST**: 인터넷에 노출된 표면을 인증 없이/일반 사용자 관점에서 검사 — 노출된 관리 화면, 정보 유출, TLS/헤더 설정 등
- **Internal DAST**: 로그인한 뒤의 세계를 검사 — 권한 상승, 다른 사용자 데이터 접근(IDOR), 내부 API, 역할별 접근 제어
- **인증 스캔과 안전 수칙**: 로그인 세션을 유지한 스캔 방법, 운영 환경에서 스캔하면 안 되는 이유와 테스트 환경 준비
- **SAST+DAST 조합 운용**: 둘을 어떻게 나눠 맡기고, 결과를 어떻게 우선순위 매겨 처리할지

### 日本語

セキュリティツールを入れたのに警告が数百件溜まって誰も見ない状況、よくありますよね。
JavaとC#プロジェクトでSAST（静的解析）をどう組み込み、CIでどう回すか、
SQLインジェクション・XSS・IDORを防ぐ良いコードは実際にどう書くか、
そしてDASTをExternal（外部）とInternal（内部）に分けてそれぞれ何を検査すべきかを実務基準で整理します。

内容:

- **SASTとは何か**: コードを実行せずにソース/バイトコードから脆弱パターンを探す静的解析の原理と限界
- **JavaでSASTを組み込む**: CodeQL、SonarQube、SpotBugs/FindSecBugs、Semgrepの特徴と選択基準
- **C#でSASTを組み込む**: Roslynアナライザー、.NETセキュリティ解析ルール、CodeQL C#クエリ
- **CI統合と誤検知管理**: PR段階でブロックするルールと警告のみにするルールの分け方、ベースラインで既存警告を凍結し新規流入だけを防ぐ運用
- **良いコード vs 悪いコード**: パラメータ化クエリでSQLインジェクション防止、出力エンコーディングでXSS防止、所有権チェックでIDOR防止、シークレットをコードにハードコードしない — Java/C#コードで比較
- **DASTとは何か**: 実行中アプリケーションに実際のリクエストを送って検査する動的解析、代表ツールOWASP ZAP
- **External DAST**: インターネットに公開された表面を認証なし/一般ユーザー視点で検査 — 公開された管理画面、情報漏洩、TLS/ヘッダー設定など
- **Internal DAST**: ログイン後の世界を検査 — 権限昇格、他ユーザーデータへのアクセス（IDOR）、内部API、ロール別アクセス制御
- **認証スキャンと安全ルール**: ログインセッションを維持したスキャン方法、本番環境でスキャンしてはいけない理由とテスト環境の準備
- **SAST+DASTの組み合わせ運用**: 役割分担と、結果の優先順位付け

---

## 폴더 구조 / フォルダ構成

```
.
├── aspnetcore-middleware/    # ASP.NET Core 미들웨어 파이프라인 샘플 (실행 가능)
├── iis-security-2026/        # IIS 보안 이슈: 방어용 설정·점검 스크립트
└── sast-dast-java-csharp/    # SAST/DAST: 좋은 코드 예제와 도구 설정
```

## 라이선스 / ライセンス

MIT


---

## 4. GitHub Actions 보안 총정리 (Secret·OIDC·GitHub App)

- 한국어판: https://youtu.be/XOf9leBZizk
- 日本語版: https://youtu.be/4f6QTFoENZI
- 샘플코드: [github-actions-secrets](./github-actions-secrets)

GitHub Actions 최신 동향과 Secret 키 관리를 보안 관점에서 정리합니다.
Secret은 왜 위험한지(장기 자격증명, 복사본, 권한 과다, 추적 어려움),
로그 마스킹 한계, fork PR과 `pull_request_target` 함정, 서드파티 액션 SHA 고정,
OIDC로 클라우드 장기 키 없애기, GitHub App 생성/설치/권한 설정과
`actions/create-github-app-token` 예제, PAT·GITHUB_TOKEN·App 토큰 비교,
환경 보호 규칙과 마이그레이션 체크리스트까지 다룹니다.
자세한 내용은 [github-actions-secrets/README.md](./github-actions-secrets/README.md)를 보세요.

### 日本語

GitHub Actionsの最新動向とSecretキー管理をセキュリティの観点で整理します。
Secretはなぜ危険か（長期認証情報、コピー、権限過剰、追跡の難しさ）、
ログマスキングの限界、fork PRと`pull_request_target`の罠、サードパーティアクションのSHA固定、
OIDCでクラウド長期キーをなくす方法、GitHub Appの作成/インストール/権限設定と
`actions/create-github-app-token`の例、PAT・GITHUB_TOKEN・Appトークンの比較、
環境保護ルールと移行チェックリストまで扱います。
詳しくは[github-actions-secrets/README.md](./github-actions-secrets/README.md)をご覧ください。

---

## 5. AI 에이전트 실무 활용법

- 한국어판: https://youtu.be/jETrax2P_30
- 日本語版: https://youtu.be/a6IuZZwwlr4
- 샘플코드: [ai-agent-productivity](./ai-agent-productivity)

AI 에이전트는 조사·구현·테스트·문서화로 끊어진 작업 흐름을 잇는 도구입니다. 작업 지시서 네 칸(목표·맥락·제약·완료 조건), AGENTS.md 규칙 파일, MCP와 최소 권한, 검증 루프, 팀 파일럿과 측정 지표를 다룹니다.

AIエージェントは調査・実装・テスト・ドキュメント化で分断された作業の流れをつなぐ道具です。作業指示書の四つの欄、AGENTS.md、MCPと最小権限、検証ループ、チームパイロットと測定指標を扱います。
