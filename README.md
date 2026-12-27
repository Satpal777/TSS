# TSS

A utility-first CSS engine that scans the DOM for classes and generates matching styles.

## Build locally

Install dependencies with `npm install` and run `npm run build`. The build writes browser bundles, an ES module, and TypeScript declarations to `dist/`.

## Use the browser bundle

```html
<script defer src="./dist/tss.min.js"></script>
```

The runtime initializes when the document is ready. Use `TSS.refresh()` to rescan the page and `TSS.toggleDark()` to change the theme.

See the [TSS documentation](https://tss-docs.vercel.app/) for examples.
