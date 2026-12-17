---
title: Rex のペインにブラウザを出す ─ terminal-browser の導入手順と、skill を Rex の中だけで効かせる方法
emoji: 🐸
type: tech
topics:
  - rex
  - claudecode
  - codex
  - browser
  - terminal
published: true
---

ターミナルで動いている AI エージェントに、こう頼みます。

> ヒーローエリアを 3 案追加して、完成したら terminal-browser で開いて。

しばらくすると、会話の右にペインが開き、できあがったページが表示されます。ブラウザのアプリに切り替える必要はありません。

例えば、見出しの文言を直したくなったら、プレビューの右上にある要素選択ボタンを押し（`ctrl+g` でも可）、その見出しをクリックします。すると会話の入力欄に、クリックした要素のスクリーンショットと HTML、CSS セレクタが入ります。

![左にエージェントの入力欄、右に terminal-browser で開いたヒーローエリアの比較ページ。1 が要素選択ボタン、2 がクリックした見出し、3 が入力欄に入った要素のスクリーンショットと HTML・CSS セレクタ](/images/rex-terminal-browser-setup/rex-terminal-browser-hero.png)
*1 のボタンを押し、2 の見出しをクリックすると、3 の入力欄に要素の情報が入ります（エージェントは Codex）*

あとは「イマイチ。別案を10案出して」と書き足して Enter を押すだけです。「ページ見出し "ヒーローエリアの10案" がイマイチ。別案を10案出して」と打たなくても、どの要素のことかが正確に伝わります。

