# 第12回 Webエンジニアリング演習 レポート
## 学籍番号
4724107

## Promiseとawaitの役割
 - DBなどからデータを取得する処理はすぐには終わらないため、結果として「後で配列がられる状態」をあらわ明日Promise<TODO[]>が返ってくる。Promiseのままでは中身を取り出して一覧表示に使えないため、まず結果を受け取ってから、その配列を表示に使う。
 - 関数にasyncをつけて、await getTodos()と書くことで、データを受け取ったTodo[]配列を表示に使えるようになる
 - 実際に1.5秒の待ち時間をいれて　/todosを開いたとこ、1.5秒ほど待ってからTODO一覧が表示されるのを確認した。

## 4状態と表示ファイルの対応
 - データ取得の4つの状態はそれぞれ別のファイルが役割を分担している。
 - 取得中のローディング画面はloading.tsxが担当して読み込み中であることをアピールし、取得がエラーで失敗したときはClient Componentであるerror.tsxに切り替わり、reset()ボタンで再試行できるようになっている。
 - 取得に成功した場合は、page.tsxが表示し、1件以上ならTodoListに渡して一覧を表示し、0件なら「登録されているTODOはない」と表示する。
 - 実際にブラウザでそれぞれの状態が正常に切り替わり、正しく画面が表示されることを確認した。


## 0件表示の実装と確認
 - app/todos/page.tsxの中で、条件分岐を書き込んだ。todos.length === 0の時は「登録されているTODOはない」と表示し、1件以上の時はTodoListを表示するように実装した。
 - 実装コード
 - 
import { connection } from "next/server";
import { getTodos } from "@/server/todos";
import { AddTodoForm } from "./components/AddTodoForm";
import { TodoList } from "./components/TodoList";

export default async function TodosPage() {
  await connection();
  const todos = await getTodos();
  return (
    <main>
      <h1>TODO</h1>
      <AddTodoForm />
      {todos.length === 0 ? (
        <p>登録されているTODOはない</p>
      ) : (
        <TodoList todos="{todos}" />
      )}
    </main>
  );
}