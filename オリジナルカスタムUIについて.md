# Overview
オリジナルカスタムUIは無限にカスタマイズ可能なブラウザ、Vivaldiの隠し機能（試験運用機能）であり、目玉機能でもあります｡  
この機能を使う上で理解すべき最も重要な事は、**試験運用機能である** ということです｡  
**試験運用機能**です｡ある日アップデートしてみたら突然使えなくなってもおかしくないし、それを使う事でVivaldiおかしくなっても自分でどうにかするしかありません｡ 幸いな事に[Vivaldiの日本語フォーラム](https://forum.vivaldi.net/category/26/%E6%97%A5%E6%9C%AC%E8%AA%9E-japanese)の雰囲気は非常に親しみやすいものですので、困ったときは躊躇なく助けを求めてみましょう｡きっと誰かが手を貸してくれます｡すでにオリジナルカスタムUIについてのスレッドも存在しますから、役に立つはずです｡

# 環境構築
それでは実際にVivaldiのオリジナルカスタムUI（以下、カスタムCSS）を編集するための**macOS**向けの環境を準備していきます｡
参考文献では極力macOS以外も参照可能な情報を記載しますが、情報の確実性を担保するものではありません｡

## Requaiment
```
 Vivaldi
 Visual Studio Code
```
Visual Studio Codeは必須ではありませんが、確実にあったほうが楽です｡ググればインストールできます｡  
また、gitとgithubアカウントがあれば自分のカスタムCSSを安全に保存できるので安心です｡  

ちなみに2024/01/12現在のわたしの環境は以下の通りです｡
```
macOS Sonoma 14.2.1（23C71）
Vivaldi : 6.5.3206.53 (Stable channel) （arm64） 
```
## 構成
### 作業用のフォルダと本番環境用のフォルダを作成する
好きなところに二つのフォルダを作成します｡  
名前は`VivaldiUI_dev`と`VivaldiUI`とかで良いでしょう｡  
それぞれのフォルダ構成は以下のようにします｡  
```
(VivaldiUI|VivaldiUI_dev)
.
├── disable
└── enable

```
なぜこのような形にするのか、はカスタムCSSを部品ごと、欲を言えば機能ごとに分けて作成するからです｡  
後から述べますが、VivaldiはカスタムCSSのフォルダを指定するとその中のCSSファイルすべてを参照します｡そのため、上記のフォルダ構成でカスタムCSSを`path/to/VivaldiUI/enable`にするとカスタムCSSファイルをenableとdisableで移動させるだけでオンオフが出来るようになります｡便利ですね｡

### スタンドアロンのVivaldiをインストールする
スタンドアロンのVialdiはWindowsではインストール時に設定できるようですが、macではデフォルトでは不可能です｡  
公式ブログの記事でmacでのスタンドアロンVivaldiのインストール方法が解説されていますのでそれを利用します｡  
[Run multiple copies of Vivaldi on macOS | Vivaldi Browser](https://vivaldi.com/blog/run-multiple-copies-of-vivaldi-on-mac/)  

では先ほど作成した開発用のフォルダに新しくappというフォルダを作成します｡

```
VivaldiUI_dev
.
├── app
├── disable
└── enable

```
こうなります｡appの場所は実際のところどこでも良いです｡開発用のフォルダにあれば十分です｡  
ここでFinderの下部を確認します｡  
<img width="279" alt="image" src="https://github.com/HALQME/VivaldiUI/assets/68320771/a2852c66-f516-433c-84ee-f803bb92dbb8">  
このようなバーが見つからない場合、メニューバーの[表示]>[パスバーを表示]をオンにします｡そうするとこのバーが出てきますから、appのところを右クリックして、ターミナルで開きます｡
するとターミナルが立ち上がります｡この辺の説明は本筋じゃないので省略しますが、ターミナルで文字が入力できることが分かると思います｡以下を1行ずつコピーして一考していきます
```shell
mkdir -p Standalone\ Mode.app/Contents/MacOS
```
```shell
printf '#!/bin/sh\nopen -a "${0%%/*.app/*}"/[!\(Standalone\)]*.app --args --user-data-dir="${0%%/*.app/*}/profile"\n' > Standalone\ Mode.app/Contents/MacOS/Standalone\ Mode 
```
```shell
chmod +x Standalone\ Mode.app/Contents/MacOS/Standalone\ Mode
```
```shell
cp -r /Applications/Vivaldi.app ./
```
これらのコードを実行した結果は以下の通りのフォルダ構造になります｡
```
VivaldiUI_dev
.
├── app
│   ├── Standalone Mode.app
│   └── Vivaldi.app
├── disable
└── enable

```
