(タイトルに `+` の文字が使用できないので、 `plus` で代用しています。)

基本的に clang-format -i -style=file [ファイル名] を実行して、変更がなければ ok です。
それ以外に気をつけるべき点を以下に挙げます。

## `int main(void)`
C++ のエントリポイントとして、 `int main(void)` と `int main()` のどちらも合法ですが、本プロジェクトでは `int main(void)` を採用します。