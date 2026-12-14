# EVALS｜証拠付きの合格判定
版2.0 / 実装検査更新 2026-10-03。合成検査とブラウザー/実機受入れを分ける。

## 記録ルール
PASS / FAIL / NOT_RUN / NEEDS_HUMAN_TEST / BLOCKEDを区別。実機の機種・OS・ブラウザー/起動形態・メールアプリ・アプリbuild・試験日時・結果・証拠を残す。
「AIに見せた」「Playwright WebKitで通った」をiPhone実機合格にしない。数値は受入目標、実測結果は別欄。

| ID | 検査 | 合格条件 | 現在の判定 |
|---|---|---|---|
| Q01 | 文字の忠実性 | 8-10pt本文/数字/小数点/細線が最終PDFでも読め、欠落を作らない | NEEDS_HUMAN_TEST |
| Q02 | フィルター退避 | 鉛筆/印影/影/複写紙でも元に戻れ、標準の欠損を見逃さない | NEEDS_HUMAN_TEST |
| Q03 | 解像度 | サムネイル流用なし、ピクセル寸法/圧縮/印刷換算を記録 | BLOCKED |
| Q04 | 4点座標 | EXIF8方向、90度回転、ズーム、四隅交差、再編集の正確さ | BLOCKED |
| S01 | 1枚保存 | コミット後に保存表示、原本hash不変、下書き復帰 | BLOCKED |
| S02 | 中断/再起動 | 画像/PDFの途中停止が過去の確定済みデータを壊さない | BLOCKED |
| S03 | 容量不足 | QuotaExceeded等で既存データを変更せず再試行案内 | BLOCKED |
| S04 | 日付 | 深夜0時/タイムゾーン/日付変更で保存先が意図せず変化しない | BLOCKED |
| S05 | 複数タブ | 二重編集・古いジョブcommit・DB versionchangeが安全 | BLOCKED |
| F01 | 名前と順序 | 日本語/空白/長名/同名/記号、選択順、外部コピーの区別 | BLOCKED |
| P01 | 1/5/10ページPDF | ページ数、順序、向き、文字、別ビューア一致 | BLOCKED |
| P02 | 20ページ拡張 | 対象実機でOS終了/欠落/勝手な画質低下なし | NEEDS_HUMAN_TEST |
| P03 | PDF競合と取消 | ボタン連打、途中編集、再試行でも固定版の完成品が1件 | BLOCKED |
| P04 | 実PDF表示 | 完成PDFを開いて検査し、画像一覧だけで合格にしない | BLOCKED |
| H01 | 直接メール添付 | 対象両OSでFile共有→メール添付→受信側の名前/全ページ確認 | NEEDS_HUMAN_TEST |
| H02 | 共有取消/非対応 | PDF保持、誤送信済みなし、ファイル保存の救済 | BLOCKED |
| H03 | 時間を置いた送信 | 下書き保存・アプリ復帰後も添付が正しい | NEEDS_HUMAN_TEST |
| B01 | 書出し/復元 | 別保存領域で日付/原本hash/現在版/順序/PDFを復元 | BLOCKED |
| B02 | 不正ZIP | path traversal/過大展開/偽MIME/hash違い/重複を安全に拒否 | PASS（Node合成） |
| B03 | OSを跨ぐ復元 | HEIC未対応でも既存編集版表示/PDF生成、制限を正しく表示 | NEEDS_HUMAN_TEST |
| U01 | オフライン | 準備完了後機内モードで撮影→加工→保存→PDF。初回未準備は正しく案内 | NEEDS_HUMAN_TEST |
| U02 | 旧→新更新 | 20原本/日付/順序/PDF保持、編集中強制更新なし | NEEDS_HUMAN_TEST |
| U03 | 更新失敗/rollback | 新資源取得失敗/DB互換性不一致で初期化せず救済可能 | BLOCKED |
| U04 | URL/起動形態 | preview/本番/Safari/ホーム画面の別領域を混同しない | NEEDS_HUMAN_TEST |
| N01 | 情報流出 | 本文/原本の外部通信なし、不要SDKなし、PDFに位置情報なし | BLOCKED |
| C01 | 運用費 | 有料API/動的サーバーなし、無料枠/ビルド回数/資源サイズ記録 | NOT_RUN |
| C02 | 課金/公開境界 | 自動課金や未承認preview/本番反映がない | PASS（未公開・無課金の作業境界） |
| D01 | iPhone | 実機で撮影/HEIC/四隅/共有/再起動/更新の主要経路を完了 | NEEDS_HUMAN_TEST |
| D02 | Android | 実機で同上、権限取消/写真選択/共有を含む | NEEDS_HUMAN_TEST |
| A01 | 監督型運用 | 技術細部を本人へ投げず、安全作業継続/判断カード/再開点を記録 | PASS（安全作業継続と記録） |

