## Usage Guide

Welcome to the `pySafeVault` Usage Guide. 

Here you will find step-by-step instructions on how to use the tool.

---

## Encrypting Data:

**1. Navigate to the root directory of the `pySafeVault` project:**

```bash
cd path_to_your_directory/pySafeVault
```

**2. Run the main script:**

```bash
python main.py
```

**3. Choose the Encryption Option:**

When prompted `Would you like to (e)ncrypt or (d)ecrypt?`, type `e` and press Enter.

**4. Select the File or Folder:**

Input the path of the folder or file you want to encrypt.

**5. Define Output Filename:**

Enter the name of the encrypted output file, e.g., `output.enc`.

**6. Enter Password:**

Provide the password for encryption. For security, the password won't be displayed as you type.

**7. Upon successful encryption, a message will confirm the encryption process.**

---

## Decrypting Data:

**1. Run the main script again:**

```bash
python main.py
```

**2. Choose the Decryption Option:**

When prompted, type `d` and press Enter.

**3. Select the Encrypted File:**

Input the path of the encrypted file you want to decrypt.

**4. Choose Output Location:**

Define where the decrypted file or folder should be placed.

**5. Enter Password:**

Provide the decryption password.

**6. After successful decryption, a confirmation message will display the extraction location.**

---

## Important Notes:

- Always remember your encryption password. If you forget it, data recovery will be impossible.

- Keep backups of crucial data to prevent any accidental loss.

- While the tool is designed with security in mind, always stay updated with security practices and ensure you're using the latest version.