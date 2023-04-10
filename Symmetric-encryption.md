Uluru crypto implements the [Chacha cipher](https://en.wikipedia.org/wiki/Salsa20#ChaCha_variant), which is a very secure symmetric stream cipher. In addition, during the encryption and decryption process, a 128bit [MAC](https://en.wikipedia.org/wiki/Message_authentication_code) is computed to verify the integrity of the message. This ensures the encrypted data was not mangled with in any way.  The whole process is symmetric so encryption and decryption are performed in the same way.  

Uluru also exposes safe simplified functions for encryption if you aren't comfortable with working with raw data and binary operations. You can simply pass in a message and a password:
```javascript
//you can encrypt complex javascript objects:
//just use JSON.stringify before encryption (and JSON.parse after decryption)
let plaintext = "very sensitive data", password = "my secret key"
let encrypted = Uluru.encrypt(plaintext, password)
try{
	let decrypted = Uluru.decrypt(encrypted, password)
} catch(error){
	//unable to decrypt (wrong password/incorrectly formatted ciphertext/modified ciphertext
}
```
Using the basic chacha class:
```typescript
//structure (pseudocode):
class ChaCha20 {
	constructor(
		key: ArrayBufferView, //typed array or a dataview of 32 bytes
		mac?: boolean, //do we compute the mac?
		nonce?: ArrayBufferView, //max 12 bytes, see the uluru random generation
		counter?: number = 0 //(32bit integer)
	)
	reset(): void //reverts all update() and finalize() calls
	counter: number //getter and setter for the counter
	getMac(): Uint8Array | false //returns the mac if this.domac == true
	verify(mac: ArrayBufferView): boolean //compares two MACs, returns true if equal
	update(data: string | ArrayBufferView): this //process data (string -> utf8)
	finalize(): Uint8Array //complete the process
}
```
```javascript
let encryptor = new Uluru.ChaCha20(key, !!domac, nonce) //init, leave counter = 0
encryptor.update(some_data).update(more_data) //... same as updating the data joined together
let encrypted = encryptor.finalize() //returns an encrypted data
let mac = encryptor.getMac() //add mac for message integrity verification

//if we init with the same parameters, the object can work as a encryptor and a decryptor
let decryptor = new Uluru.ChaCha20(key, !!domac, nonce) //or encryptor.reset()
let decrypted = decryptor.update(encrypted ).finalize() //decrypt
var ok = decryptor.verify(mac) //verify the integrity of the message
```