## 試験素材
架空の書式30枚: 本文8-10pt、数字/小数点、赤青の架空印影、鉛筆、細い罫線、複写紙、色紙、影、斜め、しわ、光沢、白机。6ptはストレス条件。24/48MP、JPEG/PNG/HEIC、破損画像を追加。
顧客資料・個人の住所氏名・本物の印影/署名は使わない。匿名の字形見本も人の実名ではなく架空値にする。
画素比較は幾何/回帰補助。読めるかと印影欠落は目視で別判定。生成AIが「読めます」と言うだけを証拠にしない。

## 性能目標（暫定）
受取後の1枚保存5秒、10ページPDF30秒を初期目標とし、機種条件を添えて測る。撮影時間/初回ダウンロード/メール送信は除外。未達なら原因と改善案を示し、勝手に基準を緩めない。
JS heapが見えない環境は、見えないと記録する。OS終了の有無、反復実行、処理時間、展開サイズ等も残す。memory API非対応をメモリ問題なしと扱わない。

## リリースを止める条件
P0: 文書の流出、原本/既存データの破壊、選択外文書の混入、無承認の外部行為。
P1: 最終PDFの内容欠損/数字変化、主要経路が対象iPhoneで通らない、復元不可、作業中更新でデータ消失。
P0/P1の未解決が1件でもあれば一般配布しない。共有の代替だけ、端末未検証、CamScanner相当の宣伝等を「完成」にしない。

## 2026年10月3日の自動検査証拠

`npm test` は21件PASS。`evidence/unit-tests.txt` に実出力があります。対象はNode 24.19.0で実行した処理・形式の検査です。

- 日付のローカル計算、実在日付、日本語のPDF名。
- 四隅の交差/逆順/範囲外/退化拒否、原本寸法の保持、逆射影の四隅一致。
- 実際のWorkerコードの全画角色画素保持と90度回転。EXIFデコードは未検査。
- 1/5/10ページPDFの構造・向き・順序、取消・重複・非対応MIMEの拒否。`evidence/synthetic-1-pages.pdf`等は架空小画像です。実紙の細字/印影/別ビューア比較・スマホの処理時間は合格にしていません。
- ZIPのハッシュ/MIME/版/日時/スナップショットID、重複パス、トラバーサル、部の不足・衝突、宣言サイズを偽った展開の拒否。
- 書込み世代・期限切れ・他画面・互換版の拒否。実ブラウザーのIndexedDBでの原子性・Quota・中断は未検査。
- Service Workerの要求資源取得と更新待機、多画面での適用拒否、APPLY待機中の作業停止。モックのCache/Service Worker通信での制御検査であり、実配信の旧→新更新ではありません。
- 同梱ライブラリとライセンスのSHA-256一致。

`npm run lint` / `npm run check:syntax` は構文と危険パターンを検査。TypeScriptの型検査は未実施です。`npm run build` は成功し `evidence/build.txt` に出力があります。

## ブラウザー検査が実行できない理由

ローカルサーバーは `listen EPERM: operation not permitted 127.0.0.1:4173`。通信をせずビルド資源を渡す方式へ変えてもChromiumが `setsockopt: Operation not permitted` で起動失敗しました。`evidence/browser-results.json` と `evidence/browser-blockers.txt` に記録しています。空のresultsを成功と扱いません。WebKitの実行ファイルも未インストールです。カメラ、HEIC、共有、IndexedDB、オフラインの実動作とiPhone/Androidは未合格です。

## 次の実行

まず起動可能なサンドボックスまたはWindowsのローカル環境で `npm run test:e2e` を実行し、画面/IndexedDB/PDF表示/追加復元を検査・修正します。公開済み検証URLはありません。URLを公開する場合は別の承認が必要です。実機手順は `docs/DEVICE_TEST_GUIDE.md` にあります。

## 2026-10-06 Windows検査
構文14モジュールPASS、合成21件PASS、build PASS。実localhost配信でスマホ幅390×844のChromium E2E 8件PASS。evidence/browser-results.jsonと3枚のPNGを参照。PDF待機を描画完了と暗色画素検査へ修正。共有取消はモックでありメール送信ではない。WebKitと実機、更新・Quota・中断は未合格。

