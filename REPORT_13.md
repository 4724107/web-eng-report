# 第13回 Webエンジニアリング演習 レポート
## 学籍番号
4724107

## GETの一覧表示と入力欄の無効化
 - server/todos/tsの待ち時間を外し、app/api/todos/route.tsにGETを作ってpage.tsxのuseEffectから一覧を取得するようにした。
 - AddTodoForm.tsxの入力欄にはdisabledを付けたため、文字を入力できないことを確認した。
 - DevToolsのNetworkタブでも初回のGET/api/todosが200を返し、再読み込みした時も同じように、一覧が取得できた。

## POSTによる追加の実装
 - （変更したファイル・コード・要求と応答）
 - server/todos.tsのcreateTodoとroute.tsのPOSTでデータを保存して201を返すようにし、page.tsxのaddTodoとAddTodoForm.tsxの送信処理をつないだ。
 - DevToolsで確認すると、POSTの本文にtitleが入っていて、応答としてステータス201と作成した1件のJSONが返ってきていた。

## pageのState・Effect・関数Props
 - （説明・コード・確認結果）
 - todos・loading・error のStateで画面の表示を切り替え、useEffectで最初の1回だけGETを呼ぶようにしている。
 - AddTodoFormからage.tsxにあるaddTodoを呼ぶため、関数PropsのonAddを使った。

## ボタン・Enter・再読み込みの確認
 - （説明・コード・確認結果）
 - 入力欄にタイトルを入れて追加ボタンを押すと、一覧に新しい行（入力したタイトル）が増え、入力欄が空になった。
 - Enterキーで送信した場合も同じようにTODOが追加され、入力欄が空になることを確認した。
 - ページを再読み込みしてGETが走ったあとも、追加したTODOは消えずに一覧に残っていた。
