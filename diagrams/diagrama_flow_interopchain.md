````mermaid
graph TD
    %% Definição de Estilos Gerais
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px;
    classDef steward fill:#d0e1fd,stroke:#387ad6,stroke-width:2px;
    classDef crypto fill:#ffe3ec,stroke:#e91e63,stroke-width:2px;
    classDef storage fill:#fff1cb,stroke:#f39c12,stroke-width:2px;
    classDef network fill:#e3fcef,stroke:#2ecc71,stroke-width:2px;

    %% --- BLOCO 1: USUÁRIOS E ORIGEM ---
    subgraph Bloco_Origem [" "]
        Sensor["⌚ Sensor 🔒"]
    end
    class HomoCalc crypto;

    %% --- BLOCO 2: DATA STEWARD ---
    subgraph Bloco_Steward [" "]
        Steward["☁️ Data Steward"]
    end
    class Steward steward;

    %% --- BLOCO 3: ARMAZENAMENTO OFF-CHAIN ---
    subgraph Circulo_OffChain ["Ambiente IPFS"]
        OffData["🛢️ Off-Chain Data 🔒"]
        IPFS["🕸️ IPFS Network"]
        Vault["📄 Shared Data Vault 🔒"]
    end
    class OffData,Vault storage;
    class IPFS network;

    %% --- BLOCO 4: ARMAZENAMENTO ON-CHAIN ---
    subgraph Circulo_OnChain ["Ambiente Blockchain"]
        OnMeta1["🛢️ Entruster 🔒"]
        BC["⛓️ Blockchain Network"]
        OnMeta2["🛢️ On-Chain Metadata 🔒"]
    end
    class OnMeta1,OnMeta2 storage;
    class BC network;

    %% --- BLOCO 5: INSTITUIÇÃO DE SAÚDE ---
    subgraph Bloco_Saude [" "]
        Hospital["🏥 Health Institution"]
    end

    %% --- FLUXOS E CONEXÕES ---
    
    %% Origem para o Data Steward
    Sensor --> Steward

    %% Data Steward dividindo os dados
    Steward -->|Upload| OffData
    Steward -->|Registro| OnMeta1

    %% Fluxo Superior (Off-Chain)
    OffData --- IPFS
    IPFS --- Vault
    Vault -->|⏱️ Acesso por Tempo Limitado| Hospital

    %% Fluxo Inferior (On-Chain)
    OnMeta1 --- OnMeta2
    OnMeta2 --- BC
    BC --> Hospital

    %% Estilizando os subgráficos para parecerem divisões limpas
    style Bloco_Origem fill:none,stroke:#bbb,stroke-dasharray: 5 5
    style Bloco_Steward fill:none,stroke:#bbb,stroke-dasharray: 5 5
    style Circulo_OffChain fill:none,stroke:#bbb,stroke-dasharray: 5 5
    style Circulo_OnChain fill:none,stroke:#bbb,stroke-dasharray: 5 5
    style Bloco_Saude fill:none,stroke:#bbb,stroke-dasharray: 5

```