[HMAC](https://en.wikipedia.org/wiki/HMAC) (keyed-hash message authentication code) provides a secure way to authenticate a message, using a shared key (and potentially a salt). The key is combined with the message in such a way that the resulting checksum verifies that the message has not been malformed or modified by an outside party. While the key remains secret, the checksum is sent along with the message. Uluru also provides a safe function for hmac-ing if you aren't comfortable with working with raw data and binary operations.
> Note: uluru encryption already has a secure MACing system built into it!  
> But using this HMAC is still useful when authenticating unencrypted data
```typescript
//structure (pseudocode):
class HMAC {
	constructor(key: ArrayBufferView, salt?: ArrayBufferView)
	update(data: string | ArrayBufferView): this
	finalize(outputbytes?: number): Uint8Array
}
```
Usage:
```javascript
//using the simplified function
let checksum = Uluru.hmac(send_message, "shared-secret-key") //sender
let verify_checksum = Uluru.hmac(received_message, "shared-secret-key") //receiver

//using the basic interface
let myHmac = new Uluru.HMAC(shared_secret_key, optional_salt)
myHmac.update(message_part1).update(message_part2) //...etc (chainable)
let hmac_checksum = myHmac.finalize(64)
//the optional salt can be for example a timestamp, to prevent replay attacks
```