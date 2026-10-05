# TASK-261005: 256 byte を超える貼り付けが次のキー入力まで反映されない不具合の修正

261005 paste stall buffered stdin
===

## asis

Ghostty で 3 行程度のテキストを貼り付けると、2〜3 秒ほど画面に反映されない。
数文字の貼り付けでは起きない。SSH や tmux は無関係で、local file の編集で再現する。

- 「2〜3 秒」は実際には固定の待ち時間ではない。利用者が次のキーを押すまで反映されない
- 境界は貼り付け envelope 込みで 256 byte。日本語 100 文字は約 300 byte なので超える
- `app/event_loop.rs` は `io::stdin().lock()` から 256 byte ずつ `read` していた。
  `Stdin` は 8KB の `BufReader` を内蔵するため、1 回の `read` で kernel から 8KB まで
  取り込み、256 byte だけ返す。残りはユーザ空間の buffer に留まる
- 次のループの `poll_stdin_readable` は fd を見る。fd は空なので「入力なし」になる。
  残りの貼り付けは、新しい byte が fd に届くまで読まれない
- 貼り付けの終端 `CSI 201~` がその残りに含まれるので Paste event が確定せず、描画も起きない
- `verify_cli.rs` と `capabilities.rs` の probe も同じ組み合わせで、同じ潜在不具合を持つ

最小再現 (pty harness、release binary):

| 貼り付け | payload | 反映 |
|---|---|---|
| ASCII 240 文字 | 252B | 即時 |
| ASCII 300 文字 | 312B | 3 秒後に送ったキーと同時 |
| 日本語 100 文字 | 312B | 3 秒後に送ったキーと同時 |

## tobe

readiness wait と read が同じ byte を見る。貼り付けはサイズに関係なく即時に反映される。

- terminal からの byte 読み取りは `input/` に閉じる。event loop は byte 列を受け取るだけにする
- unbuffered に読む。unix は fd 0 への `read(2)`、windows は `ReadConsoleW` を直接呼ぶ
- queue 済みの入力は読み切ってから 1 回描画する。複数 chunk の貼り付けでも frame は 1 回になる

## todo

- [x] `input/raw_terminal`: `TerminalInput` (poll_readable / read) を unix / windows に実装する
- [x] `poll_stdin_readable` の公開をやめ、`TerminalInput` に置き換える
- [x] `event_loop.rs`: `TerminalInput` を使い、chunk を 4KB にし、`poll(0)` が false になるまで読み切る
    - 読み切りは 64KB で打ち切り、入力が止まらない terminal でも描画が飢えないようにする
- [x] `verify_cli.rs` / `capabilities.rs`: 同じ reader に寄せる
- [x] 本 TASK を記録する

## testcases

- [x] unit (unix): pipe に 300 byte 書き、256 byte 読んだ後も `poll_readable(0)` が true を返す
  (`unread_bytes_stay_visible_to_readiness_wait`)
- [x] `cargo fmt --check` / `cargo clippy --workspace --all-targets -- -D warnings` / `cargo test --workspace`
- [x] `cargo check --target x86_64-pc-windows-gnu --tests` と同 target の clippy (windows 経路のコンパイル確認)
- [x] E2E (pty harness): 312B の貼り付けが即時に反映される。10KB / 100KB の貼り付けも退行しない
- [ ] 手動: Ghostty で 3 行以上を貼り付け、即時に反映されること

## notes

- Codex レビュー (windows 側) を反映した
    - 上位 surrogate 単独の再読み取りは `poll(0)` が readable のときだけ行う。
      queue が空なら block せず U+FFFD を返す。修正前は無期限に block し得た
    - 出力上限は `3 * (max_units + 1)` byte。保留中の上位 surrogate も不正なら U+FFFD の 3 byte になる
    - 「key-down かつ文字あり」の record だけを readable にする案は採らなかった。
      `ReadConsoleW` は Ctrl+Space の NUL や Alt+テンキーの key release も文字にするので、
      peek 側の filter は正規の入力を落とす。元の「KEY_EVENT なら readable」を維持した
- 残課題 (BACKLOG に追加、いずれも windows のみ)
    - 文字を持たない KEY_EVENT record が単独で残ると、読み切り中の read が次の打鍵まで block する。
      待機条件は修正前と同じで、読み切り loop によって症状が「housekeeping の停止」から
      「描画の遅れ」に変わる。ConPTY の VT 入力では record は byte 列から合成されるので
      起きない想定。リスク: 低、未検証
    - surrogate pair が別の read 呼び出しに時間差で分かれると U+FFFD が 2 つになる。
      これは本件で `ReadConsoleW` を直接呼ぶようにした結果、新たに入った挙動。リスク: 極低
- windows の動作は本機では未検証。`x86_64-pc-windows-gnu` の check と clippy だけ通している

- `io::stdin()` は行指向 CLI 向けに buffer 付きで設計されている。raw mode の TUI では
  poll と組み合わせてはならない。crossterm や termwiz も tty fd を直接読む
- 1 chunk ごとに全画面 draw が走る構造は、unbuffered にすれば正しさには影響しない。
  読み切りは性能の改善であり、修正の本体ではない
- 以前の調査で見つけた 2 点は本件の原因ではない。1MB 級の貼り付けだけに効くため BACKLOG 扱い
    - 貼り付け envelope の終端探索が chunk ごとに buffer 全体を再走査する (二次関数的)
    - idle tick ごとにカーソル位置の escape を毎回書き出している
- 検証 harness は `python3` の `pty.fork` で release binary を起動し、bracketed paste を送って
  画面出力を監視した。Claude Code の sandbox 内では `openpty` が EPERM になるため sandbox 外で実行する
