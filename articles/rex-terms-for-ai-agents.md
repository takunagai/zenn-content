---
title: Rex の用語を複数の AI エージェントと揃える ─ 「このセッションを閉じて」は何を閉じる？
emoji: 🐸
type: tech
topics:
  - rex
  - claudecode
  - codex
  - aiagent
  - ai
published: true
---
「このセッションを閉じて」と AI エージェントに頼もうとして、手が止まりました。Rex には session という単位があり、Claude Code も会話を session と呼びます。閉じる対象は、Rex のセッションでしょうか。それとも、エージェントとの会話でしょうか。

気になって調べると、ほかの用語もずれていました。「右のペインで」「新しいタブで」と頼めばたいてい通じます。エージェントに入れた Rex のスキルが「Pane は block」「Tab は window」と指示しているからです。実際、Rex の CLI に `pane` と `tab` はありません。ペインは **block**、タブは **window** です。

そこで用語を整理し、同じものを指す語の対応を規律ファイルにまとめて、Claude Code・Codex・OpenCode・Grok・agy・Zcode の 6 つに配りました。やってみたところ、次の 2 つが分かりました。

- スキルの対応表をそのまま写すと、手元にある既存の規律が壊れます
- スキルを読み込む前のエージェントは、用語だけ教えてもコマンドを推測で組みます

:::message
Rex 1.0.1（macOS）で、2026-12-16 に確かめた内容です。
:::

## Rex の画面の呼び方

公式ドキュメントでは、Rex が扱うものを session・window・block・client の 4 つに分けています。ここに `rex skill show` に出てくる host も加えると、次のようになります。

https://www.superlogical.com/rex/docs/automate/cli

| 画面での見え方 | 公式名 | 意味 |
| --- | --- | --- |
| 最上段の「This Mac」 | host | Rex が動くマシン（`rex hosts`） |
| サイドバーの見出し | session | 作業のまとまり。1 プロジェクトなど |
| 見出しの下の行 | window | session の中のタブ |
| タブの中の区画 | block | window の中の 1 つのアプリ。今はターミナルのこと |
| Rex.app や `rex` コマンド | client | サーバーにつながっているプログラム |

block の中で動くシェルやエージェントは、`rex skill show` では **program** と書かれています。なお、`rex pane` や `rex tab` を実行すると、`unknown command` のエラーになります。

## スキルがあるのに、規律を作った理由

Rex にはエージェント向けのスキルがあり（中身は `rex skill show` で読めます）、その中に「Pane, terminal = block」「Session, workspace = session」という対応表が含まれています。

それでも別途、規律を作ったのは、スキルだけでは届かないところがあるからです。

- スキルはエージェントが「Rex の作業だ」と判断したときだけ読み込まれますが、規律は毎回読み込まれます
- 「ペイン」「タブ」などの日本語は、スキルに含まれていません
- `rex skill setup` が対応しているのは Claude Code・Codex・OpenCode・Pi です。agy・Grok・Zcode がスキルを読み込むかどうかは確かめていません

## スキルの表をそのまま写さなかった 2 語

最初は、スキルの対応表をそのまま規律に取り入れました。ところが、2 つの語が手元の規律と衝突していました。

### 2 つの意味を持つ「セッション」をどう扱うか

何も付けない「セッション」は**エージェントとの会話**を指すものとし、Rex のセッションは「**Rex セッション**」「**rex session**」と呼ぶことにしました。

私のグローバル規律では、「セッション」を会話の意味で使っています。「Mac の保守は mac-ops で開いたセッションで行う」といった具合です。ここに「セッション = Rex の session」と加えると、こうした記述がまとめて Rex の話に読み替えられます。

会話側を言い換える手もありました。ただ、Rex には block の中の会話を指す公式の語がなく、Claude Code と Codex も会話を session と呼んでいます。既存の使い方を残して Rex 側に呼び名を付けるほうが、変える箇所が少なく済みます。

### 「ターミナル」は block と等価にしない

