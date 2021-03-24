Last February we added AES256 encryption to our CDP. We use a forked version of the [ArduinoLibs Crypto](https://github.com/rweather/arduinolibs/blob/master/libraries/Crypto/Crypto.h)Library. 

We encrypt the message on the Mamaduck or Ducklink and Decrypt the package on the PapaDuck. In the Examples folder there is a [Decrypt PapaDuck Example](https://github.com/Call-for-Code/ClusterDuck-Protocol/blob/master/examples/8.Encryption/DecryptionPapaDuck/DecryptionPapaDuck.ino)

## How to use Encryption

To encrypt and decrypt a message you will need an encryption key. We set this key manual inside the INO files. 
here is an example: 

