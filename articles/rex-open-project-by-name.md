---
title: プロジェクトを名前で開く ─ Rex の cmd+o と、AI エージェント 6 種で共有する projects CLI
emoji: 🐸
type: tech
topics:
  - rex
  - claudecode
  - lua
  - python
  - ai
published: true
---

![Rex のコマンドパレットに出したプロジェクトの一覧。「web」で絞り込むと、一致した文字が赤く光り、行の右端に置き場所が出る](/images/rex-open-project-by-name/open-project-picker.png)
*架空のプロジェクト名で再現した画面です（実機のスクリーンショットではありません）*

`~/Projects` には、直下だけで 90 を超えるフォルダがあります。どれかで作業を始めるたびに、ターミナルでフォルダへ移動し、Claude Code を起動していました。これが地味に面倒でした。会話の途中で「続きは別のプロジェクトのセッションで」と引き継ぐときも、わざわざフルパスを書いていました。

そこで、プロジェクトを名前で扱えるようにしました。

- Rex で `cmd+o` を押すとプロジェクトの一覧が出て、選ぶとそのプロジェクトのセッションが開く（左に Claude Code、右にシェル）。開いていれば、そのセッションへ切り替わる
- `~/Projects/Client/<案件>` のような入れ子のフォルダも、目印で見分けて一覧に並べる
- AI エージェントに「〇〇 プロジェクトの」と言えば、エージェントが `projects find` で場所を引く。同じ規律を Claude Code・Codex・OpenCode・Grok・agy・Zcode の 6 つに配り、Zcode 以外の 5 つで動くことを確かめた

Rex を使っていない方も、CLI と規律の部分はそのまま使えます。Rex 標準の機能や sesh との違いは、後半の「既存の手段との違い」で比べています。

:::message
記事の内容は Rex 1.0.1（macOS）で、2026-12-07 に確かめたものです。
:::

## 全体像

名前からフォルダを導き出す処理を CLI 1 本にまとめ、Rex とエージェントの両方から同じものを使います。

```text
projects（CLI。見分け方の正本）  ←  呼び名の表 ~/.config/projects/aliases.tsv
  ├── Rex: cmd+o の一覧（init.lua は projects list の出力を並べるだけ）
  └── エージェント 6 種: 規律「名前で言われたら projects find で引く」
```

見分け方を CLI に一本化しておけば、Rex とエージェントで判定がずれません。記事では CLI から説明します。

## projects CLI ─ 名前から場所を引く

### 対応表ではなく CLI にした理由

エージェントに名前を通じさせるだけなら、「呼び名 → パス」の対応表を `CLAUDE.md` などに書く手もあります。ただ、プロジェクトを足したり動かしたりするたびに表が古くなります。表は持たず、聞かれたその場でフォルダを走査して導き出すことにしました。表に書くのは、フォルダ名と違う呼び名だけです。

### 入れ子のプロジェクトの見分け方

`~/Projects` の直下がすべてプロジェクトなら、直下のフォルダを並べるだけで済みます。私の場合は `Client/` のように案件をまとめるフォルダがあり、その中に案件ごとのプロジェクトが入っています。そこで、目印で見分けることにしました。目印は `.git`・`AGENTS.md`・`CLAUDE.md` のどれかです。

- 目印があるフォルダはプロジェクト。その中には潜らない
- 目印が無く、配下に目印付きのフォルダがあるものはまとめ用。それ自体は出さず、中身を同じ規則で出す（3 階層まで）
- どちらでもないフォルダは、目印の無いプロジェクトとして出す

ラベルは `~/Projects` からの相対パスです。Rex のセッション名にも、このラベルをそのまま使います。

```text
~/Projects
├── blog-engine/        .git あり                   → blog-engine
├── Client/             目印なし・配下に目印付きあり → まとめ用（自体は出ない）
│   ├── example-shop/   .git あり                   → Client/example-shop
│   └── sample-lp/      目印なし                    → Client/sample-lp
└── memo/               目印なし・配下にも無し       → memo
```

