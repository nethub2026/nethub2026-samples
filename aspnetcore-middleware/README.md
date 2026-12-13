# ASP.NET Core 미들웨어 파이프라인 샘플

영상 「ASP.NET Core 미들웨어 파이프라인 심층 분석」의 샘플코드입니다.

- 한국어판: https://youtu.be/h-EaLk5IG24
- 日本語版: https://youtu.be/V2IHe-cWJOM

## 다루는 내용

- 미들웨어 실행 순서와 양파 모델
- `Use` / `Run` / `Map` 분기 규격
- 단락(short-circuit) 제어 (`/health`)
- 규칙 기반 사용자 지정 미들웨어 (`Middleware/RequestTimingMiddleware.cs`)
  - `Response.OnStarting`으로 응답 시작 전 헤더 추가, `HasStarted` 함정
- `IMiddleware` 팩터리 기반 미들웨어 (`Middleware/ApiKeyMiddleware.cs`)
  - 요청별 인스턴스, DI 수명 규칙, API 키 검사로 단락
- 본문 재읽기: `Request.EnableBuffering()` (`POST /echo`)

## 실행

```bash
dotnet run
```

```bash
curl http://localhost:5000/health
curl http://localhost:5000/api                        # 401 (API 키 없음)
curl -H "X-Api-Key: dev-secret-key" http://localhost:5000/api
curl -X POST -d "hello" http://localhost:5000/echo
```

---

# ASP.NET Core ミドルウェアパイプライン サンプル

動画「ASP.NET Core ミドルウェアパイプライン徹底解説」のサンプルコードです。

- 日本語版: https://youtu.be/V2IHe-cWJOM
- 韓国語版: https://youtu.be/h-EaLk5IG24

## 内容

- ミドルウェアの実行順序と玉ねぎモデル
- `Use` / `Run` / `Map` の分岐仕様
- 短絡（short-circuit）制御（`/health`）
- 規約ベースのカスタムミドルウェア（`Middleware/RequestTimingMiddleware.cs`）
  - `Response.OnStarting` でレスポンス開始前にヘッダー追加、`HasStarted` の落とし穴
- `IMiddleware` ファクトリーベースのミドルウェア（`Middleware/ApiKeyMiddleware.cs`）
  - リクエストごとのインスタンス、DI寿命ルール、APIキー検査による短絡
- ボディ再読み込み: `Request.EnableBuffering()`（`POST /echo`）

## 実行

```bash
dotnet run
```
