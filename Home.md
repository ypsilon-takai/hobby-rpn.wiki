# ホビーRPN電卓 Ypsilon project版 Wiki です。

Tokyo Flip Flopさんの[「ホビーRPN電卓(https://www.hobby-rpn.com/)」](https://www.hobby-rpn.com/)のファームウェアをいじって遊んでいます。

本家のgithubリポジトリで紹介いただきました！

## ファームウェアの書き換えについて

基板の裏から見えるチップは[Atmel(Microchip)のAVRマイコン、ATmega338p](https://www.microchip.com/wwwproducts/en/ATmega328P)です。
このチップにはUSBインターフェースが付いていないので、ケーブル一本で手軽にとは行きませんが、チップの内容の書き換え用のISP端子がアクセスしやすい場所に出してあるので、ちょちょっとした工作とAVRライタがあればファームを書き換えることができます。

書き換え方については、[本家の情報を参照ください。](https://github.com/tokyoff/hobby-rpn)

[[自分はICソケットを半田付けして使っています。|ホビーRPM電卓 ファームの書き換えかた]]

[sh1uraさんのgithubにArduinoを使った書き込み方が紹介されています](https://github.com/sh1ura/hobby-rpn)

## Underlayシート

キーに複数の機能を持たせたときに表示を追加したい。
既存の電卓でよくあるのがOverlayシートといって上に貼るやつですが、ホビーRPN電卓は透明版なので、下に差し込むものを作ればよさそうですね。下に入れるのでUnderlayってことで。

試しに作ってみました。お試しなので印字がずれていたりするのは置くとします。

スイッチ本体が隠れてしまうので、メカメカしさは減ってしまいますが、ちゃんとそれっぽい感じにはなります。

長押しの機能はキーの右側に書いてみました。 キートップに印字できないので、場所は少なくなりますね。

**シートのデータはリポジトリのunderlayディレクトリの中に、pdfとsvgで置いてあります。**

シートそのもの

<img src="wiki/Home/underlay_sheet.jpg" width="200" alt="シートそのもの">

付けたところ

<img src="wiki/Home/calc_w_underlay_sheet.jpg" width="200" alt="付けたところ">

## 操作について

未作成

## 