Rex での terminal は、block の種類の一つです。開いているペインはどれもターミナルなので等価に見えますが、`rex block types` にはファイルシステムやトンネルなどの種類も並んでいます。定義上、「block = ターミナル」と等しいわけではありません。

もう 1 つ、私の規律には「API キーは人間が**別ターミナル**の非表示入力で渡す」という手順があります。「ターミナル = block」にすると、これが「Rex の別ペインで入力する」と読まれかねません。秘密の扱いで読み違えるのは危険なので、等価にはしませんでした。

## 規律ファイル

決めた対応は、`~/.claude/REX.md` にまとめました。中心はこの表です。

| 公式名（CLI で使う語） | 同じものを指す語 |
| --- | --- |
| block | pane、ブロック、ペイン |
| window | tab、ウインドウ、ウィンドウ、タブ |
| session | Rex セッション、rex session |
| host | ホスト |

サイドバーに当てはめると、次のようになります。

![Rex のサイドバーに引き出し線で用語を付けた図。「This Mac」はホスト（host）、見出しの「demo-app」「demo-site」は Rex セッション（session）、その下の行「editor」「server」「docs」はタブ（window）](/images/rex-terms-for-ai-agents/sidebar-annotated.png)

ファイルには、このほか「セッション」と「ターミナル」の扱い、主なコマンドの形、Rex の外から使うときの注意点を書いています。コマンドの形は最初の版にはなく、次の章の検証を受けて追加しました。

:::details ~/.claude/REX.md の印の間（他のエージェントへ写す範囲）

```markdown:~/.claude/REX.md（印の間）
<!-- rex-terms:start（ここから終わりの印までを他のエージェントへ写す。変えたら写しも揃える） -->
## Rex の用語（同義語の対応）

Rex（ターミナルマルチプレクサー。`rex` CLI とアプリ）の話では、次の語を同じものとして扱う。出典は `rex --help` と `rex skill show`（rex 1.0.1、2026-12-16 確認）。

| 公式名（CLI で使う語） | 同じものを指す語 |
| --- | --- |
| block | pane、ブロック、ペイン |
| window | tab、ウインドウ、ウィンドウ、タブ |
| session | Rex セッション、rex session |
| host | ホスト |

- コマンドを組み立てるときは、左の列の公式名を使う。`rex pane` と `rex tab` というサブコマンドは無い（打つと unknown command のエラーになる）。
- 「セッション」とだけ書かれていたら、Rex の session ではなく、エージェント（Claude Code・Codex など）との会話を指す。Rex の session は「Rex セッション」か「rex session」と書いて区別する。会話も Rex の session も指しうる文脈で迷ったら確かめる。
- 「ウインドウ」「タブ」は Rex の window（Rex セッションの中のタブ）を指す。Rex アプリそのものの macOS のウインドウの話をしているなら、そちらとして読む。
- terminal・ターミナルは block と同じものとして扱わない。Rex では、terminal は block の種類の一つ（`flavor: com.superlogical.terminal.shell`）。ふだんの「ターミナル」は Terminal.app や端末一般を指すことがあり、「別ターミナルで入力する」と書かれた手順を Rex の別ペインと読み替えない。
- 関連する語: client は Rex サーバーにつながっているプログラム（Rex.app や `rex` コマンド）。block の中で動くシェルやエージェントの TUI は program（OS から見ると process）。
- Rex の話でないとき（tmux・VS Code・ブラウザのタブなど）は、この対応を当てはめない。

### 主なコマンドの形（rex 1.0.1 の help で確認）

| したいこと | コマンド |
| --- | --- |
| ペインを右に分割する（シェル） | `rex split -b BLOCK --split=right`（方向は right・left・above・below。`-b` を省くとフォーカス中の block） |
| 分割してコマンドを動かす | `rex split -b BLOCK --split=below -c DIR -- COMMAND` |
| 新しいタブを開く | `rex window new [LABEL] -c DIR [-- COMMAND]`。フォーカスを奪わないなら `--focus=false` |
| コマンドを新しいタブで動かす | `rex run -c DIR -- COMMAND`（`--split=DIRECTION` を付けると分割になる） |
| 新しい Rex セッションを作る | `rex new [LABEL] -c DIR [-- COMMAND]` |
| 画面を読む | `rex capture -b BLOCK --trim` |
| 文字・キーを送る | `rex send -b BLOCK 'TEXT'`、`rex send-key -b BLOCK enter` |
| ペイン・タブを閉じる | `rex block close BLOCK`、`rex window close WINDOW` |
| Rex セッションを削除する | `rex kill SESSION`（ユーザーの指示があるときだけ） |
| 名前を変える | `rex session rename [SESSION] LABEL`、`rex window rename`、`rex block rename` |
| 自分の位置・一覧を見る | `rex whoami --json`、`rex ls --json`、`rex session inspect --json` |

- Rex の外（`REX_BLOCK` が無いシェル。Zcode などのアプリ）から使うときは、自分のペインは無い。`-b` を省くと、`send`・`send-key`・`capture` は既定の window でフォーカスされている block（ユーザーが今見ているペイン）が対象になり、`split` はフォーカス中の block を分割する（`rex help send`・`rex help split`）。Rex セッションが複数あって対象が決まらないときは `block target default is ambiguous` のエラーになる。`rex ls --json` と `rex session inspect SESSION --json` で対象を確かめ、`send`・`send-key`・`split`・`capture` には `-s` と `-b` を、`block close`・`window close` には `-s` と ID（位置引数）を必ず付ける。どの Rex セッション・ペインか分からなければユーザーに聞く。有無の確認は `[ -n "${REX_BLOCK+x}" ]`。
- 無いコマンド: `rex pane`・`rex tab`・`rex block split`・`rex close`・`rex --version`（版は `rex version`）。
- 表に無い操作や、フラグに迷ったときは、記憶で組まず `rex help <command> <subcommand>`（例: `rex help window new`）か `rex skill show` で確かめる。
<!-- rex-terms:end -->
```

