```mermaid
sequenceDiagram

autonumber
participant W as Wearable / Borda (Saúde)
participant DS as Data Steward
participant ENC as Encryptor
participant AUTH as Authenticator
participant IPFS as Rede IPFS
participant ENT as Entruster (Blockchain)
participant SDV as Shared Data Vault
participant PAC as Paciente (Dono do Dado)
participant REQ as Requisitante (Médico/Pesquisa)

Note over W, ENT: Fase 1: Ingestão e Armazenamento (RES/PEC)
W->>DS: Envia HL7 FHIR Bruto (RES/PEC)
DS->>ENT: Valida estrutura HL7 (ZKP + Merkle Tree)
DS->>ENT: Solicita Auditoria de Inserção (Attempt Log)
ENT-->>ENT: Gera Log: ID Paciente, ID Entidade, Validade
DS->>ENC: Solicita Criptografia (HL7 Bruto, Patient_ID)
ENC->>AUTH: Busca Chave Pública do Paciente
AUTH-->>ENC: Retorna PK do Paciente
ENC-->>DS: Retorna HL7 Criptografado (JSON PHR)
DS->>IPFS: Armazena Arquivo Criptografado
IPFS-->>DS: Retorna Endereço (CID)
DS->>DS: Armazena CID, Metadados e Índices (Tabela Address)
DS->>ENT: Grava CID, Metadados e registro de auditoria On-Chain
ENT-->>ENT: Registra Auditoria e Metadados On-Chain

Note over SDV, REQ: Fase 2: Compartilhamento (Shared Data Vault)
REQ->>SDV: Solicita Acesso (Data Range / Lotes)
SDV->>PAC: Solicita Permissão (Notificação)
PAC-->>SDV: Autoriza Compartilhamento
SDV->>ENT: Registra Política de Consentimento On-Chain
SDV->>ENT: Audita Criação da Janela de Compartilhamento
SDV->>ENT: Busca Metadados e CID do Paciente
DS->>IPFS: Recupera Arquivo Criptografado (PK Paciente)
IPFS-->>DS: Retorna Ciphertext
DS-->>SDV: Entrega Ciphertext (PK Paciente)
SDV->>ENC: Solicita Re-criptografia (File, Patient_PK, Requester_PK)
ENC->>AUTH: Gerencia Chaves Assimétricas
ENC-->>SDV: Retorna Arquivo (Criptografado com PK do Requisitante)
SDV->>REQ: Disponibiliza Acesso à Janela de Compartilhamento
SDV->>ENT: Audita Acesso e Download
Note over SDV, ENT: Fase 3: Encerramento do Ciclo
SDV->>SDV: Cronjob / Revocação do Usuário
SDV->>SDV: Invalida Janela de Compartilhamento
SDV-->>ENT: Audita Revogação/Expiração On-Chain
```