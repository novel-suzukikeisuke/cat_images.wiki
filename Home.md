# <template>
- `<select>`: プルダウンメニューを表す
- `<option>`: メニューの選択肢

# <script>
- `computed()`: 計算プロパティを作成
- `return [...new Set()];`: 重複した要素を除外した新たな配列を返す
- `filter()`: 指定された条件に該当する要素を持つ新しい配列を作成
- `includes()`: 配列内に指定した要素が含まれているかどうかを確認
- `flatMap()`: 配列をフラットに結合する

```js
catImages.value
[
  { _id: '1', tags: ['cute', 'small'] },
  { _id: '2', tags: ['funny', 'playful'] },
  { _id: '3', tags: ['sleepy', 'cute'] }
]

// catImage.tagsをフラットな配列に変換
['cute', 'small', 'funny', 'playful', 'sleepy', 'cute']
