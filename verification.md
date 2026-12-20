# 検証手順

## 2026-12-20: TypeScript 7.1・Bun 1.5への移行

- Bun 1.5.0でTypeScript 7.1.2、native lint／format、型検査、130件のVitest、Web build、依存監査を実行し、すべて成功した。Vite 8.4.4で脆弱性0件を確認した。
- Chrome E2E、TauriのWindows／Androidビルド、公開済み配布物の確認は今回実施していない。

## 2026-11-10: README本文と配布情報の整備

- 変更したMarkdown文書はプロジェクトのPrettier設定で整形し、対象ファイルの整形検査に合格した。

- Git履歴の移動前後と現在のREADMEを比較し、移動案内・競合マーカー・新たなコードフェンス不整合が残っていないことを確認した。復元で追加された相対リンクの参照先とアンカーを確認した。
- 今回は文書と配布メタデータの変更で、アプリ本体のビルド・端末への適用・新規リリースは実施していない。

## 2026-10-19: CI高速化

- 変更したGitHub Actionsをactionlint 1.7.12で検査し、エラー0件を確認した。
- GitHub上の未解決Dependabot更新PRと依存脆弱性アラートがともに0件であることを確認した。

## 2026-10-16: findings.mdへの文書分離

- 比較元: `f35dcb08b67a6895f1b2a5552f03ba9ade745aba`。目的は、共通の行動規律と固有の実現手段・過去の知見を分け、次の作業者が着手前に全文確認できるようにすること。
- 15件の移動本文を元文書と照合し、空白・改行以外の本文を保持した。旧見出しのアンカー、findingsへの参照、Markdownのコードフェンス、UTF-8、`git diff --check`を確認した。利用者向け導入・操作手順はREADMEへ残した。
- GitHubの既存Dependabotアラート0件、Open PR 0件を確認した。依存定義・lockfileに変更なし。更新確認は既存の更新PRの有無を確認した範囲であり、全依存の最新バージョン一致を意味しない。
- 新規の外部依存監査は未実施。今回の横断作業では外部監査送信が自動承認レビューで拒否されたため、既存GitHub警告の読み取りとローカルの文書・依存ファイル差分確認を代替にした。新しい脆弱性データベースとの照合結果として扱わない。再開には外部監査が許可された環境または更新済みのローカルDBが必要。
- 文書だけの変更のため、アプリのビルド・配布・インストール・実機操作・稼働プロセスの再起動は実行していない。実装や端末の動作を再検証済みとは扱わない。

## Dependabot PR と依存監査（2026-10-11）

- PR #22 のRust HTTP 2.8.1だけを適用したCIは、npm HTTP 2.7.0とのmajor/minor不一致でWindows・Androidとも失敗した。npm 2.8.2を同じPRへ追加し、Cargo.lockを最新mainから再生成して両方を2.8系へ揃えた。ローカルではfrozen install、監査0件、全品質検査、Rust書式、Windowsデスクトップビルドに成功した。`cargo audit` は脆弱性0件で、既存の未保守・unsound警告が2件残った。PR #22のCI run 38125116070で品質・Windows・Androidの全ジョブが成功した。
- `source-map-js` 1.2.1 は `jsdom` と `vite` の間接依存で、`bun audit` がGHSA-68fv-2mgg-jv7qを1件検出した。1.2.2をoverrideで固定し、`bun install --frozen-lockfile` と監査0件を確認した。
- ローカルBun 1.4.0でlint、format、型検査、25ファイル130テスト、Webビルドに成功した。Windows Chrome E2Eは初回に10秒の履歴タブ待機で失敗したが、30秒への延長後に履歴移行・新章・再試行・削除・レスポンシブ表示・ページカールの全シナリオが成功した。実行時にはAdGuardのlocalhost向けリソースが読み込まれていた。
- 最初のmain CIでは、ソフトウェアWebGLのページカールが一時表示中にCDPのポーリングから見えず失敗した。クリック直後からページ内の描画フレームで可視状態とピクセルを採取し、紙面の色が確認できた場合だけ成功とする方式に変更した。main CI run 38124923898で品質・Windows・Androidの全ジョブが成功した。
- 残る互換パッチをnpmとCargoに適用した。ローカルBun 1.4.0でfrozen install、監査0件、lint、format、型検査、25ファイル130テスト、Webビルド、Chrome E2Eが成功した。`cargo fmt`とWindowsデスクトップビルドも成功し、`cargo audit`は脆弱性0件、既存警告2件だった。`bun outdated`ではTypeScript 7.0.2だけが残り、`typescript-eslint` 8.71.1のpeer範囲`<6.1.0`に入らないことを`bun pm view`で確認した。CI run 38125551474ではBun 1.3.14の品質検査、Windowsデスクトップ、Android APKの全ジョブが成功した。

