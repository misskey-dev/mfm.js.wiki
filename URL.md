## 形式
```
https://misskey.io/@ai
```

```
http://hoge.jp/abc
```

## ノード
```js
{
  type: 'url',
  props: {
    url: 'https://misskey.io/@ai'
  },
  children: [ ]
}
```

## 詳細
- インライン構文。
- URLには`[.,a-z0-9/:%#@$&?!~=+-]i`にマッチする文字を使用できる。
- URLには対になっている括弧を使用できる。対象: `(` `)` `[` `]`
- `.`や`,`は最後の文字としては使用できない。