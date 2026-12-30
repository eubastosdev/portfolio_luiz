[Português](README.md) · **English**

# Portfolio · eubastosdev

My personal portfolio, in Portuguese and English, built with plain HTML, CSS and JavaScript. No framework, build step or dependencies.

**Live:** [portfolioluiz-bice.vercel.app](https://portfolioluiz-bice.vercel.app)

## Highlights

- **Two languages:** the PT/EN button switches the text instantly, and the choice is saved in the browser
- **Responsive:** the layout adapts to phones, tablets and desktops
- **Accessible:** skip-to-content link, language marked on each passage, and support for `prefers-reduced-motion`
- **Quick contact:** buttons that copy the contact details

## Getting started

Open `index.html` in your browser or serve the folder:

```bash
git clone https://github.com/eubastosdev/portfolio_luiz.git
cd portfolio_luiz
npx serve .
```

## Project structure

```text
index.html       Structure and content in both languages
css/style.css    Styles; colors and typography live in :root
js/main.js       Language switch and copy buttons
```

## Editing the content

Each text appears twice, once per language. When you change one, change the other:

```html
<span class="pt" lang="pt-BR">Texto em português</span>
<span class="en" lang="en">Text in English</span>
```

The CSS shows only the language set in the `data-lang` attribute of the `<html>` tag.

## Deploying

It is a static site. On Vercel, just import the repository; no configuration is needed. On GitHub Pages, use **Settings → Pages**, branch `main`, folder `/ (root)`.

## Author

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
