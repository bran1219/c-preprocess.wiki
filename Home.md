Welcome to the c-preprocess wiki!

1. perl mycpp.pl *.[ch] を実行すると、comment/ decomment/ deifdef/ structs/ の各フォルダにコメントを抽出した結果、コメント削除したコード、#ifedf処理したコード、構造体を抽出したコードを出力します

2. ./execflow.sh deifdef/*.[ch] を実行すると下記のファイルを出力します
* tmp.txt --- cflow 結果
* tmpError.txt --- cflow エラー
* tmpmydot.txt --- tmp.txt を dot言語にしたファイル
* tmpmydotcount.txt --- dot言語を解析し呼び出し数、呼び出され数をカウントしたファイル
* structs.txt --- structs/フォルダの構造体を一つにまとめたファイル
* structsmydot.txt --- 構造体の関係をdot言語にしたファイル
* tmpmydot.txt.svg --- tmpmydot.txt を dot言語からsvg画像にしたファイル
* structsmydot.txt.svg --- structsmydot.txt を dot言語からsvg画像にしたファイル 

3. htmファイルに、jQuery, jQuery-UI, svgCont.js をインクルードするとsvg画像に対していくつかの操作ができます
* ex. sqlite3.htm
