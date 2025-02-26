# Input Components

## Button
The button component is used to trigger an action or event when clicked.

```html
<Button
  label="Button"
  onClick={() => {}}
  primary
  size="medium"
/>
```

| Name            | Description                                                      | Default Value |
|-----------------|------------------------------------------------------------------|---------------|
| onClick         | Optional click handler: `() => void`                             | -             |
| primary         | Changes between default dark and light mode stylings: `boolean`  | `false`       |
| size            | Default size stylings: `union`                                   | `medium`      |
| label*          | Button contents: `string`                                        | -             |
| backgroundColor | What background color to use: `string`                           | -             |
| style           | Optional styles that override built-in css: `ReactCSSProperties` | -             |