# Backlogs — 未解決／積み残しタスク

> **Status: 常設 (クローズしない)**。未着手・保留・トリガー待ちのタスクを一元管理する唯一の置き場。
> 各 TASK の残項目はここに集約済みなので、過去 TASK を漁る必要はない。

## 運用ルール

1. 次の作業を始めるときは、ここから 1 件 pick して `TASK-YYMMDD-<slug>.md` を新規作成する
2. pick した項目は本ファイルから削除し、新 TASK へのリンクに差し替える
3. 新しい未解決事項が出たら、他の TASK には「BACKLOGへ追加」だけ書いてここへ追記する
4. ADR, SPEC の Open Questions と重複する項目は、決着時に ADR, SPEC 側も更新すること

## Backlogs
- 他 editor profile import（Zed / Sublime / JetBrains）
- syntax highlight 言語の追加候補 (ADR-0006 決定 7 の基準で要否を判断。出典は bat の `assets/syntaxes/02_Extra` が参考になる): nginx / systemd unit / ssh_config / `.env` / HCL (Terraform) / Nix / Kotlin / Swift / SCSS・Less / Vue・Svelte / GraphQL / Protobuf / PowerShell / JSONC (`tsconfig.json` 等)。TASK-260907 で TOML / INI / Dockerfile / git 系 / TypeScript は対応済み
- windows: console 入力を `ReadConsoleInputW` の record から直接 UTF-8 に変換する。現状は `ReadConsoleW` を使い、「KEY_EVENT record は必ず文字を持つ」前提で待機している。文字を持たない record (key release / 修飾キー単独) が単独で残ると、読み切り中の read が次の打鍵まで block し描画が止まる。ConPTY の VT 入力では起きない想定だが、未検証 (TASK-261005)
- windows: surrogate pair の上位と下位が別の `ReadConsoleW` 呼び出しに時間差で分かれると U+FFFD が 2 つになる。queue が空のときに block しない代わりの割り切り。理論上のケースで実害は未確認 (TASK-261005)
- 貼り付け envelope の終端 `CSI 201~` の探索が chunk ごとに buffer 全体を再走査する。1MB の貼り付けで約 3 秒。走査済み offset を覚えて新着分だけ探せば線形になる (TASK-261005)
- idle tick (100ms) ごとにカーソル位置の escape を毎回書き出している。実害は小さいが、画面が変わらない frame では出力を省ける (TASK-261005)
