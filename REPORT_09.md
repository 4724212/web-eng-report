# 第9回 Webエンジニアリング演習 レポート

## 学籍番号

4724212

## 氏名

櫨山　凱斗

## Stateの一覧と役割

`App` コンポーネントで、`useState` を使って次の2つのStateを用意した。

```tsx
const [todos, setTodos] = useState<Todo[]>(initialTodos);
const [title, setTitle] = useState<string>("");
```

| State | 型 | 保持する値 | 更新するタイミング |
| --- | --- | --- | --- |
| `todos` | `Todo[]` | 画面に表示するTODOの一覧。初期値は `data.ts` の3件 | フォーム送信で1件追加するとき、完了ボタンで完了状態を切り替えるとき |
| `title` | `string` | 入力欄に入力中の文字列。初期値は空文字 | 入力欄の `onChange` で1文字ずつ、追加後に空文字へ戻すとき |

`title` は入力欄の `value` に渡し、`onChange` で `setTitle(event.target.value)` を呼んでいる（制御された入力）。そのため、入力欄の表示と「入力中：」の文字は常に `title` の値と一致する。

TODOの件数は `todos` の長さから計算できるため、別のStateにはしていない。

## 完了ボタンから画面更新まで

Stateの持ち主は `App` である。完了状態を切り替える関数 `toggleTodo` も `App` に置き、Propsで子へ渡した。

```tsx
// App.tsx
const toggleTodo = (id: number) => {
  setTodos((current) =>
    current.map((todo) =>
      todo.id === id
        ? { ...todo, completed: !todo.completed }
        : todo,
    ),
  );
};

<TodoList todos={todos} onToggle={toggleTodo} />
```

```tsx
// TodoList.tsx（受け取った関数を各TodoItemへそのまま渡す）
<TodoItem key={todo.id} todo={todo} onToggle={onToggle} />

// TodoItem.tsx（クリック時にIDを付けて呼ぶ）
<button type="button" onClick={() => onToggle(todo.id)}>
  {todo.completed ? "未完了に戻す" : "完了にする"}
</button>
```

流れは次のとおりである。

1. 利用者が `TodoItem` の「完了にする」ボタンをクリックする
2. `onClick` に登録した関数が `onToggle(todo.id)` を呼ぶ。`onToggle` は `App` から `TodoList` を経由してPropsで受け取った `toggleTodo` そのものである
3. `toggleTodo` が `setTodos` に「IDが一致したTODOだけ `completed` を反転した新しい配列」を渡す。`map` とスプレッド構文で新しい配列・オブジェクトを作り、元の配列は直接変更しない
4. Reactが新しい `todos` で `App` を再レンダリングし、新しい配列がPropsとして `TodoList`・`TodoItem` へ渡る
5. `TodoItem` の表示が「(完了)」と「未完了に戻す」に変わる

子の `TodoItem` は受け取ったPropsを書き換えず、親の関数を呼ぶだけである。値も関数も親から子へPropsで渡し、Stateの更新は持ち主の `App` が行う。

## 空白入力を防ぐコードと確認結果

`handleSubmit` で、`preventDefault()` の後、`newTodo` を作る前に判定を置いた。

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
```

- `trim()` で前後の空白を取り除き、空文字になったら `return` して追加しない
- `newTodo` の `title` には、空白を取り除いた `normalizedTitle` を使う。`title` のままだと、判定は通っても前後の空白が残ったまま追加されてしまう
- 判定を `setTodos` の後に置くと、空白だけのTODOが追加された後で `return` することになり、追加を防げない。そのため判定は追加処理より前に置く

`pnpm run build` で型チェックとビルドが成功することを確認した。初期データ3件の状態から、次の順に操作して確認した。

| 入力・操作 | 期待する結果 | 確認結果 |
| --- | --- | --- |
| 空文字のまま送信 | 一覧の件数が変わらない | 3件のまま変わらなかった |
| 半角スペース3文字を送信 | 一覧の件数が変わらない | 3件のまま変わらなかった |
| 「 レポートを書く 」を送信 | 前後の空白を除いて1件追加する | 4件になり、「レポートを書く」（前後の空白なし）が追加された。入力欄は空になった |
| 「Reactを復習する」をEnterで送信 | 1件追加し、入力欄が空になる | 5件になり、入力欄が空になった |
| 追加したTODOの完了ボタン | 完了・未完了を切り替えられる | 「(未完了)」→「(完了)」に変わりボタンが「未完了に戻す」になった。もう一度押すと「(未完了)」に戻った |
