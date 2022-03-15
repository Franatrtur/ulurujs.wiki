Uluru crypto implements the [Diffie-Hellman key exchange](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange), a well trusted method of key exchange. Note that this implementation has no protection for [MITM](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) attacks, but provides the basic building blocks for implementing a MITM-resistant system.
```typescript
//structure (pseudocode):
class DiffieHellman {
	constructor(ebits?: number) //ebits = exponent bitlength = 384
	send(): Uint8Array //send public part
	receive(data: any): void //receive other side's public part
	finalize(length?: number): Uint8Array //derive shared secret
}
```
Usage:
```javascript
let exchange = new Uluru.DiffieHellman()
let send_part = exchange.send()
exchange.receive(received_part)
let shared_secret = exchange.finalize(32)
```