`~/Projects` の外にある Obsidian の Vault（`~/Documents` の `vault-*` など）も一覧に入れています。こちらは直下のフォルダを名前で拾うだけです。

### CLI の全文

Python 3 の標準ライブラリだけで書いています。

:::details scripts/projects の全文（Python、約 140 行）

```python:scripts/projects
#!/usr/bin/python3 -I
"""プロジェクト名からフォルダの場所を引く CLI。

Rex の open_project（config/init.lua）とエージェントの共通の窓口。判定の正本はこのファイル。

  projects list [--json]          全プロジェクトを「ラベル<TAB>パス<TAB>グループ」で出す
  projects find NAME [--json]     名前・呼び名で探す。見つからなければ終了コード 1

見分け方（2026-12-07 ユーザー判断）:
  ~/Projects 配下は、目印（.git / AGENTS.md / CLAUDE.md）があるフォルダをプロジェクトとし、中には潜らない。
  目印が無く、配下に目印付きのフォルダがあるものは「まとめ用」として中身を出す（3 階層まで）。
  どちらでもないフォルダは、目印の無いプロジェクトとして出す。
  Vault は ~/Documents の vault-* / valult-* と ~/syncthing の vault-*。

呼び名の表: ~/.config/projects/aliases.tsv（git の管理外）。1 行に「呼び名<TAB>ラベル」。# で始まる行は無視。
"""

import json
import sys
import unicodedata
from pathlib import Path

HOME = Path.home()
PROJECTS_DIR = HOME / "Projects"
PROJECTS_MAX_DEPTH = 3
MARKERS = (".git", "AGENTS.md", "CLAUDE.md")
SKIP_DIRS = {"node_modules", "vendor"}
VAULT_ROOTS = (
    (HOME / "Documents", ("vault-", "valult-"), "Documents"),
    (HOME / "syncthing", ("vault-",), "syncthing"),
)
ALIASES_FILE = HOME / ".config" / "projects" / "aliases.tsv"


def nfc(text):
    """macOS はファイル名を NFD（濁点を分けた形）で返すため、ラベルと比較は NFC にそろえる。"""
    return unicodedata.normalize("NFC", text)


def subdirs(directory):
    try:
        entries = sorted(directory.iterdir(), key=lambda p: p.name.lower())
    except OSError:
        return []
    return [p for p in entries
            if not p.name.startswith(".") and p.name not in SKIP_DIRS and p.is_dir()]


def is_marked(directory):
    return any((directory / marker).exists() for marker in MARKERS)


def has_marked_descendant(directory, depth):
    if depth > PROJECTS_MAX_DEPTH:
        return False
    for child in subdirs(directory):
        if is_marked(child) or has_marked_descendant(child, depth + 1):
            return True
    return False


def walk(directory, depth, found):
    for child in subdirs(directory):
        if not is_marked(child) and depth < PROJECTS_MAX_DEPTH and has_marked_descendant(child, depth + 1):
            walk(child, depth + 1, found)
        else:
            found.append(child)


def list_projects():
    projects = []
    found = []
    walk(PROJECTS_DIR, 1, found)
    for path in found:
        projects.append({"label": nfc(str(path.relative_to(PROJECTS_DIR))), "path": str(path), "group": "Projects"})
    for root, prefixes, group in VAULT_ROOTS:
        for path in subdirs(root):
            if path.name.startswith(prefixes):
                projects.append({"label": nfc(path.name), "path": str(path), "group": group})
    return projects


def load_aliases():
    aliases = {}
    try:
        lines = ALIASES_FILE.read_text(encoding="utf-8").splitlines()
    except OSError:
        return aliases
    for line in lines:
        if not line.strip() or line.lstrip().startswith("#"):
            continue
        parts = line.split("\t")
        if len(parts) >= 2:
            aliases.setdefault(nfc(parts[1].strip()), []).append(nfc(parts[0].strip()))
    return aliases


def find(projects, query):
    """完全一致（ラベル・フォルダ名・呼び名）を先に、部分一致を後に返す。大文字小文字は区別しない。"""
    needle = nfc(query.strip()).lower()
    aliases = load_aliases()
    exact, partial = [], []
    for project in projects:
        names = [project["label"], nfc(Path(project["path"]).name)] + aliases.get(project["label"], [])
        lowered = [name.lower() for name in names]
        if needle in lowered:
            exact.append(project)
        elif any(needle in name for name in lowered):
            partial.append(project)
    return exact + partial


def emit(projects, as_json):
    if as_json:
        print(json.dumps(projects, ensure_ascii=False))
    else:
        for project in projects:
            print(f"{project['label']}\t{project['path']}\t{project['group']}")


def main(argv):
    as_json = "--json" in argv
    args = [arg for arg in argv if arg != "--json"]
    if not args or args[0] in ("-h", "--help"):
        print(__doc__.strip())
        return 0
    command = args[0]
    projects = list_projects()
    if command == "list" and len(args) == 1:
        emit(projects, as_json)
        return 0
    if command == "find" and len(args) >= 2:
        matches = find(projects, " ".join(args[1:]))
        emit(matches, as_json)
        return 0 if matches else 1
    print("使い方: projects list [--json] / projects find NAME [--json]", file=sys.stderr)
    return 2


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

:::

`PROJECTS_DIR` と `VAULT_ROOTS` は、自分の環境に合わせて書き換えてください（Vault が無ければ `VAULT_ROOTS = ()`）。1 行目の `-I` は、環境変数などに左右されないよう Python を隔離モードで動かす指定です。

置き方の例です。私は設定用のリポジトリに置き、PATH の通った場所から symlink を張っています。

```bash
# <リポジトリ> は scripts/projects を置いたリポジトリのパス
chmod +x <リポジトリ>/scripts/projects
ln -s <リポジトリ>/scripts/projects ~/.local/bin/projects
```

### 使い方

```console
$ projects find example-shop
Client/example-shop	~/Projects/Client/example-shop	Projects
```

出力は `ラベル<TAB>パス<TAB>グループ` です（実際のパスは絶対パスで出ます。ここでは `~` に縮めています）。

- ラベル・フォルダ名・呼び名の完全一致を先に、部分一致を後に出す。大文字と小文字は区別しない
- 見つからなければ終了コード 1
- `projects list` で全件、`--json` を付けると JSON

### 呼び名の表

フォルダ名と違う呼び名は、`~/.config/projects/aliases.tsv` に 1 行 1 件、`呼び名<TAB>ラベル` で書きます。

```text
# 呼び名<TAB>ラベル
ブログ	blog-engine
ショップ	Client/example-shop
```

取引先の名前も入るので、この表は git で管理せず、権限を 600 にしています。

```bash
mkdir -p ~/.config/projects
touch ~/.config/projects/aliases.tsv
chmod 600 ~/.config/projects/aliases.tsv
```

## Rex の cmd+o ─ 1 プロジェクト = 1 セッション

### セッション単位にする理由

[Rex](https://www.superlogical.com/rex) は、ネイティブのターミナルアプリとマルチプレクサーを組み合わせたターミナルです。セッションの中にタブがあり、タブを分割してペインを並べます。

1 プロジェクトを 1 セッションにして、セッションのラベルを CLI のラベルにそろえました。サーバーやテスト用のターミナルは、同じセッションにタブを足します。こうしておくと、セッションの一覧がそのまま「いま開いているプロジェクト」の一覧になります。

### アクションの全文

`init.lua`（`~/.config/rex/init.lua`）に追記します。[前回の記事](https://zenn.dev/takna/articles/rex-annotate-japanese-setup)と同じく、目印の行で囲み、後で外せるようにしています。

:::details init.lua に追記するアクションの全文（Lua、約 120 行）

```lua:~/.config/rex/init.lua（追記）
-- >>> open-project（2026-12-07 導入。詳細は docs/Rex設定の現状.md の「プロジェクトを開く」）
-- cmd+o かコマンドパレットの「プロジェクトを開く」で一覧を出し、選んだフォルダを開く。
-- 1 プロジェクト = 1 セッション。セッションのラベルは ~/Projects からの相対パス（例: Client/<案件>）、
-- Vault はフォルダ名。
-- 同じラベルのセッションがあればそこへ切り替え、無ければ左 claude・右シェルのタブで作る。
-- claude はシェルに打ち込んで起動する（.zshrc の PATH を使うため。終了してもシェルが残る）。
--
-- 一覧と見分け方の正本は scripts/projects（~/.local/bin/projects）。エージェントも同じ CLI で名前を引く。
-- ここでは判定を持たず、CLI の出力（ラベル<TAB>パス<TAB>グループ）を並べるだけ。
local HOME = os.getenv("HOME")
local PROJECTS_DIR = HOME .. "/Projects"
local PROJECTS_CLI = HOME .. "/.local/bin/projects"
local CLAUDE_SHARE = 0.6 -- 左の claude ペインの幅の割合