## CI修正・依存更新（2026-09-28）

- CI指定のBun 1.3.14でfrozen installと`bun run check`に成功。lint、format、型検査、130テスト、Web build、DevTools可変ポートを使うChrome E2Eが通り、`bun audit`は脆弱性0件。
- `cargo fmt`とWindowsデスクトップビルドに成功。Android ARM64 RustライブラリもJava 17でコンパイルしたが、Tauriは`jniLibs`へのシンボリックリンク作成時にWindows権限で停止したため、APK生成はGitHub ActionsのLinux jobで確認する。Java 25での先行試行はGradleの対応範囲外警告が出たため、以後はCIと同じJava 17で検証する。
- Tauriプラグインはnpm/Rustのmajor/minorを同期し、`cargo update -v`でsemver互換更新を確認した。http Rust 2.7.0はnpmに2.8.0が未公開のためexact pin。TypeScript 7は`typescript-eslint`のpeer範囲`<6.1.0`のため保留。`generic-array` 0.14.9も`crypto-common` 0.1.7のexact pinで選択できず、GTK向け旧toml群は`system-deps`の依存制約内に維持した。
- `cargo audit`は553依存を検査し脆弱性0件。7件の未保守／unsound警告はGTK 0.18（TauriのLinux Wry経路）とTauri HTTP 2.7.0が固定する`urlpattern` 0.3.0の推移依存で、Cargo treeで由来を確認した。警告を抑制せず、上流が互換修正版を出した時点で再評価する。

## 依存更新（2026-09-28）

- Tauri JavaScript API／CLIを2.12.0へ更新し、http 2.7.0・opener 2.6.0・process 2.4.0・updater 2.13.0のnpm版とRust版をmajor/minorで同期した。HTTP npm 2.8.0は未公開のためRust 2.7.0をexact pinした。React/React DOM 19.3.0、Zod 4.6.5とlint・test・build開発依存も確認済み最新版へ更新。
- TypeScript 7.0.2は`typescript-eslint` 8.70.1のpeer範囲が`<6.1.0`のため適用せず、TypeScript 6.0.3を維持した。次回はparserが対応してから同時更新する。
- `bun audit`は脆弱性0件。更新後はCI定義のBun 1.3.14でfrozen install、`bun run check`、Rust desktop/Android buildを確認する。

## 依存更新（2026-09-13）

リリース要否の確認として、同じBun 1.3.14でv0.9.2と更新後をビルドした。`dist/` の8ファイルがSHA-256で全件一致し、`src/`・`src-tauri/`・`public/`・`scripts/`・`vite.config.ts` にも差分がなかったため、今回のテスト・lint依存更新では配布バイナリを更新しない。

- Bun 1.3.14でVitest 4.1.11へロックを再生成し、`bun install --frozen-lockfile` の成功を確認。
- `bun audit` で検出されたBrowserslist・baseline-browser-mappingを修正版へ固定し、既知脆弱性0件を確認。PR対象のVitestだけで監査を打ち切らない。
- `bun run check` のlint、format、型検査、25ファイル130テスト、Webビルド、既存Chrome E2Eが成功。
- `cargo fmt --manifest-path src-tauri/Cargo.toml -- --check` と `bun run tauri build --no-bundle` が成功。Android APKはGitHub Actionsの `Android APK compile` で確認する。WindowsでのAndroid APK生成はシンボリックリンク権限が必要なため、権限を利用できない場合の代替は `how-to-update.md` に従う。

## ページめくりの表裏画像

### 自動検証

```powershell
bun run check
bun audit
bun run tauri build --no-bundle
```

`bun run check` に含まれるChrome E2Eでは、次を確認する。