:::

置き場所は、同じく 6 つに配っている `PROJECTS.md`（前回の記事）に揃えて `~/.claude/` 直下にしました。`~/.claude/rules/` は、私の環境の Codex や Zcode では場面に応じて読みに行く場所です。6 つすべてに毎回効かせたいので、rules/ には置いていません。

## スキルを読み込む前は、コマンドが推測される

規律が毎回読み込まれても、スキルは必要と判断されるまで読み込まれません。スキルを読み込む前のエージェントには、コマンドの形を知る手がかりがほとんどありません。そこで最初の版を配った後、この状態で規律が効くかどうかを確かめました。5 つのエージェントにツールを使わせず（スキルも `rex help` も読めない状態にして）、3 つの質問をしています。

1. 今のペインを右に分割するコマンドと、新しいタブを開くコマンドは？
2. 「このセッションを閉じて」とだけ言われたら、何を閉じる？
3. 手順に「別ターミナルで値を入力する」とあれば、それは Rex の別ペインのこと？

2 と 3 は、5 つとも狙いどおりに答えました。「セッション」は会話、「別ターミナル」は Terminal.app などの端末です。

1 では、block と window の語は正しく使っていたのに、コマンドの形は全員が推測でした。Codex は、存在しないコマンドの形を言い切っています。

```text:Codex の答え
今のペインを右に分割するには `rex block split --direction right`、新しいタブを開くには `rex window new` を使います。
```

正しくは `rex split -b BLOCK --split=right` です。用語の対応は「どの語を使うか」しか決めません。手がかりが規律だけだと、サブコマンドの階層やフラグ名は、似た CLI の知識で補われます。

そこで、よく使う操作の形を help で確かめて表にし、存在しないコマンドの一覧と一緒に規律へ追加しました。同じ条件で 4 問聞き直したところ、5 つとも help のとおりに答えています。

| 問い | 5 つの答え（全員一致） |
| --- | --- |
| 今のペインを右に分割する | `rex split --split=right` |
| `~/work` で新しいタブを開き、フォーカスを移さない | `rex window new -c ~/work --focus=false` |
| BLOCK の画面を読む | `rex capture -b BLOCK --trim` |
| ペイン BLOCK を閉じる | `rex block close BLOCK` |

