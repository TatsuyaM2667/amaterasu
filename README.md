# amaterasu

Read, set, save and restore screen brightness without root (via logind).

画面の明るさを読む・変える・覚えて戻す小さなコマンド(brightnessctl の代わり。root なしで logind 経由)。

- 動くところ: Linux(glibc / musl)
- 1 つのことだけをして、標準入出力でやりとりします(Unix の考え方)。どのデスクトップ・スクリプト・バーからも使えます。[SeoritsuOS](https://github.com/TatsuyaM2667/SeoritsuOS)(旧名 ame-shell)から切り出したもので、SeoritsuOS は要りません。

## 使い方

```text
amaterasu: 画面の明るさを読む / 変える(brightnessctl の代わり)。
名前は光の神、天照大神(あまてらす)から。

  amaterasu                 今の明るさ(0〜100 の数)を 1 行
  amaterasu set 40          40% に(40% とも書ける)
  amaterasu set +5 / -5     5% 明るく / 暗く(brightnessctl の 5%+ / 5%- の書き方も読む)
  amaterasu restore         最後に set した明るさに戻す(起動時。カーネルは再起動のたびにファームウェアの値に戻すので)

set した明るさ(%)は $XDG_STATE_HOME/ame-shell/light に覚える。

/sys/class/backlight の最初の機器を使う。書き込めればそこへ直接、書き込めなければ(ふつうは root だけ)
logind(elogind)の Session.SetBrightness に頼む(ログイン中の人なら root なしで変えられる)。
真っ暗で戻せなくならないよう 1% より下にはしない。
終了コード: 0 できた / 1 バックライトが無い・変えられない / 2 使い方の誤り
```

## 入れ方

Arch Linux(AUR):

```sh
yay -S amaterasu-git
```

ほかの OS(ソースから):

```sh
git clone https://github.com/TatsuyaM2667/amaterasu.git && cd amaterasu
zig build -Doptimize=ReleaseSafe   # zig-out/bin/amaterasu
zig build test
zig build -Doptimize=ReleaseSafe --prefix ~/.local   # ~/.local/bin に入れる
```

- 作るのに要るもの: Zig 0.13
- 開発用のパッケージ: Debian・Ubuntu: libdbus-1-dev pkgconf / Fedora: dbus-devel / Alpine: dbus-dev pkgconf / FreeBSD: dbus pkgconf

## 部品として組み込む

コマンドとして呼ぶほかに、Zig 0.13 のプロジェクトの依存に入れて、一緒に作れます。

```sh
zig fetch --save git+https://github.com/TatsuyaM2667/amaterasu
```

```zig
const dep = b.dependency("amaterasu", .{ .target = target, .optimize = optimize });
b.installArtifact(dep.artifact("amaterasu")); // コマンドを自分のものと一緒に入れる
exe.root_module.addImport("amaterasu", dep.module("amaterasu")); // 中の部品(paths)を @import("amaterasu") で使う
```

## このリポジトリについて

正本は SeoritsuOS の `src/cmd/amaterasu.zig` です。このリポジトリは `scripts/split-repos.sh` が生成して同期しています。直したいところがあれば SeoritsuOS の方へお願いします。

ライセンス: GPL-3.0(SeoritsuOS と同じ)
