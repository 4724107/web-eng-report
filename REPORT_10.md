# 第10回 Webエンジニアリング演習 レポート
## 学籍番号
4724107
## URLとファイルの対応
- Next.jsのApp Routerでは、app フォルダの中に作ったフォルダ名がそのままURLになり、その中に置いた page.tsx が表示される仕組みになっている。page.tsx には画面を表示する関数を書いて export default を付けておけば、そのURLを開いたときにページが表示される。

## layoutとchildrenの役割
- app/layout.tsxの役割は、アプリ全体に共通するレイアウトをまとめるファイル。全ページ共通のレイアウトをここに書いておけば、適応される。

- childrenの役割は、レイアウトの内側の表示を受け取るPropsで、URLに応じたpage.tsxの内容が入る。
## 3ページの動作確認
- /todos を直接開くと見出し「TODO」と説明文が表示された。
- トップページ（/）のリンクから /todos へ移動できた。
- pnpm exec next typegen、pnpm exec tsc --noEmit、pnpm run lint、pnpm run build がすべてエラーなく通った。