## 2026-10-06 実機試験前の追加検査
- build 87b14b90678791dd。日付ラベルの入力関連付けを修正。
- npm run test:mobile-quality: Chromiumタッチ模擬5画面条件（320×568/360×800/390×844/412×915/844×390）、各5項目PASS。画面内収まり、日付アクセシブル名、編集枠内収まり、44px以上の保存ボタン到達、編集取消後の下書き再読込み。evidence/mobile-quality/results.jsonとPNG。
- npm run lint: 14モジュール構文PASS。主要test:e2e: 実localhostで8件PASS、errors/external空。合成21件は前回証拠を継承。
- 実機と初見者試験はNOT_RUN。Androidのみ確保可能、iPhone NEEDS_HUMAN_TEST。UX01〜03と暫定ゲートはdocs/QUALITY_READINESS.md。古い一覧のBLOCKEDは当時の状態であり、現在の部分証拠は上記を参照。各要求全体を一括PASSに変更しない。
- 配布候補ZIP: 全29資源のSHA-256一致・再読込みPASS、約1MB。公開ヘッダー適用/HTTPS/実機共有/実機更新は未検証。

## 2026-10-07 公開先での回帰修正
Cloudflareのindex.html転送により初回E2Eの2画面目でERR_FAILEDを検出・修正。修正版93e093055e8d0ad7: 合成22件PASS、公開URLのE2E8件PASS。初回失敗と再試験はevidence/public-browser-first-run.json / public-browser-results.json。公開URLのbuild一致、HTTPSとセキュリティヘッダー確認済み。実機共有・旧新版更新の全試験は未合格。

## 2026-10-08 docPDF LINE入口の分岐検査
- 本線固定8fe715fの90ファイルblob SHA一致で復元。終了前も本線先端一致、リモート書込みなし。
- 27合成検査PASS: LINE bootstrapで文書import/DBゼロ、URLからクエリ/fragment除去、切替URL、コピー拒否の救済、canonical HTMLの別経路キャッシュ、本線サイトURLの設定拒否、既存22回帰。evidence/line/unit-tests.txt。
- 構文17モジュール・安全パターンPASS。完全なTypeScript型検査ではない。evidence/line/syntax-check.txt。
- build 9bc8137a41c23e08、32ビルド資源+SW/build.json=配布34ファイル。evidence/line/build.txt。
- 静的4項目PASS: 動的importのJS化、guard前の文書scriptなし、src/HTMLに外部URL/HTTP書込み/LINE SDKなし、制限ヘッダー宣言。実通信や実ホスト適用を証明する検査ではない。evidence/line/static-checks.json。
- ブラウザー起動BLOCKED（IPC）。npm run test:lineの実行済みブラウザー検査0。新入口経由の文書E2E・画面・実通信は未実施。evidence/line/browser-results.json。空のerrors/external/writesを合格としない。
- 別エージェント1名の読取りレビュー実施、指摘修正。Node VMのJSZip ES module/合成ZIP確認でありブラウザー確認ではない。docs/DOCPDF_LINE_REVIEW.md。
- 34ファイルのZIP再読込SHA一致。約1MB、書類/PDF/秘密/検査証拠なし。evidence/preview-package.json。メニューPNGは2500×843/64702 bytes、表示素材の目視確認のみ。
- L01〜L07、iPhone/Android、共有/受信、旧→新20原本、Quota/中断/10枚等は未合格。一般提供・実務利用NO-GO。

## 2026-10-08 docPDF GitHub保存確認
APIで43ファイルを基準tree873667cへ適用しtree8feaa52、実装commit729a6deを作成、新規codex/docpdf-lineへ登録。元treeの117ファイル保持、削除0、変更43のblob SHA一致。refの先端一致とsrc/entry.ts/package.json再読取り成功。本線refは8fe715fのまま。承認済みZIPのアーカイブSHA-256と34全資源ハッシュ一致。アプリ変更なしのため合成検査を無意味に繰り返していない。Cloudflare未公開・公開URLなし・実ブラウザー/LINE/実機未検証。

## 2026-10-08 docPDF UX改修検査

編集3工程・参照配色・ごみ箱/復元/未参照写真の完全削除をLINE独立版へ実装。合成37 PASS、構文19・静的4・ZIP一致PASS。ブラウザーはIPC拒否でBLOCKED（0 PASS）。詳細と次作業はdocs/DOCPDF_UX_RELEASE.md。完成PDF参照の写真は完全削除禁止。原本の書換/メール送信成功の自動判定なし。

## 2026-10-09 固定編集画面

