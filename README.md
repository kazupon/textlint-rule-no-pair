# textlint-rule-no-pair

textlint rule for no pair

## 📖 Rule Details

This rule checks whether the disallowed brackets are present in the sentences.

## 🍭 Example

For example, if full-width parenthesis and lenticular brackets are not allowed, the following are NG and OK:

### ❌ NG

```
They are coming to our house after work（around six o'clock）.

【重要】これは(秘密)です。
```

### ✅ OK

```
They are coming to our house after work (around six o'clock).

[重要] これは(秘密)です。
```

## 💿 Installlation

Install with [npm](https://www.npmjs.com/):

```sh
npm install textlint-rule-no-pair
```

## 🚀 Usages

### Configure `.textlintrc`

All pairs are allowed by default. Set a [built-in option](#-support-built-in-pairs) to `true` to disallow that pair. This `.textlintrc.json` flags `（...）` and `【...】`.

```json
{
  "rules": {
    "no-pair": {
      "disallowFullWidthParenthesis": true,
      "disallowLenticularBrackets": true
    }
  }
}
```

The same options work in YAML and JavaScript. You can combine them with `disallowPairs`. An explicit pair keeps its name when its opening and closing characters match a built-in pair.

In `.textlintrc.js` you can also use the pair objects directly.

```js
const { FullWidthParenthesis, LenticularBrackets } =
  require('textlint-rule-no-pair').default.pairs

module.exports = {
  rules: {
    'no-pair': {
      disallowPairs: [FullWidthParenthesis, LenticularBrackets]
    }
  }
}
```

### Custom disallow pairs

If you would like to use other pairs, you can put the pairs scheme.

You must define the pair scheme, which is an object with following the properties:

- `name`: the name of the bracket
- `start`: the opening pair character
- `end`: the closing pair character

See the [`Pair` interface](./src/pairs.ts).

```js
module.exports = {
  rules: {
    'no-pair': {
      disallowPairs: [
        {
          name: 'Double Angle Quotation Mark',
          start: '«',
          end: '»'
        }
      ]
    }
  }
}
```

## 🔨 Support Built-in Pairs

| Option                                    | Opening | Closing |
| ----------------------------------------- | ------- | ------- |
| `disallowParenthesis`                     | `(`     | `)`     |
| `disallowSquareBrackets`                  | `[`     | `]`     |
| `disallowCurlyBrackets`                   | `{`     | `}`     |
| `disallowFullWidthParenthesis`            | `（`    | `）`    |
| `disallowFullWidthSquareBrackets`         | `［`    | `］`    |
| `disallowFullWidthCurlyBrackets`          | `｛`    | `｝`    |
| `disallowCornerBrackets`                  | `「`    | `」`    |
| `disallowWhiteCornerBrackets`             | `『`    | `』`    |
| `disallowLessAndGreaterThanAngleBrackets` | `<`     | `>`     |
| `disallowLenticularBrackets`              | `【`    | `】`    |
| `disallowWhiteLenticularBrackets`         | `〖`    | `〗`    |
| `disallowWhiteSquareBrackets`             | `〚`    | `〛`    |

If you would like to use these built-in pairs and custom pairs, you can use spread syntax (`...`) as follows:

```js
const { defaultPairs } = require('textlint-rule-no-pair').default

module.exports = {
  rules: {
    'no-pair': {
      disallowPairs: [
        {
          name: 'Double Angle Quotation Mark',
          start: '«',
          end: '»'
        },
        ...defaultPairs
      ]
    }
  }
}
```

## 🙌 Contributing guidelines

If you are interested in contributing to `textlint-rule-no-pair`, I highly recommend checking out [the contributing guidelines](/CONTRIBUTING.md) here. You'll find all the relevant information such as [how to make a PR](/CONTRIBUTING.md#pull-request-guidelines), [how to setup development](/CONTRIBUTING.md#development-setup)) etc., there.

## ©️ License

MIT ©️ 2024 [kazupon](https://github.com/kazupon)
