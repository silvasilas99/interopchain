```mermaid
flowchart LR
    step1["**Eventos e Transações**<br/><br/>• As transações incluem várias ações<br/>iniciadas por usuários ou smart contracts.<br/>• Essas ações emitem eventos, que são<br/>cruciais para o fluxo de controle transacional.<br/>"]
    
    step2["**Fonte de Dados ou Armazenamento**<br/><br/>• Registros de transações e metadados agrupados por caso de uso servem como a principal<br/>fonte de dados.<br/>• Cada transação contém informações sobre<br/>as operações realizadas na off-chain layer.<br/>• Exemplos incluem inicialização de janela de compartilhamento, assim como o acesso a ela e seu desmcomissionamento"]
    
    step3["**Consulta via GraphQL**<br/><br/>• Uma vez indexadas as transações, os eventos<br/>associados tornam-se acessíveis via API GraphQL.<br/>• Desenvolvedores podem consultar eficientemente esses<br/>dados indexados para recuperar informações específicas.<br/>• Realizar análises relacionadas às<br/>atividades da blockchain."]
    
    step4["**Atualizações em Tempo Real**<br/><br/>• As transações continuam a desempenhar um<br/>papel nas atualizações em tempo real dos dados indexados.<br/>• Conforme novas transações ocorrem na blockchain,a rede , garantindo que<br/>os dados indexados permaneçam atuais e precisos."]

    step1 --> step2 --> step3 --> step4

    %% Estilização opcional para aproximar das cores do gráfico original
    style step1 fill:#f9ebea,stroke:#e67e22,stroke-width:2px
    style step2 fill:#e8f8f5,stroke:#2ecc71,stroke-width:2px
    style step3 fill:#eaf2f8,stroke:#3498db,stroke-width:2px
    style step4 fill:#fef9e7,stroke:#f1c40f,stroke-width:2px      
```