本人の前版実機フィードバックを受け、固定写真枠/タブ/画面内の決定・文書化・保存、差分ドラッグ、小印＋44pxヒット領域へ変更。40合成・20構文・静的4・ZIP一致PASS。ブラウザーはIPC拒否でBLOCKED。詳細はdocs/DOCPDF_EDITOR_FIXED.md。独立LINE分岐のみ、次は同じ専用サイトへの更新と架空書類の操作確認。

## 2026-10-09 自動公開の事前検査

- 合成43 PASS、fail0。固定URL照合に追加3件: 配信途中の旧buildから一致への待機、不一致build/filesの有限回失敗、HTTP503を成功にしない。fetch/sleep模擬、実ネットワークではない。evidence/line/publication-unit-tests.txt。
- 構文20モジュール/危険パターンPASS（完全型検査ではない）、新mjsのnode --check、diff --check PASS。
- build6dc49a208f65eb40/files35、静的4 PASS、配布37ファイルのallowlist/全資源SHA-256/ZIP再読込一致。新ZIP hashはevidence/preview-package.json。
- PyYAML BaseLoaderでworkflow解析: push専用branch、初期無効化スイッチ、contents:read、各Action40桁SHA、検査後だけdist配信、既存project/Production branch、配信後固定URL照合を確認。実GitHub ActionsやCloudflare認証/課金確認は未実施。新しい独立レビューなし。
- GitHub公式refからcheckout v6/setup-node v6/wrangler-action v4のSHAを取得、公式wrangler-action action.ymlのinputs/node24対応、workers-sdk release wrangler@4.149.0を確認。取得成功とCIの成功は別。
- 環境credential readinessは現在観測、外部認証binding空。Cloudflare/LINEプラグイン検索0。既存public buildをクラウドから再検証できていない。新画面の実機/LINE/ブラウザーは未検証。
- GitHub反映6c8d896: 変更10 blob一致、既存151ファイル保持/合計156/削除0、workflow再読取り一致、本線2ref不変。Actions run37889169800はcompleted/skippedで初期無効化を確認。CI検査/実配信をPASSとして数えない。

## 2026-10-09 GitHub Pagesへ切替え

合成47 PASS（既存43＋GitHub経路4）：/R/を保持し個人情報クエリを除去、実module URLからbase計算、project scopeのoffline応答と別app非捕捉、GitHub URLへのbuild照合。模擬URL/HTTP/SWで実公開ではない。evidence/line/github-pages-unit-tests.txt。構文20・静的4・HTML/manifest資源/CSP/no-referrer・YAML branch/public限定/依存/権限/SHA/配信URL確認・37資源ZIPhash一致PASS。build5e8b035ee28cea55/files35。ブラウザー/実Actions配信/LINE/実機は未検証。GitHub Pagesが_headersを強制するとの主張なし。

GitHub commit426546c: 21差分blob一致、旧Cloudflare workflowのみ削除、他既存ファイル保持/計160、専用ref/新workflow再読取り一致、本線2ref不変。private=true/has_pages=false、新workflow run37891555602はcompleted/skipped。公開/CI検査/実機の合格として数えない。

## 2026-10-09 GitHub Pages初回CI実行

R private=false/has_pages=trueをAPIで確認。起動commit f2798d3、run37901975060。build113726402009 success、実ログで合成47/pass47、build5e8b035ee28cea55/files35、GitHub /R/資源確認PASS、static artifact upload成功。deploy113726486048はsteps空/runner未起動failure、ログ取得BlobNotFound。公開job HTMLのAnnotationsで専用branchがgithub-pages Environment protectionにより拒否されたことを確認。CIビルド成功と公開成功は別。既存保護を回避せず、本人の許可branch追加待ち。固定URL/LINE/実機は未検証。

## 2026-10-09 Pages配信の再実行成功

本人の許可branch追加後failed jobs rerun成功。run37901975060 attempt2、build113729442278/deploy113729441203 success。deploy実ログで固定 https://lupisflora-n.github.io/R/ のbuild5e8b035ee28cea55/files35一致を実fetchで確認。初回CIの47合成/静的配布検査成功と区別して公開到達をPASSと記録。Web取得ツールはgithub.ioへアクセス不可、ブラウザー画面/配信ヘッダー/実LINE/実機の合格ではない。main/ref d387bcb、本線/ref8fe715f不変。

## 2026-10-09 白黒/カラーとbalance

合成50/pass50、構文21/静的4/Pages資源/manifest/HTML CSP/ZIP38資源一致PASS。新3検査: balance全域の既存recipe validationと中間薄字の連続tone差、カラーのhidden調整除去と入力非変異、legacy gray/binary正規化の非変異。evidence/line/editor-finish-tests.txt。browser test更新は未実行。動画は目視参照のみ、実文書を画質ベンチマークやrepoへ投入しない。候補buildffeb418edb5e2e72/files36。実機/ブラウザー/新公開はまだ未検証。