ターミナル上でこれができるのが [terminal-browser](https://terminal-browser.com/) です。ターミナルのペインの中に、本物のブラウザ（Chromium）を描きます。私は [Rex](https://www.superlogical.com/rex) で使っています。エージェントも同じタブを操作できるので、フォームへの入力やボタンのクリックまで任せられます。

この記事は、terminal-browser を Rex に入れた手順の記録です。入れる前にインストールスクリプトを調べると、意図しないエージェントの skill のフォルダや、VS Code 系エディタの設定まで書き換えることが分かりました。そこで、自動のセットアップを止めて入れ、エージェント向けの案内は Rex の中で起動したときだけ出す形にしました。

Rex 以外のターミナルでも、「入れる前に知っておくこと」と「導入手順」の節はそのまま使えます。

:::message
記事の内容は terminal-browser v0.19.0、Rex 1.0.1（macOS、Apple Silicon）、Claude Code、Codex で、2026-12-08 に確かめたものです。日本語の IME 入力だけは、2026-12-17 に Rex for Mac 1.0.1 で確かめ直しました。
:::

## terminal-browser でできること

主なコマンドです。

- `terminal-browser open <URL か HTML のパス>`
  今のペインをブラウザにする
- `... --split right --size 0.45`
  右に新しいペインを作って開く（`left`・`down`・`up` も可）
- `terminal-browser new-tab <URL>`
  開いているブラウザにタブを足す
- `terminal-browser ls --json`
  開いているブラウザとタブの一覧
- `terminal-browser action -- <コマンド>`
  開いているタブを操作する（`snapshot -i`・`fill`・`click`・`eval` など）
- `terminal-browser action done`
  「エージェントが操作中」の表示を消す
- `terminal-browser shutdown`
  全ブラウザを閉じ、裏で動くプロセスを止める
- `terminal-browser config list` / `set`
  設定の確認と変更

`action` は、同梱の agent-browser にそのまま渡されます。agent-browser を使ったことがあれば、同じ書き方で操作できます。

仕組みは、Electron の Chromium が描いた画面を読み取り、変わった部分だけを Kitty graphics protocol でターミナルへ送るものです。Rex は、この Kitty graphics protocol に完全対応しています（[公式の changelog](https://www.superlogical.com/rex/changelog)）。

terminal-browser には Rex 専用の処理もあります。環境変数 `REX_BLOCK` で Rex の中だと判定すると、`rex split` などの Rex の CLI を直接呼び、ブラウザを Rex の普通のペインとして作ります。Rex 側の設定やプラグインは要りません。公式サイトの対応ターミナルの一覧にも Rex が載っています。

## 入れる前に知っておくこと

[README](https://github.com/zenbu-labs/terminal-browser) と、インストールスクリプト・ソースを読んで分かった注意点です。

### 自動セットアップが、他のエージェントとエディタの設定を触る

インストールすると自動でセットアップが走り、頼んでいない場所まで書き換えます。よくありますよね、これ。正直、余計なお世話です。

- **skill の symlink を最大 5 か所に作る**: `~/.claude/skills`・`~/.codex/skills`・`~/.cursor/skills`・`~/.gemini/skills`・`~/.agents/skills`。skill を symlink で一元管理している人は、管理元のフォルダにまで入り込むことがあるので特に注意してください
- **VS Code 系エディタの `settings.json` に 1 行足す**: ターミナルで画像を出す設定（`"terminal.integrated.enableImages": true`）です。害はありませんが、断る方法もありません

skill は入れるかどうかを聞かれますが、エージェントにインストールを任せると、聞かれないまま入ります。確実に断る方法は「導入手順」で説明します。

### テレメトリが既定で ON

使用状況とクラッシュレポートの送信（送り先は PostHog の EU リージョン）が既定で有効です。設定で切れます。

### 重さと、Rex 全体が固まる不具合

中身は Chromium なので、軽くはありません。ブラウザをもう 1 つ起動するのに近い負荷を見込んでください。

静的なページなら、Rex サーバーの CPU は操作の直後に 29〜46%、静止後は約 2%、メモリは約 250 MB でした。モックアップの確認くらいなら、気にならない範囲だと思います。

避けたいのは、canvas などが動き続ける重いページです。Rex サーバーの CPU が約 100% になり、開いたペインだけでなく全セッションが固まるという報告があります（[Issue #244](https://github.com/zenbu-labs/terminal-browser/issues/244)、2026-12-08 時点で open。v0.19.0 で直ったかは未確認）。Rex を開き直しても、同じペインが復元されてまた固まるとのこと。そのときは、別のターミナルアプリから `terminal-browser shutdown` を実行すると戻るとのことです。

### Homebrew cask は古い

Homebrew の cask は 0.16.7（2026-12-04 の版）のままです（2026-12-08 時点）。v0.19.0 で入った Rex 向けの修正（Rex でブラウザの UI がくすんで見える問題など）が入っていません。この記事では公式のインストールスクリプトで入れます。

## 導入手順

方針は次の 3 つです。

- 版を固定し、スクリプトの中身を読んでから実行する
- skill は作らせない。エディタ設定の書き換えは、控えを取ったうえで受け入れる
- ブラウザを起動する前にテレメトリを切る

### 1. エディタの設定を控える

自動セットアップが書き換える前の `settings.json` を控えます。VS Code の例です。他のエディタも `~/Library/Application Support/<エディタ名>/User/settings.json` にあります。

```bash
cd ~/Library/Application\ Support/Code/User
cp -p settings.json settings.before-terminal-browser.json
chmod 600 settings.before-terminal-browser.json
```

エディタの設定には個人の値が入ることがあるので、控えは git には入れません。

### 2. skill を断る印を先に書く

インストール後の最初のコマンドで走る自動セットアップは、`~/.local/state/terminal-browser/skills-choice` が `no` なら symlink を作りません。先に書いておきます。

```bash
mkdir -p ~/.local/state/terminal-browser
printf 'no\n' > ~/.local/state/terminal-browser/skills-choice
```

インストールの最後に走る `setup` のほうは、このファイルを見ずに、skill を入れるか Y/n を聞き、答えで上書きします。そこで、手順 4 でこちらを止めます。

### 3. 版を固定してスクリプトを取得し、照合する

公式の `curl ... | bash` ではなく、版を固定した URL から保存して中身を読みます。

```bash
curl -fsSL https://terminal-browser.sh/install/v/v0.19.0 -o install-v0.19.0.sh
less install-v0.19.0.sh
```

約 100 行のシェルスクリプトで、tarball を取得して SHA256 を照合し、`~/.local/share/terminal-browser/app` に展開して、ランチャーを `~/.local/bin/terminal-browser` に置きます。sudo は使わず、シェルの rc ファイルも書き換えません。

照合に使う SHA256 は、スクリプトに埋め込まれています。スクリプトと tarball は同じ配布元から来るので、別の場所の値とも比べます。GitHub のリリースに載っている digest です。

```bash
grep -o 'darwin-arm64\.tar\.gz [0-9a-f]*' install-v0.19.0.sh
gh api repos/zenbu-labs/terminal-browser/releases/tags/v0.19.0 \
  --jq '.assets[] | select(.name == "terminal-browser-darwin-arm64.tar.gz") | .digest'
```

2 つの値が一致すれば次に進みます（digest は先頭に `sha256:` が付いて出ます。Intel Mac なら `darwin-x64`）。私の環境では一致し、サイズ（136,774,561 バイト、約 137 MB）も一致しました。なお、署名の検証の仕組みはありません。

### 4. 自動セットアップを止めて実行する

スクリプトは、環境変数 `TERMINAL_BROWSER_SKIP_SETUP` があると最後の `setup` を飛ばします。

```bash
TERMINAL_BROWSER_SKIP_SETUP=1 bash install-v0.19.0.sh
```

`~/.local/bin` に PATH が通っていなければ、追加する方法が表示されます。

### 5. テレメトリを切る

```bash
terminal-browser config set telemetry.usage off
terminal-browser config set telemetry.crashReports off
```

手順 4 で `setup` を止めても、この最初の `config set` で自動セットアップが走ります。手順 2 の印があるので skill は作られず、エディタ設定には 1 行が足されます。

### 6. 結果を確かめる

```bash
terminal-browser --version        # terminal-browser v0.19.0
terminal-browser config list      # telemetry.usage=off、telemetry.crashReports=off

# skill の symlink が無いこと（何も出なければよい）
for d in ~/.claude ~/.codex ~/.cursor ~/.gemini ~/.agents; do
  [ -L "$d/skills/terminal-browser" ] || [ -e "$d/skills/terminal-browser" ] && echo "あり: $d"
done

# エディタ設定の差分が enableImages の 1 行の追加だけであること
cd ~/Library/Application\ Support/Code/User
diff settings.before-terminal-browser.json settings.json
```

私の環境では、symlink は 0 件、エディタ設定は 3 つとも `"terminal.integrated.enableImages": true` の 1 行が足されただけでした（削除された行は無く、JSON としても読めました）。

### 版を上げるとき

`terminal-browser upgrade` は、公式のインストールスクリプトを `curl ... | bash` でそのまま実行します。スクリプトの最後の `setup` が Y/n を聞き直すので、`skills-choice` の `no` だけでは skill を断れません。エージェントの Bash から実行すると、聞かれないまま「Y」になり、5 か所に symlink ができます（v0.19.0 の `cli/src/upgrade.ts` と `cli/src/setup.ts` で確認）。

私は `upgrade` を使わず、新しい版の番号で手順 3〜6 を繰り返すことにします（エージェント任せで…）。中身を読んで照合する手順も、そのまま繰り返せます。

ソースを読む限り、`upgrade` は環境変数を引き継いでスクリプトを実行するので、`TERMINAL_BROWSER_SKIP_SETUP=1 terminal-browser upgrade` でも `setup` は止まるはずです。こちらは試していません。

## skill を Rex の中だけで効かせる

skill を置かないと、エージェントは terminal-browser の使い方を知りません。かといって全体に置くと、説明文が「snapshot, click, fill, eval」まで含む広い書き方なので、Rex の外でも agent-browser と取り合いになります。Rex の中で起動したエージェントにだけ、使い方を渡す方法を探しました。

### skill の設定では絞れない

Claude Code の skill の frontmatter には、環境変数で読み込みを切り替える項目がありません（[公式ドキュメント](https://code.claude.com/docs/en/skills)の frontmatter の一覧）。`paths` は扱うファイルのパスで絞る項目、`disable-model-invocation` は手動で呼んだときだけ使う項目で、どちらも「Rex の中だけ」には使えません。

### Rex 自身の仕組みにならう

ヒントは Rex 自身にありました。Rex の skill は全体に置かれていますが、Rex の中で起動したかどうかは、SessionStart フック（`rex skill setup` で入る `rex __internal session-start`）が判定し、Rex の中でだけ案内を出しています。

同じ形にしました。skill はどこにも置かず、SessionStart フックが `REX_BLOCK` を見て、Rex の中でだけ「terminal-browser が使える。使う前に同梱の SKILL.md を読む」と案内します。SKILL.md は本体に同梱されているので、版を上げると、案内の先も自動で新しくなります。

同梱の SKILL.md は、`~/.local/share/terminal-browser/app/skills/default/terminal-browser/SKILL.md`（Codex 用は `skills/codex/...`）です。コマンドの help 一式を含む 206 行です。この形なら、セッションの冒頭に入るのは数行の案内だけで、SKILL.md は使うときに読まれます。

### 案内フックの全文

:::details scripts/terminal-browser-session-start の全文（POSIX sh、約 30 行）

```sh:scripts/terminal-browser-session-start
#!/bin/sh
# terminal-browser-session-start ─ Rex の中で起動したエージェントにだけ terminal-browser を案内する
#
# Claude Code と Codex の SessionStart フックから呼ぶ。標準出力がセッション冒頭の文脈に入る。
# Rex の外（REX_BLOCK が無い）や、terminal-browser が入っていないときは何も出さない。
# terminal-browser の agent skill は全体に置かず、使う直前に同梱の SKILL.md を読ませる。
# 理由と経緯: docs/Rex設定の現状.md の「terminal-browser」

# フックは標準入力に JSON を渡す。使わないので読み捨てる（書き手を待たせないため）
cat >/dev/null 2>&1 || :

[ -n "${REX_BLOCK-}" ] || exit 0

TB_BIN="${HOME}/.local/bin/terminal-browser"
TB_APP="${XDG_DATA_HOME:-${HOME}/.local/share}/terminal-browser/app"
[ -x "$TB_BIN" ] || exit 0

variant=default
[ "${1-}" = "--agent" ] && [ "${2-}" = "codex" ] && variant=codex
SKILL_FILE="${TB_APP}/skills/${variant}/terminal-browser/SKILL.md"
[ -f "$SKILL_FILE" ] || exit 0

cat <<EOF
terminal-browser (a real browser rendered inside a Rex pane) is installed.

Use it in this Rex terminal when the user wants to see a page, a local HTML/Markdown file, or a dev server next to the conversation, or wants you to act on a tab already open in terminal-browser. Read ${SKILL_FILE} before the first terminal-browser command in this session.

Keep using agent-browser for headless automation, scraping, and pages the user does not need to watch.

Caution: a page with heavy, constantly animating content can freeze the Rex server (upstream issue #244). Prefer static or light pages. If Rex stops responding, the user can run \`terminal-browser shutdown\` from another terminal app.
EOF
```

:::

- 案内は英語にしました。Rex 自身の案内と同じく、エージェントが読む文だからです
- 「見せる必要のないページの自動操作は agent-browser のまま」と書き、使い分けを案内に含めています
- #244 の注意も案内に入れ、重いページを避けさせています

置き方の例です。私は設定用のリポジトリに置き、`~/.local/bin` から symlink を張っています。

```bash
# <リポジトリ> は scripts/terminal-browser-session-start を置いたリポジトリのパス
chmod +x <リポジトリ>/scripts/terminal-browser-session-start
ln -s <リポジトリ>/scripts/terminal-browser-session-start ~/.local/bin/terminal-browser-session-start
```

### フックを登録する

Claude Code は `~/.claude/settings.json` の `hooks.SessionStart` に足します。私は Rex のフックの直後に置きました。

```json:~/.claude/settings.json（hooks.SessionStart に足す 1 件）
{
  "hooks": [
    {
      "type": "command",
      "command": "/bin/sh -c '\"$HOME/.local/bin/terminal-browser-session-start\" --agent claude 2>/dev/null || true'",
      "timeout": 5
    }
  ]
}
```

Codex は `~/.codex/hooks.json` の `hooks.SessionStart` に足します。`--agent codex` を渡すと、Codex 用の SKILL.md を案内します。

```json:~/.codex/hooks.json（hooks.SessionStart に足す 1 件）
{
  "hooks": [
    {
      "type": "command",
      "command": "/bin/sh -c '\"$HOME/.local/bin/terminal-browser-session-start\" --agent codex 2>/dev/null || true'",
      "timeout": 5,
      "statusMessage": "Loading terminal-browser context"
    }
  ]
}
```

`|| true` と `2>/dev/null` は、フックが失敗してもセッションの起動を止めないためです。

### Codex はフックの承認が要る

Claude Code では、登録すれば次のセッションから案内が届きました。Codex では届きませんでした。`codex exec` で確かめると、SessionStart のフックは既存の 2 本しか走っていません。

Codex のソースを読むと、ユーザー設定に足したフックは、人が承認するまで実行しない作りでした（`codex-rs/hooks/src/engine/discovery.rs` の trust の仕組み）。承認の記録をエージェントに書かせて通す手もありますが、安全のための仕組みなのでやめました。Codex の TUI で `/hooks` を開き、足したフックを選んで `t` で承認します。

承認した後は、`codex exec` で SessionStart が 4 本走り、案内と Codex 用 SKILL.md のパスが届きました。フックの記述を変えると「Modified」になり、もう一度承認が要ります。

### 確かめ方

```bash
# Rex の中: 案内が出る
~/.local/bin/terminal-browser-session-start --agent claude </dev/null

# Rex の外を再現: 何も出ない（0 バイト）
REX_BLOCK= ~/.local/bin/terminal-browser-session-start --agent claude </dev/null | wc -c
```

最後に、Rex の中で Claude Code と Codex を起動し、案内と SKILL.md のパスが文脈に入っていることを確かめました。

## 使ってみる

### 準備

#244 に備え、Rex ではない Terminal.app を開き、`~/.local/bin/terminal-browser shutdown` を入力した状態で待機させました。Rex が固まったら Enter を押すだけです（結果的には使わずに済みました）。

試すページは、入力欄とボタンだけの静的な HTML にしました。アニメーションのあるページは試していません。

### 開いて、エージェントに操作させる

Claude Code にテスト用のページを開いて操作するよう頼むと、案内どおり最初のコマンドの前に SKILL.md を読み、次の流れで操作しました（`eval` の式は一例です）。

```bash
terminal-browser open ./test.html --split right --size 0.45
terminal-browser ls --json                     # ブラウザ 1 つ、タブ 1 つ
terminal-browser action -- snapshot -i         # 見出し・入力欄・ボタンが @e1 などの ref 付きで取れる
terminal-browser action -- fill @e2 "ながたく"
terminal-browser action -- click @e3
terminal-browser action -- eval "document.body.innerText"
terminal-browser action done
```

![Rex の左のペインで Claude Code と会話し、右のペインに terminal-browser でテスト用のページを開いた画面](/images/rex-terminal-browser-setup/terminal-browser-in-rex.png)
*動作確認に使ったテスト用のページ*

ボタンを押した結果の「こんにちは、ながたく さん」も、`eval` で読み取れました。操作中はブラウザのペインに「エージェントが操作中」の表示が出て、`action done` で消えます。

### ctrl+g で要素をエージェントに渡す

ブラウザのペインで `ctrl+g` を押し、ボタンをクリックすると、Claude Code の入力欄に次が貼られました。送信はされず、Enter を押すまで書き足せます。

```text
[<button id="greet" type="button">あいさつする</button> selector: #greet]

[Image #3]
```

`[Image #3]` は、要素を切り抜いたスクリーンショットです。「この要素の色を変えて」のように、画面で指したものをそのまま渡せます。

### 待ち受けと後片付け

- ブラウザを操作するための CDP のポートは、`127.0.0.1` だけで待ち受けていました（`lsof` で確認）。別のマシンからは届きません。同じ Mac の他のプロセスからは届きます
- テレメトリのログは作られませんでした

終わったら `terminal-browser shutdown` で閉じます。ペインが消え、プロセスと CDP のポートも無くなりました。

## 制約

### 日本語の IME 入力（Rex for Mac 1.0.1 で解消）

導入した時点では、ブラウザの入力欄で IME を日本語にして打っても、半角の英数字が入りました（コピーして `cmd+v` で貼れば入りました）。

Rex for Mac 1.0.1（2026-12-16 公開）に上げると、IME で日本語が入るようになりました。Rex の changelog には「Dead keys and input methods such as Japanese now work in programs that ask for every key as an escape code」とあります。terminal-browser はキーをエスケープシーケンスで受け取るので、この修正で直ったと見ています。

### 重いページは開かない

#244 のとおりです。開いてしまって Rex が固まったら、別のターミナルアプリから `terminal-browser shutdown` を実行します。Issue では、回避策として `render.presenter patched` と `render.fps 30` の設定が挙がっています（v0.19.0 にも同じ設定があります）。私は既定のままにしています。

### 分割の比率

Rex の CLI の `rex split` が比率の指定を無視するため、`--split` の `--size` が効かず、半分ずつに分かれる問題がありました（[Issue #258](https://github.com/zenbu-labs/terminal-browser/issues/258)、2026-12-08 時点で open）。terminal-browser 側は v0.16.1 で回避していて、v0.19.0 は、分割した後に Rex の API でペインの大きさを直す実装になっています。`--size 0.45` で開けましたが、比率は測っていません。

## 外し方

外すためのスクリプトも用意しました。`--dry-run` で対象を確かめてから実行します。

```bash
<リポジトリ>/scripts/uninstall-terminal-browser.sh --dry-run
<リポジトリ>/scripts/uninstall-terminal-browser.sh
```

やることは 3 つです。

1. 動いているブラウザを止める
2. Claude Code と Codex の SessionStart から案内フックを外す
3. 本体・データ・設定・skill の symlink をゴミ箱へ移す（`trash` コマンドを使う）

消す対象は、Homebrew の cask が `zap` で消す一覧（上流が挙げている削除対象）に、案内フックを足したものです。

:::details scripts/uninstall-terminal-browser.sh の全文（Bash、約 60 行）

```bash:scripts/uninstall-terminal-browser.sh
#!/bin/bash
# uninstall-terminal-browser.sh ─ terminal-browser と、Rex 限定の案内フックを外す
#
# 使い方: scripts/uninstall-terminal-browser.sh [--dry-run]
#   --dry-run  何も変えずに、対象だけを表示する
#
# 消すものは Homebrew cask の zap 一覧（上流の削除対象）に、このリポジトリで足したものを加えたもの。
# 削除は rm ではなく trash（ゴミ箱）で行う。何度実行してもよい。
# エディタの settings.json に terminal-browser が足した "terminal.integrated.enableImages": true は残す
# （エディタの端末で画像を出す設定で、害がないため。消すなら各エディタの設定から手で消す）。

set -u

REPO_DIR="$(cd "$(dirname "$0")/.." && pwd)"
IS_DRY_RUN=false
[ "${1-}" = "--dry-run" ] && IS_DRY_RUN=true

# 1. 動いているブラウザを止める
if [ -x "$HOME/.local/bin/terminal-browser" ]; then
  if $IS_DRY_RUN; then
    echo "would run: terminal-browser shutdown"
  else
    "$HOME/.local/bin/terminal-browser" shutdown || true
  fi
fi

# 2. Claude Code と Codex の SessionStart からフックを外す
dry_flag=""
$IS_DRY_RUN && dry_flag="--dry-run"
/usr/bin/python3 -I "$REPO_DIR/scripts/remove-terminal-browser-hooks.py" $dry_flag \
  "$HOME/.claude/settings.json" "$HOME/.codex/hooks.json"

# 3. 本体・データ・設定・skill のリンクをゴミ箱へ
shopt -s nullglob
targets=(
  "$HOME/.local/bin/terminal-browser"
  "$HOME/.local/bin/terminal-browser-session-start"
  "$HOME/.local/share/terminal-browser"
  "$HOME/.local/share"/terminal-browser-*
  "$HOME/.local/state/terminal-browser"
  "$HOME/.local/state"/terminal-browser-*
  "$HOME/.cache"/terminal-browser-*
  "$HOME/.config/terminal-browser"
  "$HOME/Library/Application Support"/terminal-browser-*
  "$HOME/.claude/skills/terminal-browser"
  "$HOME/.codex/skills/terminal-browser"
  "$HOME/.cursor/skills/terminal-browser"
  "$HOME/.gemini/skills/terminal-browser"
  "$HOME/.agents/skills/terminal-browser"
)
for target in "${targets[@]}"; do
  if [ -e "$target" ] || [ -L "$target" ]; then
    if $IS_DRY_RUN; then
      echo "would trash: $target"
    else
      trash "$target" && echo "trashed: $target"
    fi
  fi
done

echo "Codex の /hooks の承認記録（~/.codex/config.toml の hooks.state）は残る。フックが消えれば使われない。"
echo "この後 git status を見て、記録を更新してコミットする。"
```

:::

:::details scripts/remove-terminal-browser-hooks.py の全文（Python、約 50 行）

```python:scripts/remove-terminal-browser-hooks.py
"""Claude Code と Codex の SessionStart から terminal-browser-session-start のフックを外す。

使い方: python3 -I remove-terminal-browser-hooks.py [--dry-run] <hooks を含む JSON ファイル>...
uninstall-terminal-browser.sh から呼ぶ。対象のフックが無ければ何もしない（何度実行してもよい）。
"""

import json
import sys
from pathlib import Path

MARKER = "terminal-browser-session-start"


def remove_hooks(path: Path, is_dry_run: bool) -> None:
    if not path.is_file():
        print(f"skip (no file): {path}")
        return
    original_text = path.read_text(encoding="utf-8")
    data = json.loads(original_text)
    # 元の末尾の改行の有無を保つ（Codex の hooks.json は末尾に改行が無い）
    trailing_newline = "\n" if original_text.endswith("\n") else ""
    session_start = data.get("hooks", {}).get("SessionStart", [])
    kept = [
        entry
        for entry in session_start
        if not any(MARKER in hook.get("command", "") for hook in entry.get("hooks", []))
    ]
    removed_count = len(session_start) - len(kept)
    if removed_count == 0:
        print(f"no hook: {path}")
        return
    if is_dry_run:
        print(f"would remove {removed_count} SessionStart entry: {path}")
        return
    data["hooks"]["SessionStart"] = kept
    path.write_text(json.dumps(data, indent=2, ensure_ascii=False) + trailing_newline, encoding="utf-8")
    print(f"removed {removed_count} SessionStart entry: {path}")


def main() -> int:
    args = sys.argv[1:]
    is_dry_run = "--dry-run" in args
    for name in (arg for arg in args if arg != "--dry-run"):
        remove_hooks(Path(name).expanduser(), is_dry_run)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

:::

フックの取り外しは、設定ファイルの写しで先に試しました。1 回目は、末尾に改行の無い Codex の `hooks.json` に改行が足されてしまったので、元の改行の有無を保つように直しています。直した後は、足した部分（Claude Code 9 行、Codex 10 行）だけが消えました。

スクリプトの後も残るものが 2 つあります。

- エディタ設定の `enableImages` の 1 行。害が無いので残します。消すなら、控えで上書きせず、その 1 行だけを消します（導入後にエディタで変えた設定を失わないため）
- Codex の承認の記録（`~/.codex/config.toml` の `hooks.state`）。フックが消えれば使われません

## 使ってみて

いちばん便利なのは `ctrl+g` です。直してほしい箇所をカーソルで選んで、そのままエージェントに渡せます。「右上のボタン」のように言葉で場所を説明しなくて済みます。

一方で、chrome-devtools や agent-browser が要らなくなるわけではありません。見せる必要のない自動操作や計測は、これまでどおりそちらを使います。[前に書いたエージェントとブラウザの記事](https://zenn.dev/takna/articles/ai-agent-browser-tools)で道具を整理したばかりなのに、エージェントが使うブラウザがまた 1 つ増えたのは、なんだかなぁという気持ちもあります。

## まとめ

- terminal-browser は、Rex のペインに本物のブラウザを描き、エージェントの操作と `ctrl+g` による要素の受け渡しができます
- セットアップは、5 か所への skill の symlink と、VS Code 系エディタの設定の書き換えを行います。skill は `skills-choice` に `no` を先に書き、インストールの最後の `setup` を止めれば断れます。`upgrade` では断れないので、版を上げるときも同じ手順で入れます。エディタ設定は断れないので、控えを取ります
- 版を固定したスクリプトを読み、SHA256 を GitHub のリリースの digest とも照合し、`TERMINAL_BROWSER_SKIP_SETUP=1` で入れました。テレメトリはブラウザの起動前に切ります
- skill は置かず、`REX_BLOCK` があるときだけ案内を出す SessionStart フックで、Rex の中のエージェントにだけ使い方を渡します。Codex は `/hooks` での承認が要ります
- 日本語の IME 入力は、Rex for Mac 1.0.1 で直りました。重いページは開かず、固まったら別のターミナルから `terminal-browser shutdown` を実行します
