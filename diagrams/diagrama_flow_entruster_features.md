```mermaid
flowchart LR
    %% Configuração de Estilos Modernos
    classDef blocoPrincipal fill:#E64A19,stroke:#BF360C,stroke-width:3px,color:#fff,font-weight:bold,font-size:16px;
    classDef item fill:#F8F9FA,stroke:#DEE2E6,stroke-width:2px,color:#212529,font-size:14px;

    %% Nó Principal (Formato de Estádio/Pílula)
    Principal(["🔗<br>Características do<br>Blockchain na Saúde"]):::blocoPrincipal

    %% Nós de Recursos com Ícones e Hierarquia de Texto
    Principal --> F1["<b>🌐 Descentralização</b><br><small>Elimina a dependência de entidades centralizadas,<br>garantindo acesso ininterrupto aos prontuários.</small>"]:::item
    Principal --> F2["<b>🔒 Imutabilidade</b><br><small>Garante a integridade dos dados médicos ao prevenir<br>alterações ou exclusões não autorizadas.</small>"]:::item
    Principal --> F3["<b>👁️ Transparência</b><br><small>Permite que as partes interessadas acompanhem e<br>verifiquem as alterações nos dados em tempo real.</small>"]:::item
    Principal --> F4["<b>⚡ Tempo Real</b><br><small>Permite o compartilhamento instantâneo de exames e<br>diagnósticos para acelerar o atendimento médico.</small>"]:::item
    Principal --> F5["<b>👤 Foco no Paciente</b><br><small>Empodera o paciente no controle de acesso aos seus<br>dados, aumentando a privacidade e a segurança.</small>"]:::item

    %% Estilização das Linhas de Conexão
    linkStyle default stroke:#CED4DA,stroke-width:2px;
```