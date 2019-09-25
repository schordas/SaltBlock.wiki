# AES
### AES String Encryption/Decryption
This example takes a plain text string, returns a cipher string, and finally decrypts that string back to plain text with AES.
```java
private final String myAESAlias = "_UNIQUE_AES_ALIAS_"
...
SaltBlock saltBlock = new SaltBlock();
String cipherText = saltBlock.encryptAES(myAESAlias, "Plain text String");
String plainText = saltBlock.decrypt(myAESAlias, cipherText);
```

### AES List<String> Encryption/Decryption
This example takes a list of plain text strings, returns a list of ciphers strings, and finally decrypts that back into a list of plain text strings.
```java
private final String myAESAlias = "_UNIQUE_AES_ALIAS_"
...
List<String> pTs = new ArrayList<>();
pTs.add("First pt");
pTs.add("Second pt");
SaltBlock saltBlock = new SaltBlock();
List<String> cTs = saltBlock.encryptAES(myAESAlias, pTs);
List<String> decryptedTexts = saltBlock.decrypt(myAESAlias, cTs);
```
### AES Serializable Object Encryption/Decryption
This example takes an object that implements serializable, encrypts it to a cipher string, and decrypts that cipher string back into the data object. 
```java
public class User implements Serializable {
    public String id;
    public String name;
    public String creditCardNumber;

    public User(String id, String name, String creditCardNumber) {
        this.id = id;
        this.name = name;
        this.creditCardNumber = creditCardNumber;
    }
}

...

private final String myAESAlias = "_UNIQUE_AES_ALIAS_"

...

User user = new User("uID12", "Tom Bombadil", "1234");
SaltBlock saltBlock = new SaltBlock();
String cipherObj = saltBlock.encryptAES(myAESAlias, user);
Object decryptedObj = saltBlock.decryptToObj(myAESAlias, cipherObj);

User decUser = (User) decryptedObj; // Cast back if necessary.
```
### AES File Encryption/Decryption
This uses AES to encrypt and decrypt a file. Technically this happens in place, but it also returns the file. 
```java
private final String myAESAlias = "_UNIQUE_AES_ALIAS_"

...

File directory = getFilesDir();
File file = new File(directory, filename);

SaltBlock saltBlock = new SaltBlock();
saltBlock.encryptAES(myAESAlias, file);
saltBlock.decrypt(myAESAlias, file);
```

# RSA
While AES has four specified encryption methods, RSA has only three. SaltBlock doesn't bother to encrypt files with RSA because we assume that files will exceed RSA's byte size limitations. Outside of that, implementing RSA only differs (in terms of utilizing SaltBlock) in that you do not pass an alias to encrypt. Rather, you pass a public key that someone has (in theory) shared with you. Therefore, the examples of encrypting/decrypting the different data types will not be as in depth for RSA and will instead focus on other uses. 
### Retrieving public keys
SaltBlock expects that you will be sharing public keys. To retrieve your public key as a string for sharing, do the following:
```java
private final String myRSAAlias = "_UNIQUE_RSA_ALIAS_";

...

SaltBlock saltBlock = new SaltBlock();
String publicKey = saltBlock.getPublicKey(myRSAAlias);
```
### RSA Encryption
When encrypting with RSA, SaltBlock expects that you have received a public key from elsewhere and that you will be encrypting with that. 
```java
String publicKey = /* some method of retrieving a key, defined by your app */;

...

SaltBlock saltBlock = new SaltBlock();
saltBlock.encryptRSA(publicKey, /*data to encrypt*/);
```
### RSA Decryption
When decrypting, SaltBlock assumes you will be passing data that someone else has encrypted using your public key. **Note** that the alias you pass when decrypting must be the same alias you used when sharing the public key. 
```java
private final String myRSAAlias = "_UNIQUE_RSA_ALIAS_";

...

String cipherData = /* some method of retrieving the data someone else has encrypted using your public key, defined by your app */;

...

SaltBlock saltBlock = new SaltBlock();
// This alias has to be the same alias used when your public key was retrieved and sent. 
String plainText = saltBlock.decryptRSA(myRSAAlias, cipherData);
```

# Shared File Encryption/Decryption
### Encryption
File encryption in SaltBlock assumes that the file you will be encrypting will be too large for RSA. Therefore, in the background it creates an AES key for one-time use to encrypt the file contents. That key is then wrapped using a public key you received from someone else. Then you are returned the wrapped AES key and the file. You send both to the recipient. 
```java
String publicKey = /* some method of retrieving a key, defined by your app */;

...

File directory = getFilesDir();
File file = new File(directory, filename);

SaltBlock saltBlock = new SaltBlock();
Pair<String, File> result = saltBlock.encryptSharedFile(publicKey, file);
// Share result.a and result.b 
```
### Decryption
When decrypting, you are required to pass an alias. This alias, again, should be the same one used to retrieve your public key when you shared it in the first place. It also requires the wrapped key and the file contents received. 
```java
private final String myRSAAlias = "_UNIQUE_RSA_ALIAS_";

...

String wrappedKey = /* Wrapped key string retrieved, defined by your app*/;
File file = /* file retrieved, defined by your app */;

...

SaltBlock saltBlock = new SaltBlock();
File file = saltBlock.decryptSharedFile(myRSAAlias, wrappedKey, file);
```

# Testing RSA
Since RSA requires encrypting with a public key and decrypting with the corresponding private key, you can test this by retrieving your public key, passing it into an encryption function, then decrypting using the alias to retrieve your public key.
```java
private final String myRSAAlias = "_UNIQUE_RSA_ALIAS_";
SaltBlock saltBlock = new SaltBlock();
String publicKey = saltBlock.getPublicKey(myRSAAlias);
result = saltBlock.encryptRSA(publicKey, /* data to encrypt */);
saltBlock.decryptRSA(myRSAAlias, result);
```
