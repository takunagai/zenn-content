---
title: AI エージェントへの返事を「選んで貼るだけ」にする ─ Rex 用 rex-annotate の導入と日本語化
emoji: 🐸
type: tech
topics:
  - rex
  - claudecode
  - lua
  - terminal
  - ai
published: true
---

![rex-annotate のデモ。エージェントの返答の一部を選ぶと選択肢が出て、選んだ注釈を最後にまとめて入力欄へ貼る](/images/rex-annotate-japanese-setup/rex-annotate-demo.gif)
*操作の流れを再現したアニメーション（実機の録画ではありません）*

Claude Code などのエージェントは、1 回の返答で変更点の報告と質問をまとめて返してきます。返事をするときは、気になる行をコピーして入力欄に貼り、「はい」「承認した」「後で決める」など書き添える。これを 1 日に何十回も繰り返していました。

rex-annotate の README にある紹介動画を見て、「これ、毎日何十回もやってるコピペを減らせるやつだ」と飛びつきました。この記事では、rex-annotate の導入と、日本語環境で使いやすくするためのカスタマイズを紹介します。

- 返答の気になる箇所をマウスで選ぶと、注釈の入力欄に選択肢が出る
- 選択肢から選ぶか、自由に書いて注釈を溜めていく
- 溜めた注釈は、引用付きのテキストとしてまとめて入力欄に貼れる（送信はしない）

:::message
記事の内容は Rex 1.0.1、rex-annotate のコミット `cc81ffb`（2026-12-04 UTC）で確かめたものです。
:::

## rex-annotate とは

