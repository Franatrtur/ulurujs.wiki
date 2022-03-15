Uluru crypto implements the [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) algorithm, a safe algorithm standing strong after decades of cryptanalysis. The implementation relies on the javascript native [BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) type. RSA can be used for key exchanges, digital signatures and certificates.
Following basic classes are exposed as interface with RSA functionalities:
```typescript
//structure (pseudocode):
class RSAKey {
	static fromBufferViews(
		bufferview1: ArrayBufferView,
		bufferview2:  ArrayBufferView
	): RSAKey
	static fromString(str: string): RSAKey
	constructor(exponent: bigint | number, mod: bigint | number)
	toString(): string
	encrypt(data: ArrayBufferView | string): Uint8Array
	decrypt(data: ArrayBufferView): Uint8Array
	sign(data: ArrayBufferView | string): Uint8Array //signature
	verify(data: ArrayBufferView | string, signature: ArrayBufferView): boolean
}

class RSAKeyPair {
	static publicprefix, privateprefix: string[] //the string formatting
	static fromString(str: string): RSAKeyPair
	static generate(bitlength: number = 3072): RSAKeyPair
	constructor(publickey: RSAKey, privatekey: RSAKey)
	public, private: RSAKey
	toString(): string
}

//Optimal assymetric encryption padding, used by default
class OAEP {
	constructor(){} //no arguments needed
	pad(data: any, len?: number = 128): Uint8Array
	unpad(data: an): Uint8Array
}
```
### Generating an RSA keypair
To grenerate a pair of public and private key use the `Uluru.RSAKeyPair.generate` method. The recommended bitlength is 2048-4096, default is 3072 bits. The process of generating a keypair might take over a second depending on the size.  
Uluru also provides a simplified function that returns the stringified keypair of a safe bitlength.
```javascript
//using the simplified function
let keypairstring = Uluru.rsaGenerate()
//the stringified keys are separated by "!"
let [publickeystr, privatekeystr] = keypairstring.split("!")

// using the basic class interface
let keypair = Uluru.RSAKeyPair.generate(2560) //the bitlength can be specified
```
### RSA encryption and decryption
RSA encryption is generally slow and not suitable for encrypting large messages, Thererefore, it is usually only used for agreeing on a key for faster [symmetric encryption](#symmetric-encryption).
Uluru also provides simplified functions for safe RSA encryption and decryption. Just pass in the plaintext/ciphertext and the string of the public/private key to encrypt/decrypt.
```javascript
//using the simplified functions
let ciphertext = Uluru.rsaEncrypt("some message :)", publickeystr)
let plaintext = Uluru.rsaDecrypt(ciphertext, privatekeystr)

//using the basic interface
/*note the public key will have to be received first*/
let ciphertextdata = keypair.public.encrypt(some_data)
let plaintextdata = keypair.private.decrypt(ciphertextdata)
```
### RSA signatures
Hashes of a message created with a private key can only be decrypted using the corresponding public key. This enables not only integrity verification, but identity verification as well.  
Uluru also provides safe functions for digital signatures if you aren't comfortable with working with raw data and binary operations.
```javascript
//using the simplified functions
let messageToSign = "some message that needs authentication"
let signaturestr = Uluru.rsaSign(messageToSign, privatekeystr)
var ok = Uluru.rsaVerify(messageToSign, signaturestr, publickeystr)

//using the basic interface
let signature = keypair.private.sign(some_data)
var ok = keypair.public.verify(some_data, signature)
```