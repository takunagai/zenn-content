---
title: Claude Code のステータスラインは左端の4つの数字で決まる ─ コンテキスト・経過時間・5時間枠・7日枠
emoji: 🐸
type: tech
topics:
  - claudecode
  - ai
  - bash
  - cli
  - jq
published: true
---

![入力欄の下に「18% 8m 17%/35% | Opus 5.5 medium | main ~/.claude | statusline の改善 | $3.98 in:177.9k/out:200」と表示された Claude Code の画面。左端の 4 つの数字に、コンテキスト量、最後の会話からの経過時間、5時間制限、週制限の引き出し線が付いている](/images/claude-code-statusline-design/03.png)

Claude Code を使っていて、こんなことが気になって手が止まりませんか。

- コンテキストは、あとどれくらい残っているのか
- このセッションは、どれくらい放置していたのか
- 5 時間枠と 7 日枠は、どこまで使ったのか

私は今、この 3 つを入力欄のすぐ下で見ています。上の画像の、左端の 4 つの数字です。

```
18% 8m 17%/35%
```

| 数字 | 意味 | 見て決めること |
| --- | --- | --- |
| `18%` | コンテキスト使用率 | このまま続けるか、`/compact` や `/clear` で区切るか |
| `8m` | 最後の応答が終わってからの経過時間 | 放置していたセッションかどうか |
| `17%` | 5 時間枠の使用率 | 重い作業を今始めるか、リセットを待つか |
| `35%` | 7 日枠の使用率 | 今週のペースを落とすか |

コンテキストは `/context`、利用枠は `/usage` でも確認できます。ただ、そのたびに手を止めて開くことになります。4 つの数字が常に左端にあると、ほかを見に行かなくて済みます。ステータスラインをいろいろ触ってきましたが、これが一番便利でした。

もう 1 つ効いているのが、真ん中のセッション名（`statusline の改善`）です。複数のセッションを並べていても、どれが何の作業かを名前で見分けられます。

この記事では、同じ表示を再現する手順を先に載せ、そのあとで仕組みと、この形にした理由を説明します。

:::message
2026-12-19 に全面的に書き直しました。書き直す前に紹介していた設定は、末尾の「以前の設定」に残しています。
動作は macOS、Claude Code 2.1.353、jq 1.8.2 で確かめました。Linux では確かめていません。
:::

## 同じ表示を作る

必要なのは、スクリプト 1 本と設定 1 か所です。

### 1. jq を入れる

JSON から値を取り出すために `jq` を使います。入っていなければ入れます。

```bash
brew install jq
```

### 2. スクリプトを保存する

次の内容を `~/.claude/statusline-command.sh` に保存します。

:::details スクリプト全文（クリックで開閉）

