Location: kabatm.rotmg.messaging.impl.GameServerConnectionConcrete

Functions used:
 - encryptConnection()

The game looks like it uses a RC4 Stream Cipher to encrypt its incoming and outgoing messages.

Base Key: 6a39570cc9de4ec71d64821894c79332b197f92ba85ed281a023
- Both the keys are substringed

Incoming Cipher Key: c79332b197f92ba85ed281a023

Outgoing Cipher Key: 6a39570cc9de4ec71d64821894

This is not confirmed however. I will be writing a basic proxy and checking later..