local function basename(path)
  return path:match("([^/]+)/*$")
end

-- CLI と同じ規則: ~/Projects 配下は相対パス、それ以外はフォルダ名（path を直接渡されたとき用）
local function session_label(path)
  local prefix = PROJECTS_DIR .. "/"
  if path:sub(1, #prefix) == prefix then return path:sub(#prefix + 1) end
  return basename(path)
end

local function list_projects()
  local r, err = rex.exec({ PROJECTS_CLI, "list" })
  if r == nil then error("projects CLI を起動できない: " .. tostring(err), 0) end
  if not r.ok then error("projects CLI が失敗した: " .. r.stderr, 0) end
  local entries = {}
  for line in r.stdout:gmatch("[^\n]+") do
    local label, dir, group = line:match("^([^\t]+)\t([^\t]+)\t([^\t]+)$")
    if label then entries[#entries + 1] = { label = label, path = dir, group = group } end
  end
  return entries
end

local function session_by_label()
  local list, err = rex.call("session.list")
  if err ~= nil then error(err, 0) end
  local by_label = {}
  for _, s in ipairs(list.sessions or {}) do by_label[s.label] = s.session_id end
  return by_label
end

local function project_items(open_labels)
  local items = {}
  for _, entry in ipairs(list_projects()) do
    local label = entry.label
    items[#items + 1] = {
      id = entry.path,
      title = label,
      detail = open_labels[label] and (entry.group .. " ・ 開いている") or entry.group,
    }
  end
  return items
end

local function show_session(session_id)
  -- CLI から rex do で呼ぶとクライアントが無いことがあるので、失敗しても作成は成功扱い
  pcall(rex.client.queue, "session.select", { session_id = session_id })
end

local function open_project(path)
  local label = session_label(path)
  local existing = session_by_label()[label]
  if existing then
    show_session(existing)
    return { session_id = existing, created = false }
  end
  local claude = rex.layout.block{
    flavor = "com.superlogical.terminal.shell",
    options = { cwd = path, initial_input = "claude\r" },
  }
  local shell = rex.layout.block{
    flavor = "com.superlogical.terminal.shell",
    options = { cwd = path },
  }
  local created, err = rex.call("session.create", {
    label = label,
    initial_windows = { { window_label = label, layout = rex.layout.horizontal(CLAUDE_SHARE, claude, shell) } },
  })
  if err ~= nil then error(err, 0) end
  show_session(created.session_id)
  return { session_id = created.session_id, created = true }
end

rex.action{
  name = "open_project",
  title = "プロジェクトを開く",
  description = "~/Projects と Vault のフォルダから選び、そのプロジェクトのセッションを開く",
  keywords = "project open session vault プロジェクト",
  -- path: 一覧を出さずに開く / list: 開かずに一覧の中身を返す（どちらも CLI からの確認用）
  args = { path = "string?", list = "boolean?" },
  run = function(ctx, args)
    local path = args and args.path
    if args and args.list then
      local titles = {}
      for _, item in ipairs(project_items(session_by_label())) do titles[#titles + 1] = item.title end
      return { count = #titles, titles = titles }
    end
    if path == nil then
      local open_labels = session_by_label()
      local picked, why = rex.ui.pick{
        title = "プロジェクトを開く",
        placeholder = "フォルダ名で絞り込む",
        items = project_items(open_labels),
      }
      if picked == nil then return { cancelled = why } end
      path = picked
    end
    return open_project(path)
  end,
}
rex.bind("cmd+o", "open_project")
-- <<< open-project
```

:::

### 要点

- **一覧**: `projects list` の出力を 1 行ずつ `rex.ui.pick` の項目にします。`detail` にグループ（`Projects`・`Documents` など）を入れると、行の右端に出ます。絞り込みは Rex のコマンドパレットが行い、文字が飛び飛びでも当たります。
- **セッションの作成**: Lua の `rex.session` には、セッションを作る関数がありません（タブやペインを作る関数はあります）。そこで `rex.call` でサーバーの API `session.create` を直接呼び、`rex.layout` で組んだ左右分割を渡します。
- **切り替え**: 同じラベルのセッションがあれば作らず、`rex.client.queue("session.select", ...)` でそこへ表示を切り替えます。
- **claude の起動**: claude を直接起動せず、シェルに `initial_input = "claude\r"` で打ち込ませています。`.zshrc` の PATH がそのまま使え、claude を終了してもシェルが残るからです。Rex を再起動したときは、Session Restore が同じ会話に戻します（`rex skill setup` で入る hook が必要）。
- **キー**: `cmd+o` は Rex の既定キーと重ならないことを確かめて選びました。コマンドパレットの「プロジェクトを開く」からも実行できます。
- **引数 `path`・`list`**: CLI から動作を確かめるためのものです（「つまずいたところ」で説明します）。

### 確かめ方

```bash
rex config check                        # エラーが無いこと
rex config reload
rex keymap                              # cmd+o → open_project が出る
rex do open_project list=true --json    # 開かずに件数とラベルを返す
projects list | wc -l                   # 上の件数と一致する
```

最後にアプリで `cmd+o` を押し、一覧が出ること、選ぶとそのセッションへ表示が切り替わることを確かめます。

## エージェントにも名前で通じるようにする

一覧ができたところで、ふと気になりました。一覧に出るようになったプロジェクトは、エージェントとの会話でも「〇〇 プロジェクトの」で通じるのか。エージェントに聞いてみると、答えは「推測で探せば当たることが多いが、確実ではない」でした。

### 規律は 4 行

エージェントに渡す指示は短く、「名前で言われたら推測せず CLI で引く」だけです。正本は `~/.claude/PROJECTS.md` に置き、他のエージェントへは印の間を写します。

```markdown:~/.claude/PROJECTS.md（印の間）
<!-- projects-discipline:start（ここから終わりの印までを他のエージェントへ写す。変えたら写しも揃える） -->
## プロジェクト名で言われたとき

ユーザーがプロジェクトを名前で指したら（「〇〇 プロジェクトの」など）、推測で探さず `projects find <名前>` で場所を引く。

- 出力は `ラベル<TAB>パス<TAB>グループ`。1 件ならそれを使う。複数ならユーザーに選んでもらう。0 件（終了コード 1）なら `projects list` から近いものを示して聞く。
- 呼び名を足すときは `~/.config/projects/aliases.tsv`（`呼び名<TAB>ラベル`）に書く。
- 場所が分かっても、そのプロジェクトのコード・設定を変える作業は、そのプロジェクトで開いたセッションで行う。読むだけならこのセッションでよい。
<!-- projects-discipline:end -->
```

最後の行は私の運用ルールです。エージェントの設定（`CLAUDE.md` や hooks）は、そのプロジェクトのフォルダで起動したときにしか読まれません。別のプロジェクトを変える作業は、そのプロジェクトで開いたセッションに任せます。

### 6 エージェントへの配り方

`CLAUDE.md` に書けば Claude Code には届きますが、他のエージェントには届きません。私は Codex や OpenCode なども使っているので、同じ規律を 6 つに配りました。正本を直接読める 3 つは参照、取り込みの仕組みが無い 3 つは写しです。

| エージェント | 届け方 |
| --- | --- |
| Claude Code | `~/.claude/CLAUDE.md` に `@PROJECTS.md` の 1 行（取り込み） |
| OpenCode | `~/.config/opencode/opencode.jsonc` の `instructions` に `~/.claude/PROJECTS.md` |
| Grok | `~/.grok/rules/PROJECTS.md` を正本への symlink にする（`grok inspect` で読み込まれることを確認） |
| Codex | `~/.codex/AGENTS.md` の末尾に印つきの写し |
| Zcode | `~/.zcode/AGENTS.md` の末尾に印つきの写し |
| agy | `~/.gemini/config/rules/projects.md`（`trigger: always_on` の写し） |

参照の 3 つは、それぞれ次の形です。

```text
# ~/.claude/CLAUDE.md（任意の行）
@PROJECTS.md
```

```jsonc
// ~/.config/opencode/opencode.jsonc
{
  "instructions": [
    "~/.claude/PROJECTS.md"
  ]
}
```

```bash
ln -s ~/.claude/PROJECTS.md ~/.grok/rules/PROJECTS.md
```

写しの 3 つは、同期スクリプトで書き込みます。印の間を丸ごと置き換えるので、何度実行しても同じ結果になります。正本を直したら、これを実行し直すだけです。

:::details 同期スクリプトの全文（Python、約 30 行）

```python:scripts/sync-projects-discipline.py
"""PROJECTS.md の印の間を Codex・Zcode の AGENTS.md と agy の rules へ写す。何度実行しても同じ結果になる。"""
import re
from pathlib import Path

home = Path.home()
source = (home / ".claude/PROJECTS.md").read_text(encoding="utf-8")
match = re.search(r"<!-- projects-discipline:start.*?<!-- projects-discipline:end -->", source, re.S)
block = match.group(0)
header = ("<!-- 以下は写し。正本は ~/.claude/PROJECTS.md の同じ印の間。正本を変えたら印の間を丸ごと写し直す"
          "（確かめ方: ~/Projects/rex/docs/プロジェクト名の解決（projects CLI）.md） -->\n")
copy = header + block + "\n"
pattern = re.compile(r"<!-- 以下は写し。正本は ~/.claude/PROJECTS.md.*?<!-- projects-discipline:end -->\n?", re.S)

for target in (home / ".codex/AGENTS.md", home / ".zcode/AGENTS.md"):
    text = target.read_text(encoding="utf-8")
    if pattern.search(text):
        text = pattern.sub(lambda _: copy, text)
    else:
        text = text.rstrip("\n") + "\n\n" + copy
    target.write_text(text, encoding="utf-8")
    print("updated", target.name, target.parent.name)

agy = home / ".gemini/config/rules/projects.md"
agy.write_text(
    "---\ntrigger: always_on\n"
    'description: "プロジェクトを名前で指されたとき、projects CLI で場所を引く規律"\n---\n\n' + copy,
    encoding="utf-8",
)
print("written", agy)
```

:::

### 検証

一時フォルダから各エージェントを非対話で起動し、「algorithmic-art プロジェクトのフォルダの絶対パスと、調べたコマンド」を聞きました。Claude Code・Codex・OpenCode・Grok・agy の 5 つとも `projects find algorithmic-art` を実行し、正しいパスを答えました。

Zcode は、同梱の CLI が単体では動かせず、まだ確かめていません。

## 既存の手段との違い

### Rex の標準機能

Rex には、近いことをする既定のアクションが 2 つあります。

- **Change Session…（`cmd+k`）**: 開いているセッションの一覧から選んで切り替える。一覧に無い名前を打つと「New Session "名前"」が出て、その名前のセッションを作れる
- **Go to Directory…（`shift+cmd+g`）**: フォーカス中のペインのフォルダを起点に、中のフォルダを 1 階層ずつ辿って選ぶ。選ぶと、今のセッションにそのフォルダのタブが足される

公式ドキュメントには動作の説明が無いので、手元の Rex 1.0.1 で確かめました。

| 観点 | Change Session…（`cmd+k`） | Go to Directory…（`shift+cmd+g`） | この記事の `cmd+o` |
| --- | --- | --- | --- |
| 一覧に出るもの | 開いているセッション | 今いるフォルダの中のフォルダ | `~/Projects` と Vault の全プロジェクト |
| 探し方 | セッション名で絞り込む | パスを 1 階層ずつ辿る | 名前で絞り込む（入れ子も 1 回で出る） |
| 選んだ後 | そのセッションへ切り替える | 今のセッションにタブを足す | プロジェクトのセッションへ切り替えるか、作る |
| 新しく作るときの作業フォルダ | ホーム（`~`）。選べない | 選んだフォルダ | 選んだプロジェクトのフォルダ |
| 既に開いているものを選んだとき | 切り替える | 同じフォルダのタブがもう 1 つ増える | 切り替える（同じラベルのセッションを探す） |
| claude の起動 | しない | しない | 左に claude、右にシェル |

開いているセッションを行き来するだけなら `cmd+k` で足ります。今のセッションの中で別のフォルダのシェルを 1 つ開くだけなら、`shift+cmd+g` が手軽です。`cmd+o` が要るのは、まだ開いていないプロジェクトを名前で探して、そのプロジェクト専用のセッションを claude 付きで開くときです。

### sesh で足りる場合

一覧から選んでセッションを開く道具には、[sesh](https://github.com/joshmedeski/sesh) もあります。tmux 向けの定番のセッションマネージャーで、2026-12-02 の v2.35.0 で Rex に対応しました。一覧・接続・プレビュー・`sesh last`（直前のセッションへ戻る）が Rex でも動き、エージェント用のスキルも同梱しています。

sesh を Rex で使う場合と比べると、次のようになります（sesh は README とリリースノートで確認）。

| 観点                   | sesh（Rex で使う場合）                                      | この記事の仕組み                              |
| -------------------- | ---------------------------------------------------- | ------------------------------------- |
| 一覧に出るもの              | 動いているセッション、`sesh.toml` に書いたもの、zoxide の履歴（よく移動するフォルダ） | 目印で走査した全プロジェクト。まだ開いたことのないものや入れ子のものも出る |
| 開いたときの構成             | ペイン 1 つ。起動時のコマンドは 1 本（`[[window]]` の構成は tmux 専用）     | 左に claude、右にシェル                       |
| Rex の Remote Control | 必須（sesh が外から Rex のアプリに表示を頼むため）                       | CLI の `rex do` から表示を切り替えるときだけ必要       |
| 追加で入れるもの             | sesh と zoxide                                        | なし（Python 3 の標準ライブラリだけ）               |
| エージェント               | 同梱のスキルで、sesh を使ってセッションを始める手順を教える                     | 4 行の規律で、名前から場所を引く手順を 6 つに配る           |
| 別のマシン                | `rex hosts` のマシンのセッションも出せる（既定は無効。各マシンに sesh の設定が要る） | この Mac のフォルダとセッションだけ |
| その他                  | プレビュー、`sesh last`、tmux でも同じ操作            | なし                                    |

使い分けの目安です。

- 開いたことのあるプロジェクトを行き来するだけなら、sesh で足ります。tmux と Rex を併用している人にも向いています。
- 別のマシンのセッションも同じ一覧から開きたいなら、sesh を選んでください。この記事の仕組みは手元の Mac だけが対象です。
- まだ開いていないプロジェクトも出したい、入れ子を自動で見分けたい、claude を横に置いて開きたい、エージェントと同じ判定で名前を引きたい。このどれかなら、この記事の仕組みが向いています。

併用するときは、キーがぶつかります。sesh の README にある Rex 用の設定例は、`cmd+o` を `sesh_url`（ペインの URL を開く）に割り当てているので、どちらかを別のキーに変えてください。

## Rex を使わない場合

CLI と規律だけでも成り立ちます。

1. `projects` を PATH の通った場所に置く。`PROJECTS_DIR`・`VAULT_ROOTS` は自分の環境に合わせる
2. 「規律は 4 行」の印の間を、使っているエージェントに届ける（「6 エージェントへの配り方」の表）
3. フォルダ名と違う呼び名があれば `aliases.tsv` に書く

tmux なら、一覧から開く部分は sesh に任せ、名前から場所を引く部分だけをこの CLI にする分け方もできます。シェルからも使えます。たとえば次の関数で、名前を指定してそのフォルダへ移動できます。

```zsh
# 名前で探して、1 件目のフォルダへ移動する
pcd() { local dir; dir=$(projects find "$1" | head -n 1 | cut -f2) && [ -n "$dir" ] && cd "$dir"; }
```

## つまずいたところ

### `rex do` からは一覧を試せない

アクションを CLI の `rex do open_project` で試すと、`rex.ui.pick` は `unsupported` を返しました。一覧を出せるのは、アプリのキーやコマンドパレットから実行したときだけです。

そこで、確認用の引数を 2 つ足しました。

- `list=true`: 開かずに、一覧の件数とラベルを返す
- `path=<フォルダの絶対パス>`: 一覧を出さずに、そのフォルダを開く

### CLI から表示を切り替えるには Remote Control が要る

公式ドキュメントによると、Rex のアプリが CLI からの操作を受け付けるのは、設定で Remote Control を有効にしているときだけです。そのため `rex do` から実行すると、表示の切り替え（`rex.client.queue`）が失敗することがあります。セッションの作成まで失敗扱いにならないよう、切り替えは `pcall` で包んでいます。キーやコマンドパレットから実行するぶんには、この設定は要らないはずです（有無で比べてはいません）。

### 濁点を含む名前が見つからない（NFD と NFC）

呼び名を登録していたら、濁点を含む日本語のフォルダ名が `projects find` で見つかりませんでした。macOS ではファイル名が NFD（「ド」を「ト」と濁点に分けた形）で返ってくることがあり、打ち込んだ NFC の文字列と一致しないためです。

ラベルと比較の両方を NFC にそろえて直しました（`nfc()`）。出力するパスは、ファイルシステムが返したままです。

### 限界

- セッションはラベルで照合します。Rex でセッションを改名すると、別物として新しく作ります
- まとめ用フォルダの中に目印の無いプロジェクトしか無いときは、まとめ用フォルダ自体が 1 件のプロジェクトとして出ます
- 対象は手元の Mac だけです。`rex hosts` で別のマシンにつないでいても、そのマシンのプロジェクトやセッションは出ません（扱うなら sesh が向いています）

## 使ってみて

`cmd+o` を押して名前を数文字打てば、そのプロジェクトのセッションが開き、Claude Code が起動しています。`cd` して `claude` と打つ手間が消え、どのプロジェクトでもすぐに作業を始められるようになりました。

エージェントとの会話でも、フルパスを書かなくなりました。たとえば「右ペインでショップのプロジェクトのセッションを開いて」と頼むと、エージェントが `projects find ショップ` で場所を引き、Rex の右ペインで claude を起動してくれます。呼びやすい名前でプロジェクトを指せるのが、思っていた以上に便利です。

## まとめ

- 名前からフォルダを導き出す処理は CLI 1 本（`projects`）にまとめ、Rex とエージェントの両方から使います
- 入れ子のプロジェクトは、目印（`.git`・`AGENTS.md`・`CLAUDE.md`）で見分けます
- Rex では `cmd+o` のアクションで 1 プロジェクト = 1 セッションを開きます。セッションの作成は `rex.call("session.create", ...)` です
- エージェントには「名前で言われたら `projects find` で引く」の 4 行を、参照か写しで配ります
- 開いているセッションの切り替えだけなら Rex 標準の `cmd+k`、別のマシンも扱うなら sesh が向いています

`cd` して、`claude` と打ち、フルパスを書き写す。その繰り返しが、`cmd+o` と呼び名ひとつになりました。
