Location: kabatm.rotmg.messaging.impl.GameServerConnectionConcrete

Functions used:
 - encryptConnection()

The game looks like it uses a RC4 Stream Cipher to encrypt its incoming and outgoing messages.

Base Key: 6a39570cc9de4ec71d64821894c79332b197f92ba85ed281a023
- Both the keys are substringed

Incoming Cipher Key: c79332b197f92ba85ed281a023

Outgoing Cipher Key: 6a39570cc9de4ec71d64821894

RANDOM1: 311f80691451c71b09a13a2a6e

RANDOM2: 72c5583cafb6818995cbd74b80

RSA Public Key: 

-----BEGIN PUBLIC KEY-----

MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQDCKFctVrhfF3m2Kes0FBL/JFeOcmNg9eJz8k/hQy1kadD+XFUpluRqa//Uxp2s9W2qE0EoUCu59ugcf/p7lGuL99UoSGmQEynkBvZct+/M40L0E0rZ4BVgzLOJmIbXMp0J4PnPcb6VLZvxazGcmSfjauC7F3yWYqUbZd/HCBtawwIDAQAB

-----END PUBLIC KEY-----

This is not confirmed however. I will be writing a basic proxy and checking later..