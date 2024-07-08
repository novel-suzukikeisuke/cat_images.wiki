# <template>
- `<select>`: プルダウンメニューを表す
- `<option>`: メニューの選択肢

# <script>
- `computed()`: 計算プロパティを作成
- `return [...new Set()];`: 重複した要素を除外した新たな配列を返す
- `filter()`: 指定された条件に該当する要素を持つ新しい配列を作成
- `includes()`: 配列内に指定した要素が含まれているかどうかを確認
- `onMounted()` : コンポーネントがマウントされた後に実行される処理
- `v-model` : v-onとv-bindをまとめたもの
  - `v-bind` : 属性を動的に設定。コンポーネントのプロパティを動的に設定
  - `v-on` : イベントによってイベントハンドラを実行させる
    - `イベント` : ユーザーによる一連の挙動(スクロールやクリックなど)
    - `イベントハンドラ` : イベントに対応して発動させる処理のこと（関数）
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

# <style>
- `object-fit: cover` : 画像の大きさを指定することで表示領域にうまくフィットさせる