```bash
#!/bin/bash
# Claude Code ステータスライン
# コンテキスト 経過時間 5時間枠/7日枠 | モデル effort | ブランチ ディレクトリ | セッション名 | 料金 トークン

input=$(cat)
field() { jq -r "$1" <<<"$input"; }

# --- 1. コンテキスト使用率 ---
context=$(field '.context_window.used_percentage | if . == null then empty else "\(round)%" end')

# --- 2. 最後の応答が終わってからの経過時間 ---
# 会話ログは 100MB を超えることもあるので、末尾の 2MB だけを読む
elapsed=""
transcript=$(field '.transcript_path // empty')
if [ -f "$transcript" ]; then
  minutes=$(tail -c 2000000 "$transcript" \
    | LC_ALL=C grep -E '"subtype":"turn_duration"|"stop_reason":"end_turn"' \
    | tail -n 1 \
    | jq -r '(now - (.timestamp | sub("\\.[0-9]+Z$"; "Z") | fromdateiso8601)) / 60 | floor' 2>/dev/null)
  if [ -n "$minutes" ]; then
    if [ "$minutes" -lt 1 ]; then elapsed="<1m"
    elif [ "$minutes" -lt 60 ]; then elapsed="${minutes}m"
    else elapsed=$(printf '%dh%02dm' $((minutes / 60)) $((minutes % 60))); fi
  fi
fi

# --- 3・4. 5時間枠/7日枠の使用率（片方だけ無いときは "-"、両方無ければ出さない）---
limits=$(field '
  def percent: if . == null then "-" else "\(round)%" end;
  .rate_limits
  | select(.five_hour.used_percentage != null or .seven_day.used_percentage != null)
  | "\(.five_hour.used_percentage | percent)/\(.seven_day.used_percentage | percent)"')

# --- モデル / effort / fast mode（オンのときだけ）---
model=$(field '.model.display_name // "Claude"')
model="${model/ context)/)}"   # "(1M context)" を "(1M)" に縮める
effort=$(field '.effort.level // empty')
fast=$(field 'if .fast_mode then "fast" else empty end')

# --- ブランチ / ディレクトリ ---
directory=$(field '.workspace.current_dir // .cwd // empty')
branch=$(git -C "${directory:-.}" --no-optional-locks symbolic-ref --short HEAD 2>/dev/null)
tilde='~'
directory="${directory/#$HOME/$tilde}"

# --- セッション名 ---
session=$(field '.session_name // empty')

# --- 料金 / トークン ---
cost=$(field '.cost.total_cost_usd // 0' | awk '{
  if ($1 > 0 && $1 < 0.01) printf "<$0.01"; else printf "$%.2f", $1
}')
short_number() { awk '{ if ($1 >= 1000) printf "%.1fk", $1 / 1000; else printf "%d", $1 }'; }
tokens_in=$(field '.context_window.total_input_tokens // 0' | short_number)
tokens_out=$(field '.context_window.total_output_tokens // 0' | short_number)

# --- 組み立て（空の項目は飛ばす）---
join_by() {   # join_by 区切り文字 要素...
  local separator="$1" joined="" item
  shift
  for item in "$@"; do
    [ -n "$item" ] && joined="${joined:+$joined$separator}$item"
  done
  printf '%s' "$joined"
}

join_by " | " \
  "$(join_by " " "$context" "$elapsed" "$limits")" \
  "$(join_by " " "$model" "$effort" "$fast")" \
  "$(join_by " " "$branch" "$directory")" \
  "$session" \
  "$cost in:$tokens_in/out:$tokens_out"
echo
```

:::

### 3. 単体で動かしてみる

設定に登録する前に、サンプルの JSON を流して確かめます。

```bash
echo '{"model":{"display_name":"Opus 5.5"},"effort":{"level":"medium"},"workspace":{"current_dir":"/tmp"},"session_name":"テスト","context_window":{"used_percentage":18,"total_input_tokens":177900,"total_output_tokens":200},"rate_limits":{"five_hour":{"used_percentage":17},"seven_day":{"used_percentage":35}},"cost":{"total_cost_usd":3.98}}' | bash ~/.claude/statusline-command.sh
```

次の 1 行が出れば動いています。サンプルには会話ログが無いので、経過時間は出ません。

```
18% 17%/35% | Opus 5.5 medium | /tmp | テスト | $3.98 in:177.9k/out:200
```

### 4. settings.json に登録する

`~/.claude/settings.json` に `statusLine` を足します。すでにほかの設定があるときは、`statusLine` の部分だけを追加してください。

```json
{
  "statusLine": {
    "type": "command",
    "command": "bash ~/.claude/statusline-command.sh",
    "refreshInterval": 30
  }
}
```

`refreshInterval` は、指定した秒数ごとにスクリプトを実行し直す設定です。ステータスラインは、応答が届いたときなどに更新されます。放置している間は更新のきっかけがほとんど無く、経過時間が止まって見えます。30 秒ごとに動かしておくと、放置中も時間が進みます。

保存すると、Claude Code が設定を読み直して表示を始めます。

### 5. セッションに名前を付ける

```
/rename statusline の改善
```

名前を付けなくても、Claude Code が自動で付けたタイトルがあれば、それが表示されます。自分で付けた名前があるときは、そちらが優先されます。

### Claude Code に作ってもらう場合

スクリプトを貼らずに、Claude Code に頼んで作ることもできます。次のプロンプトを貼ります。細部は変わるかもしれませんが、並びと項目は同じになります。

