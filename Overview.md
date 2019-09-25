# The Goal
SaltBlock is designed to simplify data encryption for developers who do not want to take the time to create keys, manage keys, and implement the code for encryption and decryption. Its purpose is to inspire developers to make encrypting user data the standard. The idea is to reduce the amount of data that is being sold/analyzed as well as protect user data from subpoenas, hacks, and potentially surveillance. 

# Usage
SaltBlock was built with the idea that not EVERYTHING can realistically be encrypted. As a result, you can encrypt things at a granular level (a single string) all the way to entire data objects and files. How you use it is up to you. _**Note**_ some things in the following paragraphs may seem out of order. Not to worry, if you read the whole thing it will become clear as everything will be explained in time. You can also reference the **[Examples](https://github.com/schordas/SaltBlock/wiki/Examples)** for a quick start.

While it significantly simplifies implementation of encryption/decryption, it requires some knowledge of the topic. SaltBlock utilizes the **AES/GCM/NoPadding** and **RSA/ECB/PKCS1Padding** transformations. It is up to you to keep track of what data you encrypt with which algorithms (i.e. AES or RSA). See [Transformations](https://github.com/schordas/SaltBlock/wiki/Overview#transformations)

### AES
AES is a symmetric encryption, meaning it encrypts and decrypts data with a single private key that should not be shared. In the case of this library, the private key cannot be shared. It should only be used for encrypting data for one user to see. 

### RSA
RSA is an asymmetric encryption, meaning it leverages public and private keys. When you generate an RSA key, you generate a key pair yielding one private key and one public key. The public key stored by SaltBlock can be retrieved and shared with someone. When that someone wants to send me encrypted data, they encrypt the data with my public key. I then decrypt with my private key. SaltBlock's methods allude to this, but feel free to check the **[Examples](https://github.com/schordas/SaltBlock/wiki/Examples)** to be sure you are using it correctly. As implied, RSA is best used to encrypt data that you intend to share. _**Be Warned**_ in SaltBlock, RSA can encrypt no more than 245 bytes worth of data. If you want to encrypt more than this, you will have to break it up. Which brings us to the next point. 

SaltBlock does support shared file encryption. The way this works is by generating a one time AES key not using the Android KeyStore. That key is used to encrypt your file as AES is not limited by data size. That AES key is then wrapped using someone's public key. The wrapped key and file are returned and both must be shared in order for the recipient to ultimately decrypt the file. The recipient must then take the file and pass it to the appropriate method along with the alias to their RSA keys. The RSA private key will decrypt the wrapped AES key, that key will then decrypt the file. 

### Keys
SaltBlock leverages the Android KeyStore to generate and securely store your keys. On a base level, this means that in order to retrieve your keys you have the device on your body, your app has to be the one accessing the keys created in your app, and you need the correct alias to access your keys. In theory, the keys could be taken if the device was rooted, however, the purpose of this library is to secure data in transit or stored on the cloud, SaltBlock does not protect against your device being rooted. The only key that is not generated and stored using the key store is the one time key that is used to encrypt your shared files. That key is then wrapped with and RSA public key and shared. Otherwise that key is never stored on the device. Furthermore, the Android KeyStore cannot be used to generate that key because Android does not allow the bytes of a secret key stored in the keystore to be extracted.

### Key Alias
When encrypting/decrypting with SaltBlock, you will occasionally be required to pass a keyAlias. This tells the KeyStore what key to retrieve. Technically, SaltBlock allows you to create as many keys as you want, but you must have a different alias for each key. For additional security, we recommend that you do not hardcode your aliases in your app. **Be sure to keep track of which alias you are using for each encryption so that you use the correct alias to decrypt that data**. SaltBlock does not track this for you, if you encrypt using a key under one alias, it will only decrypt with the key information under that same alias. 

Although RSA still requires consistent aliasing, it works slightly differently in that it involves key sharing. When you send your public key to someone, you will first access it by passing an alias for your RSA key and send the key it returns. When you decrypt data that was encrypted with a public key, it must be decrypted with the private key that resides at the same alias used to retrieve the key in the first place. Here is a brief example:

1. Alice wants to share an encrypted string with Bob.

2. Bob retrieves their public key stored at alias `"bobsRSAAlias"` and sends that public key to Alice.

3. Alice encrypts the string with the received public key and sends the cipher to Bob.

4. Bob receives the cipher and must then decrypt with the private key stored at alias `"bobsRSAAlias"`.

5. If Bob had another rsa key, stored under alias `"bobsBackUpRSAAlias"`, Bob could not use the private key at this alias to decrypt data that Alice encrypted with the public key originally stored under `"rsaAliasOfBob"`. Trying to do so would yield an error and result in a failure to decrypt the cipher. 

Further explanation of this in practice can be found in **[Examples](https://github.com/schordas/SaltBlock/wiki/Examples)**. 

### Key Sharing
SaltBlock does not handle key sharing for you, you must do this on your own. However, SaltBlock does provide you with a way to retrieve your public key for RSA encryption as well as a way to access a wrapped key for shared file encryption. See **[Retrieving](https://github.com/schordas/SaltBlock/wiki/Examples#retrieving-public-keys)** and **[Shared File Encryption/Decryption](https://github.com/schordas/SaltBlock/wiki/Examples#shared-file-encryptiondecryption)**

### Transformations
As mentioned above, SaltBlock uses **AES/GCM/NoPadding** and **RSA/ECB/PKCS1Padding**. It is assumed that whatever keys you may be sharing between instances of your app utilize the same. SaltBlock has not yet been tested between iOS and Android, currently it assumes that all encryption in your app is being handled by SaltBlock. 