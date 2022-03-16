## Node
Installation with [npm](https://npmjs.com) for [NodeJS](https://nodejs.org):
```bash
$ npm install uluru-crypto
```
You are all set to use uluru in your own project:
```javascript
//default import is an object like in the browser
import Uluru from "uluru-crypto"
//or only import specific features
import { Keccak800, ChaCha20 } from "uluru-crypto"
```
Type declarations are present as well, for all compiled files.
## Browser
Uluru can also be used in any modern browser. The package for browsers is compilled to UMD file using rollup.
```html
<!--The default is the minified browser file for convenience-->
<script src="https://unpkg.com/uluru-crypto"></script>
<!--The not-minified version-->
<script src="https://unpkg.com/uluru-crypto/dist/uluru-browser.js"></script>
<!--The ESM version-->
<script src="https://unpkg.com/uluru-crypto/dist/uluru-browser.mjs"></script>
<!--or using jsdelivr-->
<script src="https://cdn.jsdelivr.net/npm/uluru-crypto/dist/uluru-browser.js"></script>
<!--type definitions and source map files for browsers are also in the /dist folder-->
```
Also compatible with the AMD [requireJS](https://requirejs.org/):
```javascript
require("Uluru", Uluru => { /*...your code goes here...*/ })
```
## Custom compilation
If you wish to modify the source code `/src` or the compilation options `./tsconfig.json`:
```bash
#clone the repository
$ git clone https://github.com/Franatrtur/ulurujs
#compile typescript and bundle for browser
$ npm run build
#testing
$ npm run test
```