Used with [[asymmetric encryption]] to verify the sender and that message has not been tampered with.

#### Encryption
1. A digest is created from message using a [[hashing algorithm]] or [[checksum]] algorithm
2. The digest is encrypted with the sender's [[private key]] and can be decrypted with the sender's [[public key]]
3. The encrypted digest is attached to the message
4. The entire message is encrypted with the recipient's [[public key]]

#### Decryption
1. The message is decrypted with the recipient's [[private key]]
2. This gives the decrypted message and the encrypted digest
3. The digest can then be decrypted with the sender's [[public key]]
	Which verifies that the message was sent by the sender as they have the [[private key]] used to encrypt the message
4. The same [[hashing algorithm]] or [[checksum]] algorithm is then applied to the contents of the message and checked against the decrypted digest