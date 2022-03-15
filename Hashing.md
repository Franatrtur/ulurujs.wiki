Uluru crypto implements the [Keccak algorithm](https://keccak.team/) (the winner of the [SHA3](https://en.wikipedia.org/wiki/SHA-3) contest) in the variant Keccak800. This version, using 32bit words so that it works fast in javascript, is very secure. (s = 800, r = 512, c = 288).  

Uluru also exposes a safe simplified function for hashing if you aren't comfortable with working with raw data and binary operations. You can simply pass in a string and get a string of the hash back:
```javascript
let text = "some string i wana hash 🎃"
let checksum = Uluru.hash(text) //"428b796558599e4718e91f...
```
Using the basic keccak class:
```typescript
//structure (pseudocode):
class Keccak800 {
	constructor() //no arguments needed
	reset(): void //reverts all update() and finalize() calls
	update(data: string | ArrayBufferView): this //process data
	//default outputbytes = 32, can be any positive integer
	finalize(outputbytes?: number = 32): Uint8Array
}
```
Example usage:
```javascript
let hasher = new Uluru.Keccak800() //init the hash process
hasher.update(some_data).update(more_data) //process data
let checksum = hasher.finalize(64) //get some amount of bytes of the hash
```