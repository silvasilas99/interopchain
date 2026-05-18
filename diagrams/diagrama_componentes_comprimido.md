```mermaid
classDiagram
direction TB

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

DataSteward --> Entruster 
SharedDataVault --> Entruster
SharedDataVault --> DataSteward
Entruster --> SharedDataVault
Entruster --> DataSteward
```