<h1 id="group-mention">グループメンション</h2>

**将来的に追加される予定の構文です。**

## 形式
```
@@Misskey開発者
```

## ノード
```js
{
  type: 'groupMention',
  props: {
    groupName: 'Misskey開発者'
  }
}
```

## 詳細
- インライン構文。
- グループ名はスペースや改行が現れるまで読み取る

