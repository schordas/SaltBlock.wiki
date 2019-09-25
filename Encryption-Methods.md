## AES
`encryptAES(keyAlias: String, plainText: String)`:
* returns type `String`
* Takes an alias to your AES key and a single plain text string.
* Encrypts the single plain text string with the AES key stored under the passed alias and returns a cipher string.
***
`encryptAES(keyAlias: String, obj: Serializable)`:
* returns type `String`
* Takes an alias to your AES key and data pojo that implements `Serializable`.
* Encrypts the object with the AES key stored under the passed alias and returns a cipher string.
***
`encryptAES(keyAlias: String, plainTexts: List<String>)`:
* returns `List<String>`
* Takes an alias to your AES key and a list of plain text strings.
* Encrypts each string in the list with the AES key stored under the passed alias and returns a list of cipher strings. 
***
`encryptAES(keyAlias: String, file: File)`:
* returns `File`
* Takes an alias to your AES key and the file you want to encrypt.
* Encrypts the file (in place) with the AES key stored under the passed alias and returns the same file.

## RSA
`encryptRSA(plainText: String, publicKey: String)`:
* returns type `String`
* Takes a plain text string and a shared public key.
* Encrypts the plain text string with the shared public key and returns the cipher text. 
***
`encryptRSA(obj: Serializable, publicKeyString)`:
* returns type `String`
* Takes a data pojo that implements `Serializable` and a shared public key.
* Encrypts the object with the public key and returns a cipher string. 
***
`encryptRSA(plainTexts: List<String>, publicKey: String)`:
* returns `List<String>`
* Takes a list of plain text strings and a shared public key.
* Encrypts each plain text string in the list and returns a list of cipher strings.

## Shared File Encryption
`encryptSharedFile(publicKey: String, file: File)`:
* returns `Pair<String, File>`
* Takes a shared public key and a file.
* Encrypts the file in place using a one time use AES key, wraps that key with the passed RSA public key, returns the wrapped key and the file. 