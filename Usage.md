# すこすこ砲の使い方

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