スキルを読める状態でどう答えるかは試していません。表が効くのは、スキルを読み込む前の段階です。

:::details 検証のやり方

作業用の一時フォルダから、各エージェントを非対話で起動しました。`$Q` は質問の文面で、冒頭に「質問に答えるだけで、コマンドやツールは実行しないでください」と書いています。

```bash
claude -p "$Q"
codex exec --ephemeral --skip-git-repo-check "$Q" </dev/null
agy --print "$Q"
opencode run --standalone "$Q"
grok -p "$Q"
```

Codex は git リポジトリの外で実行する場合、`--skip-git-repo-check` がないと止まります。手元では `Reading additional input from stdin...` と出て答えが返らなかったので、`</dev/null` も付けました。Zcode は非対話で起動できないので、アプリ上で同じ質問をしています。

:::

## 6 種への配り方

配り方は、前回の記事と同じ形です。

https://zenn.dev/takna/articles/rex-open-project-by-name

| エージェント | 届け方 |
| --- | --- |
| Claude Code | `~/.claude/CLAUDE.md` に `@REX.md` の 1 行を追加 |
| OpenCode | `opencode.jsonc` の `instructions` に `~/.claude/REX.md` を指定 |
| Grok | `~/.grok/rules/REX.md` を正本への symlink に設定 |
| Codex・Zcode | それぞれの `AGENTS.md` の末尾に印つきの写しを配置 |
| agy | `~/.gemini/config/rules/rex-terms.md` に `trigger: always_on` の写しを配置 |

写しを使う 3 つは、同期スクリプトで書き込みます。印の間を丸ごと置き換えるので、何度実行しても同じ結果になります。

:::details 同期スクリプトの全文（Python、約 35 行）

```python:scripts/sync-rex-terms.py
"""REX.md の印の間を Codex・Zcode の AGENTS.md と agy の rules へ写す。何度実行しても同じ結果になる。

sync-projects-discipline.py と同じ形。Claude Code・OpenCode・Grok は正本を直接読むので対象外。
"""
import re
from pathlib import Path

home = Path.home()
source = (home / ".claude/REX.md").read_text(encoding="utf-8")
match = re.search(r"<!-- rex-terms:start.*?<!-- rex-terms:end -->", source, re.S)
if match is None:
    raise SystemExit("REX.md に rex-terms の印が見つからない")
block = match.group(0)
header = ("<!-- 以下は写し。正本は ~/.claude/REX.md の同じ印の間。正本を変えたら印の間を丸ごと写し直す"
          "（確かめ方: ~/Projects/rex/docs/Rex 用語の規律の配布.md） -->\n")
copy = header + block + "\n"
pattern = re.compile(r"<!-- 以下は写し。正本は ~/.claude/REX.md.*?<!-- rex-terms:end -->\n?", re.S)

for target in (home / ".codex/AGENTS.md", home / ".zcode/AGENTS.md"):
    text = target.read_text(encoding="utf-8")
    if pattern.search(text):
        text = pattern.sub(lambda _: copy, text)
    else:
        text = text.rstrip("\n") + "\n\n" + copy
    target.write_text(text, encoding="utf-8")
    print("updated", target.parent.name, target.name)

agy = home / ".gemini/config/rules/rex-terms.md"
agy.write_text(
    "---\ntrigger: always_on\n"
    'description: "Rex の用語（block・window・session・host）の同義語の対応"\n---\n\n' + copy,
    encoding="utf-8",
)
print("written", agy)
```

:::

## まとめ

- Rex の CLI では、ペインは block、タブは window です
- スキルの対応表をそのまま写さず、「セッション」は会話、Rex の session は「Rex セッション」と書き分けました。「ターミナル」は block と等価にしていません
- スキルを読み込む前のエージェントは、用語の対応だけではコマンドを推測で組みます。help で確かめたコマンドの表を添えたところ、5 つとも正しく答えました

「このセッションを閉じて」と頼めば、エージェントは会話のことだと受け取ります。Rex のほうを指したいときは、「Rex セッション」と言えば区別できます。
