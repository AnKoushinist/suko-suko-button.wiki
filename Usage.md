# すこすこ砲の使い方

## 基本
CUI版なので、`cmd.exe`やPowerShellを使って下さい。    
引数は以下の通り。    

```
SukoSukoCui.exe [EMIAL] [PASSWORD] <CHANNEL ID | SUKO LIST>
```

- `[EMIAL]` Googleアカウントのメールアドレス
- `[PASSWORD]` Googleアカウントのパスワード
- `<CHANNEL ID | SUKO LIST>` チャンネルIDかすこリストへのフルパス

<strike>[EMIAL](https://www63.atwiki.jp/syamugame/?pageid=19#Alphabet)?知らんな</strike>    
フルパスと言われたら、とにかくエクスプローラーからコマンドプロンプトにドラッグアンドドロップすれば良いです。    
自動的にフルパスが入力されるので、そのまま続けて入力してください。    

## オプション
- --first-10 : 最初の**10**個をすこる
- --suko [`N`] : 最初の`N`個をすこる
- --para [`N`] : `N`並列ですこる
- --headless [`true`|`false`] : ブラウザを表示するか否か。`false`で表示
- --proxy [`STR`] : プロキシSTR経由にする
- --export-suko [`PATH`] : 最終的な動画のリストを、すこリストとして`PATH`に出力。
- --export-error [`PATH`] : 最終的にエラーのままですこれなかった動画のリストを、すこリストとして`PATH`に出力。
- --import-skip [`PATH`] : `PATH`に指定されたすこリストの動画を、最終的な動画リストから削除。`Movies`タグのみ有効なので注意。
SUKOAuto.exe(原作)のオプションも一部使用できますが、実装に自信がないのでおすすめしません。
***

オプションは、ひとつながりであれば、どこの間にでも入れられます。   
例: `--suko 10 --para 100 example@suko.org sukosuko C:...`    
***

オプションの名前と値が離れているのは駄目です。    
駄目な例: `--suko example@suko.org 10 --para sukosuko 100 C:...`    
    
また、`--NAME=value`や`-n value`は使えません。(`=`で値を指定することは出来ず、短縮形は存在しない)    
駄目な例: `--suko=10 -p 100 example@suko.org sukosuko C:...`    

## その他
- 改造したりデコンパイルしたりしなければ、秘密を公開したり、外部に送信したりといったことはしません。
- ソースコードは非公開です。<strike>金を払えば売ったるで!ヒカル君!</strike>

## 謝辞
- **原作者** すこすこ砲兵 (`すこすこ砲兵◆6dk/bGqIms`)
- **Windows環境提供など** [@nao20010128nao](/nao20010128nao) ([Twitter](https://twitter.com/2ndlesmi))
- バグ報告者各位

## 原文 (エラーメッセージ)
```
エラー: [EMIAL] [PASSWORD] <CHANNEL ID | SUKO LIST>
オプション: 
--first-10 : 最初の10個をすこる
--suko [N] : 最初のN個をすこる
--para [N] : N並列ですこる
--headless [true|false] : ブラウザを表示するか否か。falseで表示
--proxy [STR] : プロキシSTR経由にする
--export-suko [PATH] : 最終的な動画のリストを、すこリストとしてPATHに出力。
--export-error [PATH] : 最終的にエラーのままですこれなかった動画のリストを、すこリストとしてPATHに出力。
--import-skip [PATH] : PATHに指定されたすこリストの動画を、最終的な動画リストから削除。
                       Moviesタグのみ有効なので注意。
オプションはEMIAL、PASSWORD、CHANNEL ID | SUKO LISTのいずれかの間に入れても構わない。
極端例: example@suko.org --suko 10 sukosuko --para 100 C:...
推奨例: --suko 10 --para 100 example@suko.org sukosuko C:...
SUKOAuto.exeのオプションも一部使用できますが、自信がないのでお勧めしません。
「すこリスト」については、suko-suko-buttonのWikiをご覧ください: 
https://github.com/AnKoushinist/suko-suko-button/wiki/SukoList-Root

We won't leak your private unless you don't modify, or decompile this!
Source code is hidden.
Original Author: SukoSuko hou-hei
Modified by: AnKoushinist
Thanks: The holy Hatsune Daishi
```