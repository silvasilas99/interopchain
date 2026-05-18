```mermaid
flowchart LR
 subgraph Modulos_Core["Módulos Core"]
        Steward["Data Steward API<br>(Gestor do IPFS)"]
        SharedD["Shared Data Vault<br>(Maneja janela de compartilhamento)"]
        Entr["Entruster (Chaincodes + ZKP Verifier)"]
 end
 subgraph Persistencia["Camada de Persistência e Governança"]
        Blockchain[("Hyperledger Fabric")]
        IPFS[("Cluster IPFS")]
        DB_Aux[("Aurora PostgreSQL")]
 end
 subgraph INTEROPCHAIN_Platform["Plataforma INTEROPCHAIN"]
    direction TB
        W["Dispositivos weareble"]
        UI["Web / Mobile App<br>(React / Flutter)"]
        Gateway["API Gateway / Orchestrator<br>(Nest.js / Go)"]
        Modulos_Core
        Persistencia
 end
    W -- "Envia HL7 bruto para armazenamento Off-Chain" --> Steward
    UI -- HTTPS/JSON --> Gateway
    Gateway -- Solicita criação/atualização de dados de prontuário --> Steward
    Gateway -- Solicita visualização de dados de auditoria/logging --> Entr
    Gateway -- Solicita acesso a compartilhamento de dados --> SharedD
    Gateway -- Solicita invalidação da janela de compartilhamento --> SharedD
    Steward -- "Lê/Escreve Off-chain" --> IPFS
    Steward -- "Grava endereçamento (CID) Off-Chain" --> DB_Aux
    Steward -- "Grava endereçamento (CID) + Metadados On-Chain" --> Entr
    Steward -- Solicita criação de auditoria --> Entr
    Steward -- Solicita verificação ZKP --> Entr
    SharedD -- Solicita arquivos para compartilhamento --> Entr
    SharedD -- Cria janela de compartilhamento com validade --> SharedD
    SharedD -- Inválida janelas de compartilhamento através de cronjob e solicitação do usuário --> SharedD
    SharedD -- Solicita unpinning de dados --> Entr
    SharedD -- Solicita criação de auditoria e logging --> Entr
    Entr -- Valida ZKP (HL7 FHIR) --> Entr
    Entr -- "Resgata arquivos criptografados Off-Chain utilizando metadados" --> Steward
    Entr -- "Realiza contratos para armazenamento On-Chain" --> Blockchain
    Entr -- Realiza unpinning de arquivos --> Blockchain

    style Blockchain fill:#fff9c4,stroke:#fbc02d
    style Modulos_Core fill:#e1f5fe,stroke:#01579b
    style Persistencia fill:#fff9c4,stroke:#fbc02d
```