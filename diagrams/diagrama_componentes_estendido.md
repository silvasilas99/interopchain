```mermaid

classDiagram
direction TB

class Authenticator {
    +UUID userId
    +KeyPair keys
    +createKeys()
    +authenticateUser()
    +syncGovBr()
    +getPublicKey(userId)
}

class Encryptor {
    +asymmetricAlgorithm
    +encrypt(HL7File, publicKey) JSON_PHR
    +decrypt(JSON_PHR, privateKey) HL7File
    +reEncrypt(JSON_PHR, patientPK, requesterPK) JSON_PHR
    +callKMS()
}

class DataSteward {
    +IPFS_Client
    +AddressTable db
    +validateHL7(file) boolean
    +storeOffChain(encryptedFile) CID
    +saveMetadata(CID, metadata)
    +requestAudit(action)
}

class Entruster {
    +BlockchainProvider
    +generateAudit(auditData)
    +validateOnChainZKP(ciphertext) boolean
    +storeConsentPolicy(policy)
    +merkleTreeValidation(hash)
}

class SharedDataVault {
    +UUID windowId
    +DateTime expiration
    +createWindow(params)
    +validateAccess(requesterId)
    +requestUserPermission(patientId)
    +invalidateExpired()
    +revokeAccess()
}

DataSteward --> Encryptor : solicita criptografia
DataSteward --> Entruster : dispara auditoria
DataSteward --> Authenticator : consulta identidades
SharedDataVault --> Entruster : dispara auditoria
SharedDataVault --> Encryptor : solicita re-criptografia
Encryptor --> Authenticator : recupera chaves
```