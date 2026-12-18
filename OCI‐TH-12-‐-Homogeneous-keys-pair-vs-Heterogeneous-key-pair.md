
# Homogeneous Key Pair in OCI

--

A **homogeneous key pair** consists of two cryptographic keys—the public key and the private key—that are generated using the same cryptographic algorithm. Both keys belong to one matching pair and work together for related cryptographic operations.

### Example:

- **RSA Key Pair:** Both the public and private keys are based on the RSA algorithm.
- **Public Key:** Used to encrypt information or verify digital signatures.
- **Private Key:** Used to decrypt information or generate digital signatures.

In OCI, an RSA key pair can be created and managed through OCI Vault. Since both keys use the RSA algorithm, they form a corresponding pair that supports encryption, decryption, signing, and signature verification.

# Heterogeneous Key Pair in OCI

--

A **heterogeneous key pair** refers to the use of different cryptographic key types for separate security requirements. Instead of relying on one algorithm for every operation, different algorithms can be selected according to their intended purpose.

### Example:

- **RSA Key Pair:** Used for encryption and decryption.
  - **Public Key:** Encrypts the information.
  - **Private Key:** Decrypts the information.
- **ECDSA Key Pair:** Used for digital signing and signature verification.
  - **Private Key:** Creates the digital signature.
  - **Public Key:** Verifies the signature.

In OCI, RSA and ECDSA keys can be used for different security operations. For example, an RSA key pair can protect a secret key during exchange, while an ECDSA key pair can digitally sign information to help verify its authenticity and integrity.

## Practical Examples in OCI

### 1. Homogeneous Key Pair Example

**Creating and Using an RSA Key Pair in OCI Vault**

1. Sign in to the OCI Console.
2. Navigate to **Identity & Security → Vault → Keys**.
3. Create a new key and select **RSA** as the key algorithm.
4. OCI generates a corresponding RSA key pair consisting of a public key and a private key.
5. Use the public key to encrypt the required data.
6. Use the matching private key to decrypt the encrypted information.

### 2. Heterogeneous Key Pair Example

**Using RSA and ECDSA Keys for Different Security Operations**

1. Create an RSA key pair for encryption-related operations.
2. Create an ECDSA key pair for digital signature operations.
3. Use the RSA public key to encrypt data before storing or transferring it.
4. Use the ECDSA private key to digitally sign data before sharing it.
5. The corresponding ECDSA public key can then be used to verify the signature.

## Summary

| Key Pair Type | Description | Example |
|---|---|---|
| **Homogeneous Key Pair** | Both keys use the same cryptographic algorithm and form a matching pair. | RSA public key and RSA private key |
| **Heterogeneous Key Pair** | Different cryptographic key types are used for separate security operations. | RSA for encryption and ECDSA for digital signing |

**Key Takeaway:**
- **Homogeneous:** Same algorithm is used for both keys in a matching pair.
- **Heterogeneous:** Different key types or algorithms are used for different cryptographic purposes.
