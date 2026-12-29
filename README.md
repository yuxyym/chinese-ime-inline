# Chinese Input Method Editor (IME) Inline

This is a JavaScript library for building Chinese keyboard input capabilities to textareas and text inputs.

It is a modern fork of [Herman Schaaf's Chinese IME](https://github.com/hermanschaaf/chinese-ime). It differs in that:

- It replaces jQuery with plain JavaScript
- Shows pinyin inline in the field
- Fetches traditional characters directly rather than converting them locally (check the original repo to see how it was done before)
- Adds Cantonese input via jyutping

## Usage

### Setup

```html
<!-- fetch the styles for the ime ~ replace with your own if you want -->
<link rel="stylesheet" href="/path/to/ime.css">

<!-- make a textarea WITH the class "chinese" -->
<textarea class="chinese"></textarea>

<!-- fetch the ime script -->
<script src="/path/to/ime.js"></script>

<!-- setup the textarea -->
<script>chineseInput('textarea.chinese');</script>
```

### Options

```js
chineseInput('textarea.chinese', {
  active: true,           // start with phonetic typing on
  allowHide: true,        // show the on/off checkbox
  input: {
    initial: 'simplified', // or 'traditional' or 'cantonese'
    allowChange: true      // show the traditional checkbox
  }
});
```

## How it works

It sends the pinyin that is typed to `https://inputtools.google.com/request?ie=utf-8&oe=utf-8&app=demopage`. Replies are cached until the page is reloaded, which increases efficiency and reduces calls (like the original!).

Chinese IME Inline requires an internet connection.

## License

This project is licensed under the GNU Lesser General Public License v3.0 (LGPL-3.0).

You are free to use, modify, and distribute this software in accordance with its licence terms.

See [LICENSE](./LICENSE) for the full licence text.
