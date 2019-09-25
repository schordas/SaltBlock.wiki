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