# <template>
- `<select>`: プルダウンメニューを表す
- `<option>`: メニューの選択肢
- `&times;` : ✖️の記号を表す
- `<input>` : 入力フォーム
  - `type` : 入力フィールドがテキスト入力用であることを指定 

# <script>
- `computed()`: 計算プロパティを作成
- `...foo` : 配列やオブジェクトの要素を展開する構文
- `filter()`: 指定された条件に該当する要素を持つ新しい配列を作成
- `includes()`: 配列内に指定した要素が含まれているかどうかを確認
- `some` : 配列内の少なくとも一つの要素が条件を満たす場合に true を返す。すべての要素が条件を満たさない場合は false を返す。
- `onMounted()` : コンポーネントがマウントされた後に実行される処理
- `isVisible` : 表示/非表示を制御するためのプロパティ(true or false)
- `defineProps` : コンポーネントが親コンポーネントから受け取るデータ（props）を定義
  - `props` : 親コンポーネントから子コンポーネントにデータを渡すためのもの
- `defineEmits` : コンポーネントが親コンポーネントに対して発火するイベントを定義
  - `emit` : 子コンポーネントが親コンポーネントにイベントを発火するためのも
- `v-model` : v-onとv-bindをまとめたもの
  - `v-bind` : 属性を動的に設定。コンポーネントのプロパティを動的に設定
  - `v-on` : イベントによってイベントハンドラを実行させる
    - `イベント` : ユーザーによる一連の挙動(スクロールやクリックなど)
    - `イベントハンドラ` : イベントに対応して発動させる処理のこと（関数）
- `Set` : ①値が一意である(重複して持つことができない)。②列挙可能でない
  - `new Set(iterable)` : 数に配列を与えるとその配列の値をもったsetを作成
  - `set.add(value)` : 引数に値を渡して、設定(追加)する
  - `set.has(value)` : 引数に渡した値が存在すれば true, 存在しなければ false を返す
- `flatMap()`: .map() + .flat()した処理
```js
.map() : 各要素に対して処理を実行し、結果を新しい配列として返す。
const array1 = [1, 4, 9, 16];
const map1 = array1.map((x) => x * 2);
console.log(map1);　//出力結果 : [2, 8, 18, 32]

.flat() : ネストされた配列を平らにする
  - ネスト : 構造の内部に同じ構造が含まれる状態
const nestedArray = [1, [2, 3], [4, [5, 6]]];
const flattenedArray = nestedArray.flat();
console.log(flattenedArray); // [1, 2, 3, 4, [5, 6]]
```
- `Array.from()` : 配列に変更する
- `JSON.stringify()` : JavaScript のオブジェクトや値を JSON 文字列に変換
- `JSON.parse()` : 文字列を JSON として解析し、文字列によって記述されている JavaScript の値やオブジェクトを構築
- `localStorage.setItem('key', 'value1')` : ローカルストレージに保存する
- `localStorage.getItem('key')` : ローカルストレージから情報を取得する
```js
const favoriteArray = JSON.parse(localStorage.getItem('favorites') || '[]');
- || は論理 OR 演算子　（null または undefined などの「偽」の値を返す場合（つまり、キー 'favorites' がローカルストレージに存在しない場合）、右側の '[]' を返す）
```
- `slice()` : startからendまでの配列の範囲のアイテムを取り出す
- `Math.ceil()` : 引数として与えた数以上の最小の整数を返す
```
Math.ceil(10 / 8); // 結果は 2 (1ページは完全に埋まり、2ページ目に2個のアイテムがある)
```

# <style>
- `flex: 1 1 calc(25% - 10px);` : 親要素の２５％から10px引いたアイテム幅
  - `1` : flex-grow: 1;他のフレックスアイテムが存在しない場合や、他のアイテムよりも大きな空きスペースがある場合に、このアイテムがそれをすべて取り込むことを意味
  - `1` : flex-shrink: 1;空きスペースが発生した場合にこのアイテムを等分割して縮小することを示す。
- `object-fit: cover` : 画像の大きさを指定することで表示領域にうまくフィットさせる
- `calc()` : CSS のプロパティ値を指定する際に計算を行う
- `carsol` : マウスポインタがボタンの上にあるときの形状（カーソル）を指定
- `overflow: auto;` : コンテンツがボックスを超える場合にスクロールバーを表示する
- `input[type="text"]` : <input type="text"> 要素を指定

