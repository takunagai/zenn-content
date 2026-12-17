---
title: Rex の New Session をホームではなく scratch (雑用プロジェクト) で開く ─ REX_BLOCK で切り替える
emoji: 🐸
type: tech
topics:
  - rex
  - claudecode
  - terminal
  - zsh
  - powershell
published: true
---

:::message alert
**この記事の設定は、今は入れないでください。**

2026-12-16 公開の Rex for Mac 1.0.1（Build 2429）で、Settings → Terminal → New Sessions に Default folder が追加されました。新しい Rex セッションの開始フォルダを、Rex 側で指定できます（[changelog](https://www.superlogical.com/rex/changelog)、[Mac settings](https://www.superlogical.com/rex/docs/reference/mac-settings)）。Default folder に `~/Projects/scratch` を設定してください。

すでに `~/.zshrc` の分岐を入れた方は、記事後半の「Rex に設定が入ったら元に戻す」の手順で分岐を消してから、Default folder を設定してください。`~/.zshrc` の分岐は、ホームで始まったシェルすべてに効きます。そのため、プロジェクトの Rex セッションでペインを分割したときも scratch に移ってしまいます（私の環境でも 2026-12-17 に起きました）。Default folder は、新しい Rex セッションにだけ効きます。

以下の本文は、まだこの設定がなかった 2026-12-09 時点（Build 2429 より前の 1.0.1）の内容です。`REX_BLOCK` で「Rex の中か」を見分ける方法は今も使えるので、記録として残しています。
:::

ターミナルアプリの [Rex](https://www.superlogical.com/rex) では、サイドバーの New Session ボタンを押すと、ホームディレクトリでシェルが開きます。しかし、ホームで Claude Code で作業することはありません。新しいセッションを開くたびに、まずどこかへ `cd` してから起動していました。ちょっとした質問をしたいだけのときも、この一手間が挟まります。地味に面倒です。

そこで、どのプロジェクトにも属さない雑用のためのフォルダ `~/Projects/scratch` を作り、Rex でホームから開いたターミナルは、最初からこのフォルダで始まるようにしました。

この記事では、その手順と、設定の要になる環境変数 `REX_BLOCK` の仕組みを紹介します。最後に、Windows（PowerShell）で同じ設定をする例も載せています。

:::message
記事の内容は Rex 1.0.1、macOS 15.8、zsh 5.9、Claude Code 2.1.340 で、2026-12-09 に確かめたものです。Windows の節だけは公式ドキュメントをもとに書いており、実機では確かめていません。
:::

## まず雑用の置き場 scratch を作る

:::message
すでに雑用向けのフォルダがある方は、このセクションを飛ばし、以降のパスはご自身の作業フォルダのパスに読み替えて進めてください。
:::

最初に、開く先のフォルダを作ります。中身は空で構いません。

```sh
mkdir -p ~/Projects/scratch
```

コマンドやツールについての質問、使い捨てのスクリプト、試しに動かすだけのコマンドなど、どのプロジェクトにも属さない作業は意外と多くあります。こうした雑用の受け皿として、scratch のようなプロジェクトを 1 つ作っておくと便利です。行き場に迷わず、すぐ `claude` を起動できます。育ちそうな作業が出てきたら、独立したフォルダに切り出します。

:::details ホームで Claude Code を起動しない理由
ホームで `claude` を起動すれば済むように見えますが、困ることが 3 つあります。

まず、フォルダの信頼確認が毎回出ます。Claude Code は、初めて起動したフォルダで「このフォルダを信頼するか」を聞きます。ふつうは一度承認すれば記録されますが、ホームだけは承認がそのセッション限りで、ディスクに保存されません。公式の [Security](https://code.claude.com/docs/en/security) ページでも、ホームではなくプロジェクトのサブディレクトリから起動するよう勧めています。

次に、作業の範囲がホーム全体に広がります。ファイルを探すときはホームの下をすべてたどるので、`~/Library` のような巨大なフォルダや、メモ・設定ファイルの置き場まで対象に入ります。検索が遅くなるうえ、関係のないファイルに触れる機会も増えます。

最後に、記録が 1 か所に溜まり続けます。Claude Code の auto memory は、プロジェクトごとに `~/.claude/projects/<project>/memory/` へ保存されます（[公式の Memory のページ](https://code.claude.com/docs/en/memory)）。ホームで起動した会話は、話題に関係なくすべて同じフォルダ（私の環境では `~/.claude/projects/-Users-<ユーザー名>/`）に入るので、あとから分けられません。

scratch で起動すれば、こうした問題はどれも起きません。信頼の承認は一度で済み、探す範囲は scratch の中だけになり、記録もほかのプロジェクトと混ざりません。

なお、auto memory の保存先は git リポジトリ単位で決まります。scratch を別の git リポジトリの中に置くと、記録はそのリポジトリと共有されます。リポジトリの外に置くか、scratch 自体を独立したリポジトリにしてください。
:::

## Rex には開始ディレクトリの設定がない

次は、Rex の新しいセッションを scratch で開く設定をする番です。最初は Rex の設定で開始ディレクトリを変えられると思っていましたが、公式ドキュメントを調べると、Rex 1.0.1 の Mac アプリにその設定はありませんでした。Settings > Terminal > Shell にあるのは、起動するシェルを変える Startup command だけです。Rex は更新が速いので、いずれ追加されるかもしれません。そのときに今回の設定を元に戻す手順は、記事の後半にまとめました。

代わりの方法として、3 つを比べました。

| 方法 | 効く範囲 | 欠点 |
| --- | --- | --- |
| `cmd+n` を自作のアクションに割り当て直す（`init.lua` の `rex.bind`） | `cmd+n` キーだけ | サイドバーのボタンとメニューは組み込みの `session.new` を呼ぶため、効かない見込み |
| セッションの作成イベント（`session_created`）を待ち受けるスクリプト | すべての入口 | `rex.on` は `rex do` で動かすスクリプトでしか使えない。CLI の `rex events` で購読する方法も含め、待ち受けるプロセスを常駐させる仕組みが別に必要になる |
| シェルの起動ファイル（`~/.zshrc`）で移動する | ホームで開くすべてのターミナル | ホームで開くタブや分割ペインも移る（後述） |

Rex の機能を使う上の 2 つは、どちらも決め手に欠けます。発想を変えると、どの入口から開いても、最後に動くのはシェルです。それなら Rex ではなく、シェル側で対処すれば十分です。

ただし `~/.zshrc` は、Terminal.app や VS Code の統合ターミナルなど、Rex 以外のターミナルでも読まれます。Rex の中で動いているときだけ効かせる目印が必要です。そこで使うのが `REX_BLOCK` です。

## REX_BLOCK で「Rex の中か」を見分ける

`REX_BLOCK` は、Rex がすべてのターミナルに設定する環境変数で、そのターミナル自身のブロック ID が入っています。公式ドキュメントの [CLI のページ](https://www.superlogical.com/rex/docs/automate/cli)では、`REX_SERVER` と並べて次のように説明されています。

| 変数 | 中身 |
| --- | --- |
| `REX_BLOCK` | ターミナル自身のブロック ID |
| `REX_SERVER` | ターミナルを動かしているサーバーのアドレス |

ブロック（block）は、Rex の用語でペインのことです。CLI ではタブをウィンドウ（window）、ペインをブロックと呼びます。ブロック ID は `block:01a10d99-...` のような形式で、一度振られたら変わらず、ほかのブロックに使い回されることもありません。

本来の役目は、`rex` コマンドに「どこを操作するか」を教えることです。たとえば `rex split` を引数なしで実行すると、コマンドを打ったペインが分割されます。`rex capture` や `rex send` も、`--block` を省くと `REX_BLOCK` のブロックを対象にします（[CLI リファレンス](https://www.superlogical.com/rex/docs/reference/cli)）。セッションを指定する引数にブロック ID を渡すこともでき、`-s "$REX_BLOCK"` と書けば「いま操作しているターミナルのセッション」になります。

今回は、この変数を別の用途に使います。Rex のターミナルには必ずあり、ほかのターミナルにはないので、「Rex の中で動いているか」の目印になるからです。

判定に値そのものは要りません。zsh の `${REX_BLOCK+x}` は、変数が設定されていれば `x`、なければ空になります。値を画面やログに出さずに、有無だけを確かめられます。

:::message
Rex の中で起動したプログラムにも `REX_BLOCK` は引き継がれます。Claude Code の hook で「Rex の中のときだけ何かを出す」といった切り分けにも、同じ判定が使えます。
:::

## ~/.zshrc に分岐を 1 つ足す

材料がそろったので、`~/.zshrc` の末尾に次の設定を足します。

```zsh:~/.zshrc
# >>> Rex: ホームで開いたターミナルを scratch へ
# Rex の中（REX_BLOCK がある）で、ホームから始まった対話シェルだけ ~/Projects/scratch に移る。
if [[ -n "${REX_BLOCK+x}" && -o interactive && "$PWD" == "$HOME" && -d "$HOME/Projects/scratch" ]]; then
  cd "$HOME/Projects/scratch"
fi
# <<< Rex
```

移動するのは、4 つの条件がそろったときだけです。

- `-n "${REX_BLOCK+x}"`: Rex のターミナルであること。Terminal.app などでは何も起きません
- `-o interactive`: 人が使う対話シェルであること。`zsh -c '...'` のようなスクリプト実行でディレクトリが変わると、思わぬ場所でコマンドが動いてしまいます
- `"$PWD" == "$HOME"`: ホームで始まったこと。プロジェクトのフォルダを指定して開いたときは、そのままにします
- `-d "$HOME/Projects/scratch"`: 移動先があること。フォルダを消したあと、起動のたびにエラーが出るのを防ぎます

やめたくなったら、先頭と末尾のコメント（目印の行）で囲んだ部分を消すだけです。すでに開いているシェルには影響しないので、試すときは新しいターミナルを開いてください。

## 確かめた結果

### シェル単体で 4 通り

まずは Rex のアプリを使わずに、シェル単体で 4 つの組み合わせを試しました。`zsh -i -c pwd` は、対話シェルとして `~/.zshrc` を読んでから `pwd` を実行します。

```sh
cd ~ && zsh -i -c pwd                      # Rex の中・ホーム
cd /tmp && zsh -i -c pwd                   # Rex の中・ホーム以外
(unset REX_BLOCK; cd ~ && zsh -i -c pwd)   # Rex の外・ホーム
cd ~ && zsh -c 'source ~/.zshrc; pwd'      # 非対話・ホーム
```

| 条件 | 結果 |
| --- | --- |
| Rex の中・ホーム | `~/Projects/scratch` |
| Rex の中・ホーム以外（`/tmp`） | `/tmp` |
| Rex の外（`REX_BLOCK` なし）・ホーム | ホームのまま |
| 非対話・ホーム | ホームのまま |

### Rex のアプリから開く

続いて Rex のアプリで、サイドバーの New Session ボタン、File > New Session（`cmd+n`）、メニューの New Window の 3 つの方法で開き、`pwd` を実行しました。どれも `~/Projects/scratch` で始まりました。もう `cd` は要りません。

### rex new だけは別の動きをする

1 つだけ、想定と違う動きがありました。CLI の `rex new` で場所を指定せずにセッションを作ると、ホームではなく、`rex new` を実行したディレクトリで開きます。`~/Projects/rex` で実行したら、新しいセッションも `~/Projects/rex` で始まりました。公式の CLI リファレンスには、この既定の挙動についての記述がありません。

これは、Claude Code に「新しいセッションを開いて」と頼んだときに影響してきます。エージェントは作業中のフォルダから `rex new` を実行するので、新しいセッションはそのプロジェクトで開き、今回の設定は効きません。とはいえ、作業中のプロジェクトで開くのは自然な動きなので、私はこのままにしています。scratch で開きたいときは、`-c` で場所を指定します。

```sh
rex new -c ~/Projects/scratch
```

### 副作用

ホームで開いたタブや分割したペイン、サーバーの再起動でホームに戻ったシェルも、scratch に移ります。ホームで作業したいときは `cd ~` で戻ってください。

## Rex に設定が入ったら元に戻す

今回の方法は、Rex に開始ディレクトリの設定がないための回り道です。将来のバージョンで設定が入ったら、`~/.zshrc` の分岐を外して、設定を Rex 側へ移します。新しいバージョンの内容は、公式の [changelog](https://www.superlogical.com/rex/changelog) で確かめられます。

両方を残すと、Rex の設定でホームを指定して開いたときにも scratch へ移ってしまい、どちらが効いているのか分かりにくくなります。先に分岐を外してから、Rex 側の設定に切り替えてください。

分岐は目印の行で囲んであるので、手で消すか、次のコマンドでまとめて削除できます。

```sh
sed -i.bak '/^# >>> Rex: ホームで開いたターミナルを scratch へ/,/^# <<< Rex$/d' ~/.zshrc
```

`-i.bak` を付けているので、消す前の内容が `~/.zshrc.bak` に残ります。macOS の `sed` と GNU の `sed` のどちらでも動く書き方です。私の環境では、`~/.zshrc` のコピーで試し、目印で囲んだ行だけが消えることを確かめました。分岐の前に空行を入れて追加していた場合は、その空行が 1 行残りますが、動作には影響しません。

分岐を消したら、Rex で新しいセッションを開いて `pwd` を実行し、ホームが表示されれば元に戻っています。問題がなければ `~/.zshrc.bak` は削除して構いません。そのうえで、Rex の設定で開始ディレクトリを `~/Projects/scratch` にします。

`~/Projects/scratch` のフォルダ自体は、Rex の設定とは関係なく雑用の置き場として使えるので、残しておいて問題ありません。

## 補足: Windows の場合

:::message alert
この節は Rex の公式ドキュメントをもとに書いたもので、Windows の実機では確かめていません。
:::

Rex の Windows 版は、2026-12-09 時点でサーバーが一般公開、クライアントアプリがアルファ版（登録したテスター向け）です（[Installation](https://www.superlogical.com/rex/docs/installation)）。[Running on Windows](https://www.superlogical.com/rex/docs/windows/running) によると、各ターミナルはサーバーの PATH にある `pwsh.exe`、なければ `powershell.exe` を起動します。`rex` コマンドなどで起動したサーバーは、ターミナルに渡す環境変数を許可リストで絞りますが、`REX_*` はそのリストに入っているので、同じ判定が使えます。

PowerShell では、起動時に読まれるプロファイル（`$PROFILE` が指すファイル）に書きます。

```powershell:Microsoft.PowerShell_profile.ps1
# Rex の中（REX_BLOCK がある）で、ホームから始まったときだけ ~\Projects\scratch に移る
$scratch = Join-Path $HOME 'Projects\scratch'
if ($env:REX_BLOCK -and (Get-Location).Path -eq $HOME -and (Test-Path $scratch)) {
  Set-Location $scratch
}
```

zsh 版との違いは 2 つです。

- PowerShell の文字列比較に使う `-eq` は、大文字と小文字を区別しません。Windows のパス比較にはこれで十分です
- zsh 版の「対話シェルかどうか」の条件は入れていません。PowerShell は `-NoProfile` を付けない限りプロファイルを読むので、Rex の中のホームで `pwsh -Command ...` を実行したときも移動します。スクリプトから呼ぶときは `-NoProfile` を付けてください

プロファイルがまだなければ、次のコマンドで作れます（[about_Profiles](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles) と同じ形）。`Test-Path` の確認を外して `-Force` だけで実行すると、既存のプロファイルが空のファイルで上書きされるので注意してください。

```powershell
if (!(Test-Path -Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }
```

Rex に開始ディレクトリの設定が入り、元に戻すときは、`notepad $PROFILE` などでプロファイルを開き、この分岐を消してください。

## まとめ

- Rex 1.0.1 には新規セッションの開始ディレクトリの設定がないので、シェルの起動ファイルで移動します。`REX_BLOCK` の有無で、Rex の中のときだけ効かせます
- CLI の `rex new` は、場所を省くと実行したディレクトリで開きます。scratch で開くときは `-c` を付けます
- どのプロジェクトにも属さない質問やちょっとしたタスクの受け皿として、雑用向けの `~/Projects/scratch` を 1 つ作っておくと便利です

`REX_BLOCK` は、シェルの設定に限らず、「Rex の中かどうか」を見分けたい場面で使えます。Rex 向けの設定を足すときは、まずこの変数で範囲を絞っておくと、ほかのターミナルを巻き込みません。
