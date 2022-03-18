Uluru crypto implements the following text encodings, working in all environments:
 - [ASCII](https://en.wikipedia.org/wiki/ASCII) or rather [Latin1](https://cs.wikipedia.org/wiki/ISO_8859-1)
 - [UTF-8](https://en.wikipedia.org/wiki/UTF-8)
 - [Hex](https://en.wikipedia.org/wiki/Hexadecimal) (hexadecimal digit encoding - base16)
 - [Base-64](https://en.wikipedia.org/wiki/Base64)  

Uluru uses fast native functions. If they are not present, a polyfill will be used instead (under the hood).
```typescript
//pseudo typescript code
interface encoding {
	encode: (str: string) => Uint8Array,
	decode: (bytes: ArrayBufferView) => string
}
class Ascii, Utf8, Hex, Base64 implements encoding 
```
Example usages:
```javascript
const utf8 = new Uluru.Utf8() //init an encoder
let binaryData = utf8.encode("a unicode string 🤩Ξ↝") //returns a uint8array
let stringAgain = utf8.decode(binaryData) //returns "a unicode string 🤩Ξ↝"
//or create an anonoymous encoder
stringAgain = new Uluru.Hex().decode(binaryData) //returns a hex string "612075...
```