The implemented key derivation function is based on [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2). It allows seeded extraction of a secret of any length in many rounds to slow down the process.
```typescript
//structure (pseudocode):
class PBKDF {
	constructor(outputbytes?: number = 32, iterations?: number = 1000)
	compute(password: ArrayBufferView | string, salt?: ArrayBufferView): Uint8Array
}
```
Usage:
```javascript
let kdf = new Uluru.PBKDF(64, 1500)
let derived_key = kdf.compute("some password", saltbytes)
```