# 第9回 Webエンジニアリング演習 レポート

## 学籍番号
4724107

## Stateの一覧と役割
- `todos`
  - 画面に表示するTODOの一覧（配列）を保持する。初期値は `data.ts` の初期データで、TODOの追加や完了状態の切り替えによって更新される。
- `title`
  - 入力欄に入力中のTODOタイトルの文字列を保持する。初期値は空文字 `""` で、文字を入力するたびに更新され、追加後は空文字に戻る。

## 完了ボタンから画面更新まで
1. Stateの持ち主である親コンポーネントの `App` が、TODO配列（`todos`）と完了状態を切り替える関数（`toggleTodo`）を持つ。
2. `App` から子の `TodoList` へ、さらに孫の `TodoItem` へ、`todos` の値と `toggleTodo` 関数（Props名：`onToggle`）を渡す。
3. 孫の `TodoItem` で完了ボタンがクリックされると、Propsで受け取った `onToggle(todo.id)` が呼ばれ、親の `toggleTodo` が実行される。
4. `toggleTodo` が `setTodos` を呼んで、該当IDの `completed` を反転させた新しい配列にStateを更新する。
5. Stateが更新されるとReactが再レンダリングを行い、新しい値をもとに画面の完了表示とボタンの文字が更新される。

## 空白入力を防ぐコードと確認結果

### 実装したコード（`src/App.tsx` の `handleSubmit`）
```tsx
function handleSubmit(event: SubmitEvent<HTMLFormElement>) {
  event.preventDefault();

  const normalizedTitle: string = title.trim();
  if (normalizedTitle === "") {
    return;
  }

  const newTodo: Todo = {
    id: Date.now(),
    title: normalizedTitle,
    completed: false,
  };
  setTodos((current) => [...current, newTodo]);
  setTitle("");
}