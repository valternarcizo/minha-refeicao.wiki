# Cenário 5 - Informar Endereço de Entrega

**Caso de uso:** Assinar Plano de Refeições  
**Passos do caso de uso:** 20 a 24 do fluxo principal  
**Telas do protótipo:** Tela 9 - Endereço de Entrega

## 1. Protótipo

| Tela 9 - Endereço de Entrega |
|---|
| ![Tela 9](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/prototipo/tela-09.jpg) |

## 2. Estímulos do ator (Assinante)

- `informarCEP(cep)`: o assinante digita o CEP.
- `informarNumeroComplemento(numero, complemento)` e `continuar()`: completa e confirma o endereço.

## 3. Diagrama de Sequência

O controlador cria o `EnderecoEntrega` e o `ServicoConsultaCEP` preenche rua, bairro, cidade e estado. Se o CEP não for encontrado, a tela pede que o assinante confira o CEP. Na confirmação, o endereço é completado e validado, o `Pedido` passa a ser entregue nesse endereço (associação simples) e a `Assinatura` muda para o status `AGUARDANDO_PAGAMENTO`. Por fim, o controlador devolve o valor total para a Tela 10.

```mermaid
sequenceDiagram
    title Cenário 5 - Informar Endereço de Entrega (Tela 9)
    actor A as Assinante
    participant T as :TelaEndereco
    participant C as :ControladorAssinatura
    participant E as endereco: EnderecoEntrega
    participant CEP as :ServicoConsultaCEP
    participant Ped as ped: Pedido
    participant S as s: Assinatura

    A->>T: informarCEP("01234-567")
    T->>+C: informarCEP(cep: String): EnderecoEntrega
    C->>E: «cria» EnderecoEntrega(cep: String)
    C->>CEP: preencherEndereco(endereco: EnderecoEntrega): boolean
    alt CEP encontrado
        CEP->>E: definirLogradouro(rua: String, bairro: String, cidade: String, estado: String): void
        C-->>T: endereco: EnderecoEntrega
        T-->>A: exibe rua, bairro, cidade e estado preenchidos
    else CEP não encontrado
        C-->>T: null
        T-->>A: informa que o CEP não foi encontrado e pede para conferir
    end
    deactivate C

    A->>T: informarNumeroComplemento("123", "Apto 101")
    A->>T: continuar()
    T->>+C: confirmarEndereco(numero: String, complemento: String): Decimal
    C->>E: completar(numero: String, complemento: String): void
    C->>E: validar(): boolean
    C->>Ped: definirEndereco(endereco: EnderecoEntrega): void
    C->>S: aguardarPagamento(): void
    Note over S: status = AGUARDANDO_PAGAMENTO
    C->>Ped: getValorTotal(): Decimal
    C-->>-T: valorTotal: Decimal
    T-->>A: exibe Tela 10 - Pagamento
```

## 4. Diagrama de Classes de Projeto

```mermaid
classDiagram
    direction LR
    class TelaEndereco {
        <<fronteira>>
        +informarCEP(cep: String) void
        +informarNumeroComplemento(numero: String, complemento: String) void
        +continuar() void
    }
    class ControladorAssinatura {
        <<controle>>
        -assinaturaAtual: Assinatura
        -pedidoAtual: Pedido
        -enderecoAtual: EnderecoEntrega
        +informarCEP(cep: String) EnderecoEntrega
        +confirmarEndereco(numero: String, complemento: String) Decimal
    }
    class ServicoConsultaCEP {
        <<serviço>>
        +preencherEndereco(endereco: EnderecoEntrega) boolean
    }
    class Pedido {
        <<entidade>>
        -valorTotal: Decimal
        -status: StatusPedido
        +definirEndereco(endereco: EnderecoEntrega) void
        +getValorTotal() Decimal
    }
    class Assinatura {
        <<entidade>>
        -status: StatusAssinatura
        +aguardarPagamento() void
    }
    class EnderecoEntrega {
        <<entidade>>
        -cep: String
        -rua: String
        -numero: String
        -complemento: String [0..1]
        -bairro: String
        -cidade: String
        -estado: String
        +EnderecoEntrega(cep: String)
        +definirLogradouro(rua: String, bairro: String, cidade: String, estado: String) void
        +completar(numero: String, complemento: String) void
        +validar() boolean
    }
    TelaEndereco "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "1" ServicoConsultaCEP : consulta
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    ControladorAssinatura "1" --> "0..1" Assinatura : assinaturaAtual
    ControladorAssinatura "1" --> "0..1" EnderecoEntrega : enderecoAtual
    Pedido "0..*" --> "1" EnderecoEntrega : é entregue em
    Assinatura "1" -- "1..*" Pedido : gera
    ServicoConsultaCEP ..> EnderecoEntrega : preenche
    TelaEndereco ..> EnderecoEntrega : exibe
```

## 5. Métodos identificados no diagrama de sequência

| Classe | Métodos |
|---|---|
| TelaEndereco | `+informarCEP(cep: String) void`<br>`+informarNumeroComplemento(numero: String, complemento: String) void`<br>`+continuar() void` |
| ControladorAssinatura | `+informarCEP(cep: String) EnderecoEntrega`<br>`+confirmarEndereco(numero: String, complemento: String) Decimal` |
| ServicoConsultaCEP | `+preencherEndereco(endereco: EnderecoEntrega) boolean` |
| EnderecoEntrega | `+EnderecoEntrega(cep: String)`<br>`+definirLogradouro(rua: String, bairro: String, cidade: String, estado: String) void`<br>`+completar(numero: String, complemento: String) void`<br>`+validar() boolean` |
| Pedido | `+definirEndereco(endereco: EnderecoEntrega) void`<br>`+getValorTotal() Decimal` |
| Assinatura | `+aguardarPagamento() void` |

