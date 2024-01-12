# Overview
オリジナルカスタムUIは無限にカスタマイズ可能なブラウザ、Vivaldiの隠し機能（試験運用機能）であり、目玉機能でもあります｡VivaldiのUIはウェブ技術（HTMLやCSS）で成り立っているため、  
この機能は**試験運用機能**です｡ある日アップデートしてみたら突然使えなくなってもおかしくないし、それを使う事でVivaldiおかしくなっても自分でどうにかするしかありません｡ 幸いな事に[Vivaldiの日本語フォーラム](https://forum.vivaldi.net/category/26/%E6%97%A5%E6%9C%AC%E8%AA%9E-japanese)の雰囲気は非常に親しみやすいものですので、困ったときは躊躇なく助けを求めてみましょう｡きっと誰かが手を貸してくれます｡すでにオリジナルカスタムUIについてのスレッドも存在しますから、役に立つはずです｡  
また、ナポリタン寿司さんの記事  
[【Vivaldi】カスタムCSSの導入方法。自由にカスタマイズしてみよう！ | ナポリタン寿司のPC日記](https://www.naporitansushi.com/vivaldi-css/#)  
やVivaldi公式ブログの元気さんへのインタビュー記事  
[カスタムCSSで不要な物は非表示に、必要な物はクイックコマンドで呼び出す！UIデザイナーならではの #Vivaldiを使うワケ | Vivaldi Browser](https://vivaldi.com/ja/blog/why-i-choose-vivaldi-05-genki/#:~:text=Vivaldi%E3%81%AFUI%E3%82%82%E3%82%A6%E3%82%A7%E3%83%96%E6%8A%80%E8%A1%93%E3%81%A7%E4%BD%9C%E3%82%89%E3%82%8C%E3%81%A6%E3%81%84%E3%81%BE%E3%81%99%E3%80%82%E8%A8%AD%E5%AE%9A%E7%94%BB%E9%9D%A2%E3%81%AA%E3%81%A9Vivaldi%E7%8B%AC%E8%87%AA%E3%81%AE%E7%94%BB%E9%9D%A2%E3%82%92%E8%A1%A8%E7%A4%BA%E3%81%97%E3%81%9F%E7%8A%B6%E6%85%8B%E3%81%A7%E9%96%8B%E7%99%BA%E8%80%85%E3%83%84%E3%83%BC%E3%83%AB%E3%82%92%E9%96%8B%E3%81%8F%E3%81%A8%E3%80%81%E3%82%BF%E3%83%96%E3%83%90%E3%83%BC%E3%81%AA%E3%81%A9%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6UI%E9%83%A8%E5%88%86%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%A7%E3%81%8D%E3%81%BE%E3%81%99%E3%80%82)  
など、様々な方法で情報を入手する事が可能です｡  

# 環境構築
それでは実際にVivaldiのオリジナルカスタムUI（以下、カスタムCSS）を編集するための**macOS**向けの環境を準備していきます｡
参考文献では極力macOS以外も参照可能な情報を記載しますが、情報の確実性を担保するものではありません｡

## Requaiment
```
 macOS Sonoma 14.2.1（23C71）
 Vivaldi
 Visual Studio Code
```
実行するコマンドや環境がmac前提で書かれているのでmac以外では利用出来ません｡
Visual Studio Codeは必須ではありませんが、確実にあったほうが楽です｡ググればインストールできます｡  
また、gitとgithubアカウントがあれば自分のカスタムCSSを安全に保存できるので安心です｡  

ちなみに2024/01/12現在のわたしの環境は以下の通りです｡
```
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
このようなバーが見つからない場合、メニューバーの[表示]>[パスバーを表示]をオンにします｡そうするとこのバーが出てきますから、appのところを右クリックして、ターミナルで開きます｡書類>GitHubは無視してください｡  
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
この状態で`Standalne Mode.app`を起動するとVivaldiが立ち上がり、User Dataというフォルダが作成されます｡これでStandalne ModeのVivaldiが正常に動作するようになります｡  
Standalne ModeのVivaldiは通常にインストールしたものと別に起動します｡普段使いと同じバージョンで起動してカスタムCSSを書いていく事で、簡単かつ安全に動作するコードを書く事が出来るようになります｡  
また、カスタムCSSの適用にはブラウザの再起動が必要ですから、普段使いのブラウザでそれをする必要がなくなるのも利点ですね｡  

### オリジナルカスタムUI機能を有効化する
スタンドアロンVivaldiで 試験運用機能（vivaldi://experiments/）にアクセスします｡  
<img width="1932" alt="image" src="https://github.com/HALQME/VivaldiUI/assets/68320771/cb7e713e-565b-4097-9a0f-4ff85b889378">  
ここで  
[ ] Allow CSS modifications.  
のチェックボックスをオンにします｡  
そして一応再起動します｡  
すると、  
![image](https://github.com/HALQME/VivaldiUI/assets/68320771/98ebd94e-7749-4a28-82a0-38db6c62ffe9)
このように `vivaldi://settings/appearance/`に "オリジナルカスタムUI" という項目が表示されます｡  
そこで`フォルダを選択`をクリックし、`path/to/VivaldiUI_dev/enable`を開くと、再起動するごとにenableに存在するCSSファイルがVivaldiに適用されるようになります｡  
これでカスタムCSSを書く準備が整いました｡