[Rex](https://www.superlogical.com/rex) は、ネイティブのターミナルアプリとマルチプレクサーを組み合わせたターミナルです。セッションは Rex サーバー上で動くので、接続を切っても動き続けます。設定は Lua で書き、キー割り当てやコマンドパレットの項目を自分で足せます。

[rex-annotate](https://github.com/alecharmon/rex-annotate) は、この Lua 設定から読み込むモジュール 1 本（`annotate.lua`、MIT ライセンス）です。README の説明は "Annotate terminal output in Rex, then hand all your notes to a coding agent at once."。インストーラーや常駐サービスは要らず、外部サービスへの通信もしません（リモートの Rex サーバーを使っているときは、そのサーバーには接続します）。注釈モードの間だけ、Rex 自身の `rex do` が監視プロセスとして動きます。

使い方は 2 通りあります。

- **注釈モード**（`shift+cmd+m`）: 右に表示用のペインが開き、どのペインでも文字列を選ぶたびに注釈の入力欄が出ます
- **モードなし**: 文字列をコピーしてから `shift+cmd+a` で、クリップボードの内容に注釈を付けます

:::message alert
私の環境では、モードなし（`shift+cmd+a`）で注釈を付けると、コピーした日本語が文字化けしました。私は当面注釈モードでのみ使うこととします。
:::

貼り付けのキーを押すと、溜めた注釈が次の形でフォーカス中のペインに入ります。
貼るだけで Enter は送らないので、続けて指示を書き足してから送ることもできます。

```text
Annotations on the output above:

1. > パスワードの最小文字数を 8 から 12 に変更
   なぜそうしたの？

2. > 次はテストを追加しますか？
   はい。境界値のケースも入れて
```

## 導入

README の手順は、`main` の `annotate.lua` を `~/.config/rex/` に取ってきて、`init.lua` に 1 行足すだけです。

```bash
curl -o ~/.config/rex/annotate.lua https://raw.githubusercontent.com/alecharmon/rex-annotate/main/annotate.lua
echo 'require("annotate").setup()' >> ~/.config/rex/init.lua
rex config reload
```

私は取得するコミットを固定し、symlink 構成に合わせて置き場所も変えています。気になる方は、記事末尾の「補足」を読んでください。

読み込めたかは `rex config check` で確かめます。エラーがなく、bindings と actions の数が増えていれば読めています。

## キーの付け替え

既定のキーは 5 つです。

| 操作 | 既定のキー |
| --- | --- |
| 注釈モードの切り替え | `cmd+shift+m` |
| コピー済みの文字列に注釈 | `cmd+shift+a` |
| 注釈をまとめて貼る | `cmd+shift+enter` |
| 注釈をクリップボードへコピー | `cmd+shift+c` |
| 注釈の確認・削除 | `cmd+shift+r` |

このうち 2 つが、Rex の既定のキーと重なります。

- `shift+cmd+enter` ─ ペインのズーム（Zoom Pane）
- `shift+cmd+c` ─ コピーモードに入る（Enter Copy Mode）

Rex のキー割り当ては、アプリに同梱の既定 → 設定ファイル → アプリ内で設定したショートカット、の順に上書きされます。設定ファイルから `rex.bind` する rex-annotate のキーが既定に勝つので、そのままだとズームとコピーモードがキーから使えなくなります。

そこで、貼り付けは Rex の既定に無い `ctrl+shift+cmd+enter` に移し、コピーはキーを外しました。`false` を渡すとキーを割り当てません。

```lua
require("annotate").setup{
  keys = { paste = "ctrl+shift+cmd+enter", copy = false },
}
```

キーを外した操作も、コマンドパレットの「Annotate」から使えます。付け替えた結果は `rex keymap` で確かめられます。`ctrl+shift+cmd+enter` は、私の環境では macOS や他のアプリのショートカットと重なりませんでした。

## 選択肢の日本語化とグループ名

入力欄の選択肢は、既定では "yes / no / explain this to me / not sure" の 4 つです。`setup` の `verdicts` に配列を渡すと丸ごと置き換えられます。

エージェントへの返事でよく使う言い回しを 13 項目にし、性質ごとに並べました。最終的な追記の全文がこちらです（`init.lua` の末尾）。

```lua
-- >>> rex-annotate（2026-12-06 導入。外すときは scripts/uninstall-rex-annotate.sh）
-- 本体は config/annotate.lua（alecharmon/rex-annotate cc81ffb の写し）。
-- require は ~/.config/rex/ を探すため、そこに config/annotate.lua への symlink を置いている。
-- 既定の paste（shift+cmd+enter = ペインのズーム）と copy（shift+cmd+c = コピーモード）は
-- Rex の既定キーを上書きするので付け替える。copy はコマンドパレットから使える。
-- 選択肢をグループ名つきの項目にする。グループ名は入力欄で行の右端（detail）に出る。
-- subtitle だと 2 行目に出て縦幅が増えるため detail にした（2026-12-07 実機で確認）。
-- 選ばれたときに返るのは id（選択肢の文字列）だけなので、貼られる注釈は変わらない。
-- グループ名なしの並びに戻すときは docs/Rex設定の現状.md の「選択肢のグループ名をやめるとき」。
local function annotate_verdicts(groups)
  local items = {}
  for _, group in ipairs(groups) do
    for _, text in ipairs(group[2]) do
      items[#items + 1] = { id = text, detail = group[1] }
    end
  end
  return items
end

require("annotate").setup{
  keys = { paste = "ctrl+shift+cmd+enter", copy = false },
  -- 入力欄の選択肢（既定の英語 4 項目を置き換える。2026-12-07 ユーザー指定）
  -- 性質ごとにまとめ、よく使うものを前に置く
  verdicts = annotate_verdicts{
    { "返事", { "OK", "はい", "いいえ" } },
    { "説明を求める", { "説明して" } },
    { "根拠・影響を確かめる", { "なぜそうしたの？", "影響範囲を教えて", "差分を見せて", "本当に必要？",
      "根拠・出典を見せて", "最新の公式ドキュメントで裏を取って" } },
    { "判断・対応の扱い", { "判断を任せる", "後で決める", "手動で直した" } },
  },
}
-- <<< rex-annotate
```

コメントに出てくる `scripts/` と `docs/` のファイルは、私の設定リポジトリにある外す手順と設定メモです。外す手順は後の節で説明します。

### グループ名は detail に入れる

グループ名なしなら、文字列の配列を渡すだけで足ります。

```lua
verdicts = { "OK", "はい", "いいえ", "説明して", "なぜそうしたの？" },
```

13 項目になると、どれが何の返事か一覧で見分けにくくなります。そこで各項目にグループ名を添えました。rex-annotate は `verdicts` を、そのまま Rex の `rex.ui.pick` の `items` に渡します。`items` の要素は文字列だけでなく、`id`・`title`・`subtitle`・`detail` を持つテーブルでも構いません。上の `annotate_verdicts` は、グループごとに書いた配列を `{ id = "OK", detail = "返事" }` の形に組み立て直す関数です。

最初は `subtitle` にグループ名を入れました。公式ドキュメントの説明は "A second, quieter line." で、そのとおり項目ごとに 2 行目に出ました。項目ごとに 1 行増えるので一覧の縦幅が大きくなり、入力欄が見づらくなります。

`detail` に変えると、行の右端に 1 行で収まりました（公式ドキュメント: "Short text at the far end of the row."）。冒頭のアニメーションで、右側に薄く出ているのがグループ名です。

`rex.ui.pick` が返すのは、選ばれた項目の `id` です。`id` に選択肢の文字列そのものを入れておけば、貼られる注釈はグループ名を付ける前と変わりません。

## 平文で残る警告と説明の日本語化

ここまでは設定ファイルだけで済みました。残る 2 点は、設定では変えられないので、本体の `annotate.lua` に patch を当てています。

### 注釈は平文のファイルに残る

溜めた注釈は、`rex config reload` をまたいで残るように `~/.local/state/rex-annotate.json` に保存されます（`$XDG_STATE_HOME` があればその下）。選んだ引用がそのまま平文で入ります。手元で権限を確かめると 600 でした。貼るかクリップボードへコピーすると空になります。

注釈モードの間は、表示用ペイン以外でコピーした文字列すべてに入力欄が出ます。入力欄を閉じれば保存されませんが、うっかり秘密を含む行に注釈を付けると、それがファイルに残ります。このことを忘れないように、注釈モードのペインの上部に赤字で警告を出すことにしました。表示する文を足す設定は rex-annotate に無いため、本体に手を入れています。

あわせて、ペインの説明とキーの一覧を、1 項目 1 行の日本語にしました。上流のままだと、キーの一覧が `·` 区切りの 1 行に詰まって出ます。

patch の全文です。

```diff
diff --git a/config/annotate.lua b/config/annotate.lua
index 8263f5d..f8aaf40 100644
--- a/config/annotate.lua
+++ b/config/annotate.lua
@@ -28,6 +28,11 @@ M.defaults = {
 local DIR = os.getenv("XDG_STATE_HOME") or (os.getenv("HOME") .. "/.local/state")
 local STATE = DIR .. "/rex-annotate.json"
 
+-- [local patch] 注釈が平文で残ることを入力のたびに知らせる（patches/rex-annotate-plaintext-warning.patch）
+local HOME = os.getenv("HOME") or ""
+local STATE_SHOWN = (HOME ~= "" and STATE:sub(1, #HOME) == HOME) and ("~" .. STATE:sub(#HOME + 1)) or STATE
+local WARNING = "⚠ 注釈は " .. STATE_SHOWN .. " に平文で残る"
+
 local function load()
   local f = io.open(STATE)
   if not f then return {} end
@@ -69,7 +74,7 @@ local LABEL = "annotate"
 local DISPLAY = { "/bin/sh", "-c", "stty raw -echo isig opost onlcr intr '^M' quit '^C'; exec cat" }
 local WATCHER = [==[
 -- started by the server there's no REX_BLOCK, so block calls name the session
-local STATE, HINT, PANEL, SESSION, REX = %q, %q, %q, %q, %q
+local STATE, HINT, PANEL, SESSION, REX, WARNING = %q, %q, %q, %q, %q, %q
 local T = "com.superlogical.terminal"
 local last, current, shown
 local function show(s)
@@ -88,7 +93,8 @@ local function render(force)
   last = raw
   local items = rex.json.decode(raw) or {}
   local out = { "\27[2J\27[H\27[1;30;43m ● ANNOTATE MODE \27[0m\n",
-    "\27[2mselect text anywhere to annotate\n" .. HINT .. "\27[0m\n\n",
+    "\27[2mどのペインでも文字列を選ぶと注釈を付けられる\n" .. HINT .. "\27[0m\n",
+    "\27[1;31m" .. WARNING .. "\27[0m\n\n",
     #items .. " pending\n\n" }
   if current then -- the selection the prompt is asking about, in full
     out[#out + 1] = "\27[1;33mnow annotating:\27[0m\n> " .. current:gsub("\n", "\n> ") .. "\n\n"
@@ -285,11 +291,12 @@ function M.setup(opts)
         return { mode = "off" }
       end
       local hint = {}
-      for _, k in ipairs({ { "paste", "paste" }, { "review", "review" }, { "mode", "stop" } }) do
-        if keys[k[1]] then hint[#hint + 1] = keys[k[1]] .. " " .. k[2] end
+      -- [local patch] 1 項目 1 行、説明を日本語に
+      for _, k in ipairs({ { "paste", "注釈をまとめて貼る" }, { "review", "注釈の確認・削除" }, { "mode", "終了" } }) do
+        if keys[k[1]] then hint[#hint + 1] = "- " .. keys[k[1]] .. ": " .. k[2] end
       end
-      hint[#hint + 1] = "enter copy & stop"
-      hint = table.concat(hint, " · ")
+      hint[#hint + 1] = "- enter: 注釈をコピーして終了"
+      hint = table.concat(hint, "\n")
       local split, err = rex.session.new_split{
         anchor_id = ctx.block_id,
         direction = "horizontal",
@@ -305,7 +312,7 @@ function M.setup(opts)
       local bin = rex_bin(opts.rex)
       local argv = { bin }
       if ctx.server then argv[#argv + 1] = "-S"; argv[#argv + 1] = ctx.server end
-      for _, a in ipairs({ "do", "--all", "-e", WATCHER:format(STATE, hint, split.block_ids[1], ctx.session_id, bin) }) do
+      for _, a in ipairs({ "do", "--all", "-e", WATCHER:format(STATE, hint, split.block_ids[1], ctx.session_id, bin, WARNING) }) do
         argv[#argv + 1] = a
       end
       assert(rex.exec.start(argv, { detach = true }))
```

注釈モードのペインは、`rex do -e` で別に起動する監視スクリプトが描いています。そのため警告の文字列は、監視スクリプトのテンプレート（`WATCHER`）に引数として渡しています。パスは `HOME` を `~` に縮めて表示します。

当て方は、`annotate.lua` を指定して `patch` を当てるだけです。symlink 構成なら、symlink ではなく実体（リポジトリ側）のファイルを指定します。

```bash
# init.lua が普通のファイルの構成。symlink 構成なら <リポジトリ>/config/annotate.lua を指定する
patch ~/.config/rex/annotate.lua rex-annotate-plaintext-warning.patch
rex config check && rex config reload
```

上流を更新するときは、新しい `annotate.lua` を取得してから同じ patch を当て直します。当たらなければ手で直し、差分を取り直します。本体に手を入れた箇所には `[local patch]` のコメントを付けておくと、当て直すときに探しやすくなります。

:::message
入力欄（コマンドパレット）の案内文にも同じ警告を出してみましたが、途中で切れて読めず、ペインの警告と重複するのでやめました。注釈モードを使わずに `shift+cmd+a` で注釈するときは、警告はどこにも出ません。
:::

## 外せるようにしておく

試しに入れたものは、後で外せるようにしておくと気が楽です。`init.lua` への追記は、`-- >>> rex-annotate` と `-- <<< rex-annotate` の目印の行で囲みました。外すときは目印の間を消せば、導入前の `init.lua` に戻ります。

私は次の手順をシェルスクリプトにまとめています。

1. 注釈モードのペイン（ラベルが `annotate` のペイン）が開いていれば閉じる。ソース上は、閉じると監視スクリプトも終わる
2. `init.lua` から目印の間の行を消す
3. `rex config check` でエラーがないことを確かめてから `rex config reload`。キーとアクションが消え、ズームとコピーモードのキーが戻る
4. `~/.config/rex/annotate.lua`（symlink）とリポジトリ側の `annotate.lua`・patch をゴミ箱へ移す
5. 注釈の保存ファイル `~/.local/state/rex-annotate.json` をゴミ箱へ移す（引用が平文で残っているため）

目印の間を消した `init.lua` が導入前とバイト単位で一致することは、導入前のコミットの写しと `cmp` で比べて確かめました。

## 使ってみて

設定を変えたのは、キー 2 つと選択肢の一覧だけです。それだけで、日本語環境でもとても見やすい状態にできました。本体に手を入れたのは、警告の表示と注釈モードの説明の日本語化だけです。

使っていて気をつけているのは、**注釈モード中は、コピーした文字列をすべて拾う**ことです。Rex での選択に加え、Claude Code などのアプリがクリップボードへ書き込んだ分も入力欄が出ます。秘密を含む画面でコピーするときは、モードを切っておきます。

## まとめ

- rex-annotate は、エージェントの返答に「選んで」注釈を付け、引用付きでまとめて貼る Rex のモジュールです
- 既定のキーのうち 2 つは Rex のズームとコピーモードと重なるので、設定ファイルで付け替えます
- 選択肢は `verdicts` で丸ごと日本語にでき、グループ名は `detail` に入れると 1 行に収まります
- 注釈は平文のファイルに残ります。警告を出したいなら、本体に小さな patch を当てます

コピーして、貼って、「なぜ？」と打つ。その往復が、選んでキーを 1 つ押すだけになりました。

---
## 補足: 私の導入方法

README の手順から変えた 2 点です。興味のある方だけどうぞ。

### コミットを固定して取得する

rex-annotate は 2026-12-04（UTC）に作られたばかりのリポジトリで、更新が続いています。`main` を取ると、取り直すたびに挙動が変わりえます。中身を読んだコミットを固定して取得しました。

```bash
curl -o ~/.config/rex/annotate.lua https://raw.githubusercontent.com/alecharmon/rex-annotate/cc81ffb849f883ec32f490f46ea546fb8891635c/annotate.lua
```

更新するときは、上流の差分を読んでから URL のコミットを差し替えます。

### init.lua を symlink にしているときは置き場所に注意

私は設定を git で管理するために、`~/.config/rex/init.lua` をリポジトリ内のファイルへの symlink にしているので、その場合の話です。`init.lua` が普通のファイルなら読み飛ばしてかまいません。

公式ドキュメントでは、`require` は `init.lua` の隣（"stored beside it"）にある Lua ファイルを読みます。実測すると、この「隣」は symlink の置き場所（`~/.config/rex/`）でした。実体のあるリポジトリ側の `config/` だけに `annotate.lua` を置くと、`module annotate not found` で読めません。

私は `annotate.lua` もリポジトリに置いて git で管理し、`~/.config/rex/` からは symlink を張りました。

```bash
# <リポジトリ> は設定を置いているリポジトリのパス
ln -s <リポジトリ>/config/annotate.lua ~/.config/rex/annotate.lua
```
