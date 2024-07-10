### grid-column-start : グリッド列内のグリッドアイテムの先頭位置を指定
```
grid-column-start: 3;
```

### grid-column-end : グリッド列内のグリッドアイテムの末尾位置を指定
```
grid-column-end : : span 3;
```

### grid-column : 一括指定プロパティで、グリッドアイテムの寸法とグリッド列内での位置を指定
```
grid-column: 1 / 3;
```

### grid-row-start: グリッド行の中におけるグリッドアイテムの先頭の位置を指定
```
grid-row-start: 3;
```

### grid-row: 一括指定プロパティで、グリッド行の中におけるグリッドアイテムの寸法と位置を指定
```
grid-row: 2 / -1;
```

### grid-area : 一括指定プロパティで、グリッドアイテムの寸法とグリッド内での位置を指定
```
grid-area: 2 / 1 / 2 / 4;
```

### fr : 親要素から見た子要素の大きさを割合で指定

### grid-template-columns : グリッド列の線名とトラックのサイズ変更機能を定義
```
grid-template-columns: 1fr 60px;
```

### repeat() : 繰り返しを表す
```
grid-template-columns: repeat(2, 60px);
```

### grid-template-rows : グリッド行の線名とトラックのサイズ変更機能を定義
```
grid-template-rows: 40px 4em 40px;
```

### grid-template : 一括指定プロパティとしてグリッド列、グリッド行、グリッド領域を定義
```
grid-template: 1fr 50px / 20% 1fr;
```