```text
Claude Code のステータスラインを作ってください。
~/.claude/statusline-command.sh に bash と jq で書き、~/.claude/settings.json の statusLine に登録します。

表示は次の 1 行です。
18% 8m 17%/35% | Opus 5.5 medium | main ~/.claude | セッション名 | $3.98 in:177.9k/out:200

左から順に:
1. コンテキスト使用率（context_window.used_percentage）
2. 最後の応答が終わってからの経過時間。transcript_path のファイルの末尾 2MB だけを読み、
   最後の "subtype":"turn_duration" か "stop_reason":"end_turn" の行の timestamp（UTC）から計算する。
   <1m / 8m / 1h05m の形で出す
3. 5 時間枠/7 日枠の使用率（rate_limits.five_hour と seven_day の used_percentage）。
   片方だけ無ければ "-"、両方無ければ表示しない
4. モデル名、effort.level、fast_mode が true のときだけ fast
5. git ブランチ、ディレクトリ（ホームは ~ に短縮）
6. session_name
7. cost.total_cost_usd（0.01 ドル未満は <$0.01）、入力と出力のトークン数（1000 以上は k 表記）

グループの間は " | "、グループの中は空白で区切り、値が無い項目は詰めてください。
statusLine の refreshInterval は 30 にしてください。
書き終えたら、値が欠けた JSON も含めてテスト入力を流し、表示が崩れないことを確かめてください。
```

## 4 つの数字の読み方

### コンテキスト使用率

自動圧縮（auto-compact）が有効なら、自動圧縮の基準になるサイズに対する割合です。モデルの最大サイズに対する割合ではありません。この数え方は v2.1.336 からで、それより前は最大サイズに対する割合でした。

### 経過時間

「セッションを始めてから」ではなく、「最後の応答が終わってから」の時間です。応答の生成中は、ひとつ前の応答が終わってからの時間になります。最初の応答が終わるまでは表示されません。

この値はステータスラインに直接は渡されないので、会話ログ（`transcript_path` のファイル）から計算しています。ログの形式は公開された仕様ではなく、将来の更新で変わる可能性があります。経過時間だけが出なくなったら、ここを疑ってください。

会話ログは長く使うと大きくなります。手元で最大のものは約 142MB でした。全体を読むと更新のたびに待たされるので、末尾の 2MB だけを読んでいます。この 142MB のログでも、実行時間は約 0.2 秒でした。

### 5 時間枠と 7 日枠

どちらも「使った割合」です。残りではありません。

公式ドキュメントによると、この値が渡されるのは claude.ai の Pro・Max・Ultra プランで、セッションの最初の応答が返ってからです。API キーで使っている場合は表示されません。片方の枠だけ値が無いときは、`-/35%` のように出します。

## 残りの項目

| 表示 | 意味 |
| --- | --- |
| `Opus 5.5 medium` | モデル名と effort。fast mode がオンのときだけ、後ろに `fast` が付く |
| `main ~/.claude` | git ブランチとディレクトリ |
| `statusline の改善` | セッション名 |
| `$3.98` | セッションの料金の概算 |
| `in:177.9k/out:200` | 直近の応答時点での、入力と出力のトークン数 |

料金は、Claude Code が定価をもとに計算した値です。実際の請求額とは異なることがあり、`/clear` で新しいセッションを始めると 0 に戻ります。

トークン数はセッションの累計ではありません。入力側にはキャッシュの読み書きも含まれます。

## この形にした理由

![2 体のキャラクターがステータスラインの帯を組み立てているイラスト](/images/claude-code-statusline-design/01.png)

### よく見るものを左端に固める

以前は、料金とトークン数を左端に置いていました。ところが、次の行動が変わるのはコンテキストと利用枠のほうです。そこで左端を 4 つの数字に譲り、料金とトークン数は右端に移しました。

### ラベルを外す

最初は `ctx:14%` と書いていましたが、左端と決めてしまえば、位置だけで意味が分かります。`ctx:` を外すと、4 つの数字がひと続きで目に入ります。

### 区切りは結局 `|` に戻した

`·`、`╎`、`│` と順に試し、最後は最初の `|` に戻しました。グループの間だけを `|` で区切り、グループの中は空白にしています。

### 使わないものは消す