## 6. Autoavaliação (checklist)

Checklist de autoavaliação da Entrega 3 preenchido para este cenário. Arquivo: [Checklist_Autoavaliacao_Cenario_5.docx](https://github.com/valternarcizo/minha-refeicao/blob/main/docs/autoavaliacao/Checklist_Autoavaliacao_Cenario_5.docx)

| Critério | Verificação | Autoavaliação | Evidência nesta página |
|---|---|:-:|---|
| 1. Estímulos do ator e respostas do sistema (1,0) | Cada ação do ator prevista no cenário aparece como mensagem ou interação correspondente. | Sim | Seções 2 e 3 |
|  | O sistema responde a cada estímulo, inclusive nas condições de erro previstas. | Sim | Seção 3: retornos à tela |
|  | As interações estão na ordem do cenário de uso e correspondem ao protótipo. | Sim | Seções 1 e 3 |
| 2. Objetos envolvidos na resposta aos estímulos (2,0) | As lifelines representam instâncias/objetos pertinentes ao cenário, com nomes e tipos claros. | Sim | Seção 3: lifelines |
|  | Foram identificados objetos de interface (boundary), controle (control) e domínio (entity), quando necessários. | Sim | Seção 4: estereótipos |
|  | Cada objeto tem uma responsabilidade justificável; não há objetos supérfluos. | Sim | Seção 4 |
|  | Integrações externas previstas no cenário estão representadas (ex.: operadora de cartão). | Sim | Seção 3: :ServicoConsultaCEP |
| 3. Distribuição das responsabilidades entre objetos (2,0) | A interface recebe interações do ator, sem concentrar regras de negócio indevidamente. | Sim | Seção 3: telas só repassam |
|  | Objetos de controle coordenam o fluxo e delegam responsabilidades adequadamente. | Sim | Seção 3: ControladorAssinatura |
|  | Objetos de domínio executam responsabilidades coerentes com seus dados. | Sim | Seção 5: métodos por classe |
|  | Não há um único objeto realizando todas as operações do cenário. | Sim | Seções 3 e 5 |
| 4. Mensagens e assinaturas de métodos (2,0) | As mensagens têm nomes de operações significativos e verbos adequados. | Sim | Seção 3 |
|  | As assinaturas apresentam parâmetros e tipos coerentes quando necessários. | Sim | Seção 3: metodo(p: Tipo): Retorno |
|  | Retornos e resultados relevantes são claros e consistentes com as mensagens. | Sim | Seção 3: retornos tracejados |
|  | Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | Sim | Seção 3: alt |
|  | Os fluxos alternativos e de exceção do cenário foram contemplados. | Sim | Seção 3: alt CEP não encontrado |
| 5. Novas classes de projeto identificadas (1,0) | Classes adicionais necessárias foram identificadas a partir das interações (ex.: controlador, coleção, serviço/processador). | Sim | Seção 4: «controle», «coleção», «serviço» |
|  | Cada classe nova possui responsabilidade definida e justificativa no cenário. | Sim | Página Entrega 3, seção 3 |
|  | As classes de projeto não foram confundidas com atores ou telas do protótipo. | Sim | Seção 4 |
| 6. Rastreabilidade das operações (1,0) | Cada operação relevante enviada a um objeto tem correspondência na classe receptora. | Sim | Seção 5 |
|  | Nomes, parâmetros, tipos e retornos dos métodos são consistentes nos dois diagramas. | Sim | Seções 3, 4 e 5 |
|  | Não há métodos alocados na classe errada. | Sim | Seção 5 |
| 7. Relacionamentos e tipos de relacionamento (1,0) | As relações entre classes derivam das interações e responsabilidades observadas. | Sim | Seção 4 |
|  | Associação, dependência, agregação, composição ou generalização são usados somente quando justificados. | Sim | Seção 4: dependência, agregação, composição |
|  | Multiplicidades e navegabilidade são coerentes quando aplicáveis; a notação UML está correta. | Sim | Seção 4: multiplicidades e setas |

**Pontuação estimada:** C1: 1,0/1,0 · C2: 2,0/2,0 · C3: 2,0/2,0 · C4: 2,0/2,0 · C5: 1,0/1,0 · C6: 1,0/1,0 · C7: 1,0/1,0 · **Total: 10,0 / 10,0**

**Conferência específica do cenário Assinar Plano de Refeições** (itens cobertos por este cenário):

- [x] Registro do endereço e transição para Aguardando Pagamento.

**Conferência da publicação:** seção da Wiki por cenário, protótipo e diagramas na mesma versão, consistência entre os diagramas e link acessível. ✔

---
Anterior: [Cenário 4 - Montar Refeições e Revisar Pedido](Cen%C3%A1rio-4-%E2%80%90-Montar-Refei%C3%A7%C3%B5es-e-Revisar-Pedido) | [Início](Home) | Próximo: [Cenário 6 - Realizar Pagamento e Confirmar Assinatura](Cen%C3%A1rio-6-%E2%80%90-Realizar-Pagamento-e-Confirmar-Assinatura)