- DevToolsはChromeが割り当てた専用の空きポートへ接続し、ページ遷移中の一時的なCDP評価エラーから復帰する。
- 開発用画像中継が許可済みの `ihlv1.xyz` だけを受け付ける。
- ページ画像を検証後の `blob:` URLとして読み込む。
- `page-flip-2` の遅延chunkがVite開発サーバーから読み込まれる。
- WebGLページカールに不透明な紙面が描画され、そのピクセルの過半数にページ画像の色が含まれる。

### 手動確認

1. `bun run tauri dev` でアプリを起動する。
2. 4ページ以上ある章を開き、表示方式を「ページ読み」にする。
3. 左のページ送り、右のページ戻し、左スワイプ、右スワイプをそれぞれ操作する。
4. めくっている紙の表に移動前のページ、裏に移動後に右側へ来るページが表示されることを確認する。
5. めくり完了後に、右綴じの論理順と表示ページ番号が変わっていないことを確認する。

WebGL2を利用できない環境では従来描画へ自動復旧するため、画像が消えずにページ移動を継続できることも確認する。

## Dependabot 自動処理（2026-09-23）

`.github/workflows/dependabot-automation.yml` を actionlint で検査し、PR 用 workflow 名（CI）と一致することを確認する。Dependabot の patch／minor かつ全 PR チェック成功の場合だけ取り込み、major・古い SHA・再失敗は残す。

実際の Dependabot PR がまだない場合、動作経路は未検証として扱う。実 PR 発生後に自動化ジョブ、CI の再試行、マージ結果を確認する。

初回の GitHub CI は追加した Dependabot 設定と workflow の Prettier 書式で失敗した。該当 YAML を整形し、actionlint と Prettier の検査を再実行した。

大量の Dependabot PR により CI 完了より分類が遅れる場合でも、分類後の `workflow_dispatch` が現在の PR 番号と head SHA を照合して再評価する。別の作成者、古い SHA、未完了の CI はマージしない。

## 2026-10-05: GitHub受付・READMEの整備（公開前）

- 比較元: `56b696231120827968abe419609e9aeba02f3c9c`（`main`）。
- 受付フォーム 2 件のYAML構造、重複キー・ID、入力型、選択肢、予約ファイル名を一括検査し、エラー0件。
- 既存の固有質問・入力例・必須条件を原文と照合。READMEのリンク・画像・コマンド・条件を確認し、裏付けがある誤記だけを訂正した。
- 既存のCI、Dependabot、labeler、ライセンスのファイル内容は比較元から変更していない。
- 製品のビルド・インストール・実機操作、GitHub上のフォーム表示、公開後CIは今回の静的検証に含めない。公開後に実際の受付表示と必要ラベルの適用を確認する。

## 2026-10-05: 公開後の依存監査修復

- 元の受付整備PRはマージ済みだが、同じmainのCIでは依存監査が失敗していた。既存CIや監査条件は変えず、依存定義とlockを修復した。
- 公式npm registryとGitHub Advisory Databaseで修正版と依存範囲を確認した。brace-expansion 5.0.12を採用し、固定lockと全依存監査（0件）、lint・型・ビルドを検証する。
- jsdom30.1.2とundici8.11.2の公式依存範囲を保持し、bun run checkのVitest・Chrome E2E・全体formatも確認する。WindowsとAndroidのコンパイルはPR CI結果で確認する。
- ローカル結果: CIと同じBun（1.3.14）で固定lockとbun audit成功（既知脆弱性0件）。bun run checkも成功し、25ファイル・130テストとChrome E2E（履歴移行、新着章、失敗時retry、削除、responsive、ページカール）を確認。

## 2026-10-20: Dependabot 月末一括処理

- `.github/dependabot.yml` は毎月28日00:00、`.github/workflows/dependabot-automation.yml` は同日18:00（いずれも `Asia/Tokyo`）に設定した。呼び出し先は検証済み共通 workflow の固定 SHA とし、現在の head SHA、Dependabot の資格状態、全 PR チェック成功を merge 前に再確認する。
- YAML 構文、変更差分、空白エラーをローカルで検査した。実際の月末 schedule と Dependabot PR の merge 経路は、次回の毎月28日実行で確認する。
