**本ドキュメントはあくまでメンテナの環境で実行したことの紹介です。**
**Linux上でNNDD+DMCの動作を保証するものではなく, またLinux環境での動作に関してのご質問にはお答えしかねます。**

基本
----
Adobe AIRが[Wine][]上で動作するため, NNDD+DMC on AIR on Wine on Linuxの構成で一応動作すると思われる。

![NNDD+DMC on Ubuntu LTS](images/ubuntu/ubuntu.png)

[Fedora][]
----------
### [Wine][]のインストール
[Fedora][]は公式レポジトリ(fedora-updates)に必要なものが全て含まれているので, 下記コマンドでインストールする.

```sh
sudo dnf install wine wine-mono winetricks mingw32-wine-gecko mingw64-wine-gecko
sudo winetricks --self-update
```

インストール後, 再起動をしておく。

### Adobe AIRのインストール
Adobe AIRはGUIでインストールしようとすると上手くいかないらしい([Winetricks/winetricks#821][])ので, [Winetricks][]経由でインストールする。

Winetricksを起動するとまず次のような警告が表示される。

![Wintricks Alert 1](images/fedora/winetricks-alert01.png)

これは無視して問題ないので, そのままOKを押下し, 最初に表示される画面で **Select the default wineprefix** を選択してOKを押す。

![Wintricks 1](images/fedora/winetricks01.png)

次の画面では **Install a Windows DLL or component** を選択する。

![Wintricks 2](images/fedora/winetricks02.png)

最後にインストールするものの選択画面になるので, ここで **adobeair** にチェックを入れてインストールする。

![Wintricks 3](images/fedora/winetricks03.png)

AIRのインストールを開始すると次のエラーメッセージのような警告が表示されるが, これはAIRインストーラを普通に実行すると上手くインストール出来ないため, ワークアラウンドとしてサイレントインストールする旨を表示しているだけでエラーではない。
このままOKを押下して *What do you want to do?* の画面が表示されればインストールは成功している。

![Wintricks Alert 2](images/fedora/winetricks-alert02.png)

### NNDD+DMCのインストール
リリースページから最新の[NNDD+DMC][]のWindows用バイナリ, つまり`.exe`のインストーラをダウンロードする。
ダウンロードしたインストーラを右クリックして開くアプリケーションの選択画面を表示し,　**Wine Windowsプログラムローダー**を選択することでインストーラが起動する。

![Installer 1](images/fedora/installer02.png)

あとはインストーラに従ってインストールすればよい。
途中, インストール先がWindowsのパスになっているが, これに対応するディレクトリ構造が`~/.wine`ディレクトリ以下に自動生成されるため, このままインストールしてしまってよい。

![Installer 2](images/fedora/installer03.png)

尚, **インストール後にアプリケーションを起動**にチェックを入れていても自動起動はしないので, アクティビティオーバービューやアプリケーションから起動する。


***Fedoraの場合, 実際に動画視聴を行うには別途コーデック等をインストールする必要がある***

[Ubuntu LTS][Ubuntu]
--------------------
### [Wine][]のインストール
[Ubuntu][]ではまず32bitアーキテクチャを有効にする必要がある。

```sh
sudo dpkg --add-architecture i386 
```

また[Ubuntu LTS][Ubuntu]の標準レポジトリに含まれている[Wine][]はバージョンが古いため, [公式ページのドキュメント](https://wiki.winehq.org/Ubuntu)に従いリポジトリを指定して最新版の[Wine][]をインストールする。

```sh
wget -nc https://dl.winehq.org/wine-builds/Release.key
sudo apt-key add Release.key
sudo apt-add-repository https://dl.winehq.org/wine-builds/ubuntu/
sudo apt-get install --install-recommends winehq-stable
```

更に, [Winetricks][]も古いバージョンが提供されており, かつ`--self-update`オプションが無効にされているため, こちらも[公式のREADME][Winetricks]に従って最新のものをインストールしておく必要がある。

```sh
wget https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks
chmod +x winetricks
sudo mv winetricks /usr/local/bin
sudo winetricks --self-update
```

インストール後, 再起動をしておく。

### Adobe AIRのインストール
[Winetricks][]を手動インストールしたので, 下記コマンドで起動する。

```sh
winetricks
```

起動後はほぼFedoraの場合と同様だが, [Ubuntu][]の場合は文字化けが発生するため注意。
インストールの操作が行いにくいもののとりあえず実用上特に問題は起こっていない。

### NNDD+DMCのインストール
こちらも文字化けが起こることを除いて[Fedora][]の場合とほぼ同様である。

#### 初回起動時の注意
[Ubuntu][]の場合は初回起動時に文字化けした状態で起動し, ログインが正常に行えない。
そのため, 初回起動時は**ログインしない**を選択し, 設定から適切なフォントを選択してからログイン操作を行う必要がある。
初回以降は選択されたフォントでレンダリングされるため, 文字化けは発生しなくなる。


[Wine]: https://www.winehq.org/
[Winetricks]: https://github.com/Winetricks/winetricks
[Winetricks/winetricks#821]: https://github.com/Winetricks/winetricks/issues/821
[Fedora]: https://getfedora.org/
[Ubuntu]: https://www.ubuntu.com/
[NNDD+DMC]: https://github.com/SSW-SCIENTIFIC/NNDD/releases/latest