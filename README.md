# Ordalie Sans Redline

A font that proofreads contracts. It highlights mistakes while you type, like an amount in words that doesn’t match its figures, or a date on the wrong weekday.

![Five lines of a contract with their mistakes highlighted by the font](docs/redline.png)

[See it on ordalie.com](https://ordalie.com/en/foundry/) · [Download the latest release](https://github.com/OrdalieTech/ordalie-sans-redline/releases/latest)

## How it works

The proofreading rules are inside the font file. They are ordinary OpenType substitutions (`calt`): when the letters on a line form a mistake the font knows, it swaps them for the same letters on a coloured background. There is no code to run and your text isn’t sent anywhere.

It takes 11,792 glyphs to draw 480 characters, and 1,514 lookups to decide which ones to use.

| Colour | What it marks | Example |
| --- | --- | --- |
| Red | A figure or a date that can’t be right | thirty (45) days |
| Blue | A wrong or repeated word, or a character you can’t see | principle place of business |
| Green | A reference that leads nowhere | clauses 7.3 to 7.1 |
| Yellow | A blank left to fill | Schedule ____ |

English, French, German and Spanish each have their own rules. Other languages share a common set.

## Use

**Word for Mac**: install the file in `fonts/`, select your text, open Format, Font, Advanced, and tick “Use contextual alternates”. Check the language of the text too, because the font applies the rules of that language.

**Web**: set the `lang` attribute, for the same reason.

```html
<p lang="en" class="contract">Payment is due within thirty (45) days.</p>
```

```css
@font-face {
  font-family: 'Ordalie Sans Redline';
  src: url('OrdalieSansRedline-Regular.woff2') format('woff2');
}
.contract {
  font-family: 'Ordalie Sans Redline';
}
```

Letter spacing turns the highlights off in browsers, so leave it at its default.

## Limits

- It reads one line at a time. A mistake that wraps onto the next line isn’t highlighted.
- It only knows the mistakes it was given, and it sometimes marks something that is correct. It doesn’t replace proofreading.
- It comes in one weight, Regular. For the other weights and the italics, use [Ordalie Sans](https://github.com/OrdalieTech/ordalie-sans).
- We haven’t tested it in Word for Windows.

If it misses a mistake or marks something correct, [open an issue](https://github.com/OrdalieTech/ordalie-sans-redline/issues) with the line of text.

## Credits and licence

Made at [Ordalie](https://ordalie.com/en/), where we build software for legal work. Drawn from [Aspekta](https://github.com/ivodolenc/aspekta) by Ivo Dolenc and [Inter](https://github.com/rsms/inter) by Rasmus Andersson.

Free for personal and commercial use, under the [SIL Open Font License 1.1](OFL.txt).
