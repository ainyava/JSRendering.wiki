# Generate HTML from Bundles

## 1. Unbundle webpack (prettify?)
- [1egoman/debundle](https://github.com/1egoman/debundle) (No longer maintained)
- [sebdeckers/unbundle](https://gitlab.com/sebdeckers/unbundle) (does not work)
- [paazmaya/shuji](https://github.com/paazmaya/shuji) (only works when having `sourcemap` files)
  
[SPA source code recovery by un-Webpacking source maps](https://medium.com/@rarecoil/spa-source-code-recovery-by-un-webpacking-source-maps-ef830fc2351d)

[Unbundle a webpack bundle.js with the SourceMap](https://stackoverflow.com/questions/46590905/unbundle-a-webpack-bundle-js-with-the-sourcemap)

[webpack - How to extract bundle to respective components](https://stackoverflow.com/questions/44276097/webpack-how-to-extract-bundle-to-respective-components)

[Is there any way to convert webpack bundled js file into source code ts?](https://stackoverflow.com/questions/45880191/is-there-any-way-to-convert-webpack-bundled-js-file-into-source-code-ts)

[Convert webpacked Bundle with map files to original source code (Typescript)](https://stackoverflow.com/questions/52416882/convert-webpacked-bundle-with-map-files-to-original-source-code-typescript)

[Reverse Engineer packed JavaScript like a Pro - Using the 'Matching Bracket Method'](https://www.youtube.com/watch?v=cs7EQdWO5o0)


## Why we cant decompile bundle right away? (prettify)

If the bundle is uglified (which it usually is for production builds), you won't be able to get anything usable out of the bundle. When webpack is done bundling for production you are left with a bunch of unreadable code and there is no way to unbundle it (**that is the whole point of webpack).**
If however the bundle is not uglified, you could manually extract some modules by looking for a delimiter in the bundle which looks like `/* 3 */` (numbers go on and on, they represent the module index). You could get lucky if the bundle is not very big.
Still, I wouldn't go that way, better try to contact the author of the bundle to give you access to the original source code (if possible).

## having sourcemap files:
So for now the only solution seems to working is using `sourcemap` files to regenerate the code which in production we don’t have access to it.

## Extract modules manually
another posible scenario is just extract some modules from the bundle and try to render them.

since webpack bundles components to some objects and uglified code extracting the modules just give some objects and not real components and rendering them just return `null` and nothing useful.

---

## 2. babel-reverse (es5 → es6) (lebab)
- [lebab/lebab](https://github.com/lebab/lebab)
## 3. extract react components
## 4. renderToString (react-dom)
