Uluru is flexible and manages to get cryptographically secure randomness from the [node crypto](https://nodejs.org/api/crypto.html#cryptorandomfillsyncbuffer-offset-size) or the [webcrypto](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues) APIs. If no crypto object is available, `Uluru.Random.secure` will be equal to `false` and `Math.random` will be used instead (this will never happen in modern browsers and versions of node).
```typescript
//structure (pseudocode):
class Random {
	static secure: boolean
	word(): number //get a random 32bit integer
	fill(arr: ArrayBufferView | Array): ArrayBufferView | Array
}
```
Usage:
```javascript
let rand = new Uluru.Random()
let randomInt32 = rand.word()
let randomBytes = rand.fill(new Uint8Array(69))
//0-1 like Math.random
let randomFraction = rand.word() / 0x100000000
```