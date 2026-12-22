# 投資練習（Web版）

架空の市場でチャートの読み方を練習するアプリのWeb版です。市場・会社名・株価・コインはすべて架空で、投資助言ではありません。

公開先：https://shin762.github.io/toushi-renshu/

このリポジトリには、ビルド済みのファイルだけを置いています。

## 更新のしかた

`app-develop` で書き出し、このフォルダに上書きします（Git Bash の例）。

```bash
cd ../app-develop
MSYS_NO_PATHCONV=1 WEB_BASE_URL=/toushi-renshu npx expo export -p web --output-dir ../toushi-renshu-web
```

書き出し後に、次の4つをやり直します。

1. `index.html` の `<title>app-develop</title>` を、公開用のタイトルと説明文（og:title など）に置き換える
2. `index.html` の `</body>` の前に `<script src="/toushi-renshu/visit-counter.js" defer></script>` を入れる（アクセス数を数える `visit-counter.js` は、上書きしても残る）
3. `index.html` を `404.html` にコピーする（URL を直接開いたときも表示されるように）
4. `.nojekyll` を置く（`_expo` フォルダが GitHub Pages で無視されないように）
