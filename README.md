# @kmamal/image

`HTMLImageElement`, `ImageBitmap` and `createImageBitmap` for Node.js.
Uses [`sharp`](https://github.com/lovell/sharp) for decoding.

Supported formats are the ones that `sharp` reads: JPEG, PNG, WebP, AVIF, GIF, TIFF and SVG.
Animated GIF and WebP images decode to their first frame.

## Example

```js
const { Image, createImageBitmap } = require('@kmamal/image')

const image = new Image()
image.src = 'texture.png'
await image.decode()
console.log(image.naturalWidth, image.naturalHeight, image.data.length)

const bitmap = await createImageBitmap(image, { imageOrientation: 'flipY', premultiplyAlpha: 'premultiply' })
```

## Documentation

The full [API Reference](https://github.com/kmamal/image/tree/master/docs/api-reference.md) documents every function.
