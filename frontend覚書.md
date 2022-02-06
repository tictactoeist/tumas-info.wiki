# frontend覚書
* ReactJS
  *  [propsの型Propsのイベントの型](https://qiita.com/Takepepe/items/f1ba99a7ca7e66290f24)
```ts
type Props = {
  onClick: (event: any) => void
  onChange: (event: any) => void
  onkeypress: (event: any) => void
  onBlur: (event: any) => void
  onFocus: (event: any) => void
  onSubmit: (event: any) => void
  onClickDiv: (event: any) => void
}
```
  * In MUI v5, you can use Stack to display a list of thingies in vertical or horizontal direction. It uses flexbox under the hood so the direction prop is mapped to the good old flex-direction in CSS:
```html
<Stack direction="row" spacing={2}>
  <Item>Item 1</Item>
  <Item>Item 2</Item>
  <Item>Item 3</Item>
</Stack>
```
```html
<List component={Stack} direction="row">
```
  * Typescriptの型
    * [Fast APIでTodoリストをつくってみた](https://zenn.dev/naoya_kuma/articles/788e83666a4034)
    * [型をご安全に](https://qiita.com/kamenaris/items/8393c08dde3584d5e6ba)
  * State関連
    * [Using the State Hook](https://reactjs.org/docs/hooks-state.html)
* プロトタイピング
  * [Storybook](https://tech.stmn.co.jp/entry/2021/05/17/155842)
  * [Storybookの型が合わない](https://teratail.com/questions/332028)
  * [storybookを理解する](https://zenn.dev/kyo9bo/articles/bd37f814b33909)
* Axios
  * [リクエストとレスポンスに型をつける](https://zenn.dev/mkt_engr/articles/axios-req-res-typescript)