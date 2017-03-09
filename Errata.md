印刷されたテキストで、誤った表記をしている部分を以下に記述します。お手数ですが、下記のように読み替えもしくは修正を行ってください。

## UNIX基本コマンド

* p21 実習15<br>
copyfile を newfile と読み替えてください。

## エディタとスクリプト

* p47 実習<br>
3) では "emacs 1433T_HUMAN.sprot" と入力する。<br>
4) では、別名を "test.txt" とする。<br>

* p56 example4.sh <br>
入力するソースの１行目に以下を追加してください。<br>
　<pre>#!/bin/sh</pre>

## R入門

* p67　（参考）plotのオプション　<br>
　下から3行目<br>
    * 誤：　plot(par)
    * 正：　help(par)

* p72 データフレームの読み込み(1)<br>
<pre> scan(file, what = "", sep = sep, quote = quote, nlines = 1, quiet = TRUE,  でエラー: 
   'sep' の値が不正です: 1 バイトでなくてはなりません </pre>
このようなエラーが出る場合、sep="（タブ）"のクォーテーションの中身が間違っています。
テキストは￥t（円マークとt）となっていますが、実際は”バックスラッシュ＋t”となります。<br>
Macの日本語キーボードで入力する場合、optionキー+"¥" で入力できます。
<pre>cancer &lt;- read.table("lung_cancer.txt", sep="\t", header=T, row.names=1)</pre>
もしくは、エディタを使用して「tabキー」を押してタブ空白を入れてください。(sepに入れられているのはtabキーによる空白です。)
<pre>cancer &lt;- read.table("lung_cancer.txt", sep="   ", header=T, row.names=1)</pre>
恒常的に設定するには、メニュー右上のひらがな/英字 をクリック、「環境設定を表示」を選択、
「入力文字」の「JISキーボードの¥キーで入力する文字」を「\（バックスラッシュ）」に変更

## 生物情報解析システムの使い方

* p143 データをコピー

ファイルを送信するには送信先のユーザー名とホスト名が必要です。下記のように直してください。
<pre>$ scp -r 7_bias <i>username</i>@bias4.nibb.ac.jp:</pre>

## 復習問題
### 1 UNIX基本コマンド　*8

誤：　SYYM_DROME.sprot

正：　2A5G_MOUSE.sprot

### 4 NGS基本フォーマットとクオリティコントロール 3

誤：　-qv 30

正：　-q 30