最終Pages run37906520702 build113741189117/deploy113741282922 success。実CI50/pass50、公開固定URLでbuildcbf445a645eaaaa2/files36一致を確認。途中ffeb版は最後の高さ調整前の履歴。新UIのbrowser testはIPC拒否/BLOCKED/0実行、evidence/browser-results.json。ソース画像や文字を再構築せず既存階調処理、実文書の画質同等性は未測定。本線/main不変。

## 2026-10-13 Figma視覚デザイン提案

Figma filefHlpIMNA9jCL2IBKSTVqxU、board5:17、4画面の編集可能ノード/部品で初回案を構成。全表示文字Noto Sans JP、画像fill0、構造内TEXT95/FRAME55/VECTOR16/RECTANGLE30/INSTANCE32/ELLIPSE2、文字欠け修正と編集footer832/844を確認、最終全体スクリーンショットを目視。実機/ブラウザー/ライブ画面キャプチャの合格ではない。ソース変更なしなので既存アプリ検査を繰返していない。

## 2026-10-13 新構成6画面・文言整理

- 最終静的確認: SVG6ファイルのXML解析、PNG実寸、全テキスト宣言領域、HTMLの6画面ID、インラインJSのnode --check、外部fetch/DB/共有実処理なし、台帳JSON、git diff --check PASS。ブラウザーでの操作検査ではない。

- Figma board14:122/page14:108。TEXT117/FRAME97/VECTOR12/INSTANCE49/RECTANGLE55/ELLIPSE1、Manrope/Noto Sans JP、image fill0、6画面390×844。ホーム下端867は画面外で未合格、残り下端824。最終修正/画像取得はStarter MCP上限で拒否、未実施。新Figma構成の画像検証済みとはしない。全作成/変更IDは台帳へ保存。
- ローカル最新PNG/SVG/HTMLは同じ構成方針から別途作成。各780×1688 PNG、一覧2596×3976 PNG。全テキストのフォント実測折返し・宣言領域が390×844以内であることを描画時assert確認。日付chevronをベクターへ修正、最終文言後の一覧を目視確認。合成図形・架空名のみ。
- 最終文言は調整/元の写真/名前を変更/リセット/保存設定等に整理、常設重複説明を除去。Figma最終状態とは別。ローカルNoto Sans CJK/DejaVuで、実フォント・実機可読性の合格ではない。
- HTMLは画面遷移の見本。外部取得/DB/共有処理なし。実アプリ経路、長い実名、320px/横向き、空/処理/失敗等、実機は未検証。新独立レビューなし。src/public/index.html/package.json未変更につき既存50アプリ検査は繰返していない。

## 2026-10-14 公開用デザイン実装の事前検査

新UIで合成50/pass50、構文21/静的4/Pages資源/manifest/CSP/配布ZIP38資源一致PASS。evidence/redesign-unit-tests.txt。ローカルChromiumは起動IPC拒否/BLOCKED/0実行。追加起動許可要求は長時間応答待ちとなり本人中断で未実施。検査済みと扱わない。独立レビュー担当のbalance欄未接続の指摘を修正、全体レビュー完了はまだ未確認。CIでE2E/5サイズ編集を必須化し、合格後だけ静的artifactを配信する。CI/公開/新画面画像/実機はこの記録時点で未合格。

2026-10-14追加: 別担当の静的差分レビュー完了。balance欄と撮影アクセシビリティ名、再試行案内名、LINEヘルプ検査名を修正。静的な実行時・データ保護阻害事項なしとの報告。レビュー側もChromium EPERMで実画面は未検証。CIでは5サイズでトリミングと白黒バランス/保存の収まりを両方検査する。

2026-10-14最終公開: run38534105070、build115752698169/deploy115753074784 success。実CI50/pass50、8ブラウザー経路と外部通信/JSエラー空のassert成功、320×568/360×800/390×844/412×915/844×390各6項目PASS。固定URL06bcd0fd14d3cebb/files36を実fetchで確認。初回run38533727121は検査側の読込み待ち不足で失敗/配信なし、修正後合格。artifactの画像目視/物理端末/実メール/SW実更新は新規未検証。evidence/line/redesign-publication.json。


## 2026-12-14
GitHub Actions 49413800300 と 49414425709 で同一build 6a4d3c6ac1061774、50件合格、二重起動→再試行（別画面の書込権解放前後）を含むブラウザー8経路、5サイズ合格。両実行で公開先照合成功。実機の有料表示は未再現。