`think`（拡張思考のオン・オフ）とセッション ID は外しました。セッションを見分ける役目は、36 文字の ID より、自分で付けた名前のほうが向いています。

## 自分用に変える

ステータスラインの仕組みは、「JSON を標準入力で受け取り、1 行を出力する」だけです。渡ってくる項目は[公式ドキュメント](https://code.claude.com/docs/en/statusline)に一覧があります。

手元の実際の値を見たいときは、スクリプトの `input=$(cat)` の次に 1 行足します。

```bash
echo "$input" > ~/.claude/statusline-input.json   # 確認が終わったら、この行とファイルを消す
```

```bash
jq . ~/.claude/statusline-input.json
```

項目名を間違えても、`jq` はエラーを出さず、その項目が表示されないだけです。新しい項目を足すときは、先に実物を見ておくと早く済みます。

たとえば、次のような項目も使えます。

- `rate_limits.five_hour.resets_at`: 5 時間枠がリセットされる時刻
- `prompt_cache`: プロンプトキャッシュの状態
- `pr.number`、`pr.review_state`: 現在のブランチの PR 番号とレビュー状態

## 以前の設定

2026-06 にこの記事で紹介していた設定です。考え方は「情報を多く載せ、区切り方で見やすくする」でした。

![以前のステータスライン](/images/claude-code-statusline-design/02.png)

```
in:114.5k/out:1.7k $2.02 | ctx:11% | Opus 4.8 (1M), high, think | ~/.claude | main | sid:97f7c684-b955-4e9c-a3bd-72a23665743e
```

今の設定との違いは次のとおりです。

| 項目 | 以前 | 今 |
| --- | --- | --- |
| 左端 | トークン数と料金 | コンテキスト、経過時間、5 時間枠、7 日枠 |
| 経過時間 | セッションを始めてから | 最後の応答が終わってから |
| 利用枠 | なし | あり |
| セッションの見分け方 | セッション ID | セッション名 |
| 料金 | トークン数と固定単価から計算 | `cost.total_cost_usd` |
| `think` | 表示 | なし |

以前のスクリプトには、直したほうがよい点が 2 つありました。

- **料金**: 特定のモデルの単価を書き込んでいたので、ほかのモデルでは合いません。累計のつもりで使っていたトークン数も、実際は直近の応答時点の値でした
- **経過時間**: UTC の時刻を手元の時刻として読んでいたので、日本では 9 時間ずれます

記録として全文を残しますが、新しく入れるなら、この記事の前半のスクリプトを使ってください。

:::details 以前のスクリプト全文（クリックで開閉）

```bash
#!/bin/bash
# Claude Code ステータスライン スクリプト

input=$(cat)

# --- モデル名（判別できる範囲で短縮：" context)" → ")"）---
model=$(echo "$input" | jq -r '.model.display_name // "Claude"')
model="${model/ context)/)}"

# --- reasoning effort / thinking / fast（1 回の jq でまとめて取得）---
# 1 行 1 値で出力し行単位で read（空値でもフィールドがずれないようにする）
{ read -r effort; read -r thinking; read -r fast_mode; } < <(
  echo "$input" | jq -r '.effort.level // "", (.thinking.enabled // false | tostring), (.fast_mode // false | tostring)'
)

# --- セッション ID（横断参照・ログ特定用にフル表示）---
session_id=$(echo "$input" | jq -r '.session_id // empty')

# --- 現在のディレクトリ（ホームを ~ に短縮）---
cwd=$(echo "$input" | jq -r '.workspace.current_dir // .cwd // ""')
cwd_short="${cwd/#$HOME/~}"

# --- Git ブランチ ---
branch=""
if [ -n "$cwd" ] && git -C "$cwd" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  branch=$(git -C "$cwd" --no-optional-locks symbolic-ref --short HEAD 2>/dev/null)
fi

# --- セッション経過時間（トランスクリプトの最初のエントリのタイムスタンプから算出）---
elapsed=""
transcript=$(echo "$input" | jq -r '.transcript_path // ""')
if [ -n "$transcript" ] && [ -f "$transcript" ]; then
  first_ts=$(head -1 "$transcript" 2>/dev/null | jq -r '.timestamp // empty' 2>/dev/null)
  if [ -n "$first_ts" ]; then
    start_epoch=$(date -j -f "%Y-%m-%dT%H:%M:%S" "${first_ts%%.*}" "+%s" 2>/dev/null \
                  || date -d "${first_ts%%.*}" "+%s" 2>/dev/null)
    now_epoch=$(date "+%s")
    if [ -n "$start_epoch" ] && [ -n "$now_epoch" ]; then
      diff_sec=$(( now_epoch - start_epoch ))
      if [ $diff_sec -lt 0 ]; then diff_sec=0; fi
      h=$(( diff_sec / 3600 )); m=$(( (diff_sec % 3600) / 60 )); s=$(( diff_sec % 60 ))
      if [ $h -gt 0 ]; then elapsed=$(printf "%dh%02dm" $h $m)
      else elapsed=$(printf "%dm%02ds" $m $s); fi
    fi
  fi
fi

# --- トークン数と料金（累計）---
total_in=$(echo "$input"  | jq -r '.context_window.total_input_tokens  // 0')
total_out=$(echo "$input" | jq -r '.context_window.total_output_tokens // 0')

# claude-opus-4-x 系の概算単価（入力 $15/M、出力 $75/M、キャッシュ読み $1.5/M、キャッシュ書き $18.75/M）
cache_read=$(echo "$input"  | jq -r '.context_window.current_usage.cache_read_input_tokens  // 0')
cache_write=$(echo "$input" | jq -r '.context_window.current_usage.cache_creation_input_tokens // 0')

cost=$(echo "$total_in $total_out $cache_read $cache_write" | awk '{
  cost = ($1 * 15 + $2 * 75 + $3 * 1.5 + $4 * 18.75) / 1000000
  if (cost > 0 && cost < 0.01) { printf "<$0.01" } else { printf "$%.2f", cost }
}')

# トークン表示（1000 単位で k 表示）
fmt_tokens() {
  local n=$1
  if [ "$n" -ge 1000 ] 2>/dev/null; then
    echo "$(echo "$n" | awk '{printf "%.1fk", $1/1000}')"
  else
    echo "$n"
  fi
}
tok_in=$(fmt_tokens "$total_in")
tok_out=$(fmt_tokens "$total_out")

# --- コンテキスト使用率 ---
ctx_pct=$(echo "$input" | jq -r '.context_window.used_percentage // empty')
ctx_str=""
[ -n "$ctx_pct" ] && ctx_str=$(printf "ctx:%.0f%%" "$ctx_pct")

# --- 組み立て ---
# 配列を区切り文字で連結するヘルパー（join_by SEP ELEM...）
join_by() {
  local sep="$1"; shift
  local out=""
  for x in "$@"; do
    if [ -z "$out" ]; then out="$x"; else out="${out}${sep}${x}"; fi
  done
  printf '%s' "$out"
}

parts=()
[ -n "$elapsed" ] && parts+=("$elapsed")
parts+=("in:${tok_in}/out:${tok_out} ${cost}")
[ -n "$ctx_str" ] && parts+=("$ctx_str")

# モデル / effort / think / fast（カンマ区切りで 1 グループ）
mgroup=()
[ -n "$model" ] && mgroup+=("$model")
[ -n "$effort" ] && mgroup+=("$effort")
[ "$thinking" = "true" ] && mgroup+=("think")
[ "$fast_mode" = "true" ] && mgroup+=("fast")
[ ${#mgroup[@]} -gt 0 ] && parts+=("$(join_by ", " "${mgroup[@]}")")

[ -n "$cwd_short" ] && parts+=("$cwd_short")
[ -n "$branch" ] && parts+=("$branch")
[ -n "$session_id" ] && parts+=("sid:$session_id")

result=$(join_by " | " "${parts[@]}")
echo "$result"
```

:::

## まとめ

- 左端の 4 つの数字で、コンテキスト、経過時間、5 時間枠、7 日枠が分かる
- セッション名を出しておくと、並べたセッションを見分けられる
- スクリプトを 1 本保存し、`settings.json` に `statusLine` を足せば再現できる

まず 4 つの数字だけを入れ、残りは好みで足し引きするのがおすすめです。
