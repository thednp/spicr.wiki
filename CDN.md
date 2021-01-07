Find the latest Spicr version on [jsDelivr](https://www.jsdelivr.com/#!spicr).

Thanks to jsdelivr we have a CDN link, so drop these lines in your site `<head>` to load the CSS:

```html
<link type="text/css" href="https://cdn.jsdelivr.net/npm/spicr/dist/css/spicr.min.css" rel="stylesheet">
```

To load the script files, you have several options, for instance you can load the KUTE.js and Spicr before your ending `</body>` tag. Spicr latest releases come here and for KUTE.js here.

```html
<script src="https://cdn.jsdelivr.net/npm/kute.js/dist/kute.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/spicr/dist/js/spicr.min.js"></script>
```

Alternatively, you can include the standalone version:

```html
<script src="https://cdn.jsdelivr.net/npm/spicr/dist/js/spicr-standalone.min.js"></script>
```

For best performance you should link the script(s) in the `<body>`, but the script should still work fine in the `<head>` as well.