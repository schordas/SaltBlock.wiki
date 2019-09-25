## AES
`decryptAES(keyAlias: String, cipherText: String)`:
* returns type `String`
* Takes an alias to your AES key and a single cipher text string.
* Decrypts the single cipher text string with the AES key stored under the passed alias and returns a plain string.
***
`decryptAES(keyAlias: String, cipherTexts: List<String>)`:
* returns `List<String>`
* Takes an alias to your AES key and a list of cipher text strings.
* Decrypts each string in the list with the AES key stored under the passed alias and returns a list of plain text strings. 
***
`decryptAES(keyAlias: String, file: File)`:
* returns `File`
* Takes an alias to your AES key and the file you want to decrypt.
* Decrypts the file (in place) with the AES key stored under the passed alias and returns the same file decrypted.
***
`decryptToObjAES(keyAlias: String, cipherText: String)`:
* returns `Any` i.e. `Object`
* Takes an alias to your AES key and a cipher string representing an encrypted object.
* Decrypts the string with the AES key stored under the passed alias and returns the original decrypted object.

## RSA
`decryptRSA(keyAlias: String, cipherText: String)`:
* returns type `String`
* Takes an alias to a RSA key and a cipher text string.
* Decrypts the cipher text string with an RSA private key and returns a plain text string. 
***
`decryptRSA(keyAlias: String, cipherTexts: List<String>)`:
* returns `List<String>`
* Takes an alias to a RSA key and list of cipher text strings.
* Decrypts each cipher text string in the list and returns a list of plain text strings.
***
`decryptToObjRSA(keyAlias: String, cipherText: String)`:
* returns `Any` i.e. `Object`
* Takes an alias to a RSA key and a cipher string representing an encrypted object.
* Decrypts the string with an RSA private key and returns the original decrypted object. 

## Shared File Encryption
`decryptSharedFile(rsaKeyAlias: String, wrappedKey: String, file: File)`:
* returns `File`
* Takes an alias to a RSA key, a key wrapped by RSA, and an encrypted file.
* Decrypts the file in place using the AES key that was unwrapped by an RSA private key coinciding with the rsaKeyAlias string, returns that file. 