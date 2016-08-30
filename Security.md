This page will describe the security issues that OwnPass have to deal with.

**NOTE:** Research is currently happening on security issues.

## Master Password

Credentials will be stored on the OwnPass server, they will be stored encrtped with a master password that is only known by the user itself. We will not save this master password on the server so there is no way of decrypting the information.

## HTTP over SSL

Each connection to OwnPass should be secure. Therefor the application will not work on plain HTTP connections. One can request free SSL certificates via [Let's Encrypt](https://letsencrypt.org).

## Encrypted Connections

The OwnPass server application will have its own public- and private key. Each device that is able to connect with OwnPass will also have its own public- and private key. These keys will be used to communicate with the server. The server will use the public key of the device to encrypt communication and the device will use the public key of the server to communicate with the server.

This solves the problem where [man in the middle attacks](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) (which can even happen over HTTPS via SSL hijacking) still don't have the ability to sniff data.