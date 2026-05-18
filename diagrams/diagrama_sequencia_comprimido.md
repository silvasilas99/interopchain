```mermaid
sequenceDiagram

autonumber
participant W as Wearable / Borda (Saúde)
participant DS as Data Steward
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
DS->>DS: Criptografa HL7 Bruto com PK do Paciente
DS->>IPFS: Armazena Arquivo Criptografado (JSON PHR)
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
SDV->>SDV: Executa Re-criptografia Proxy (de PK Paciente para PK Requisitante)
SDV->>REQ: Disponibiliza Acesso à Janela de Compartilhamento
SDV->>ENT: Audita Acesso e Download

Note over SDV, ENT: Fase 3: Encerramento do Ciclo
SDV->>SDV: Cronjob / Revocação do Usuário
SDV->>SDV: Invalida Janela de Compartilhamento
SDV-->>ENT: Audita Revogação/Expiração On-Chainubgraph**<br/><br/>• Defina subgraphs dentro do The Graph<br/>para especificar quais transações e<br/>eventos indexar.<br/>• A customização permite focar em conjuntos<br/>de dados específicos relevantes para suas<br/>aplicações descentralizadas (dApps)."]

```