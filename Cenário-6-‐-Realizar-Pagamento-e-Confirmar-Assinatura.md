# Cenário 6 - Realizar Pagamento e Confirmar Assinatura

**Caso de uso:** Assinar Plano de Refeições  
**Passos do caso de uso:** 25 a 32 do fluxo principal e FA3 - Pagamento não autorizado  
**Telas do protótipo:** Telas 10 e 11 - Pagamento e Confirmação da Assinatura

## 1. Protótipo

| Tela 10 - Pagamento | Tela 11 - Confirmação da Assinatura |
|---|---|
| ![Tela 10](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/prototipo/tela-10.jpg) | ![Tela 11](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/prototipo/tela-11.jpg) |

## 2. Estímulos do ator (Assinante)

- `informarDadosCartao(numero, nome, validade, cvv)`: informa os dados do cartão de crédito.
- `finalizarAssinatura()`: clica em Finalizar assinatura.
- `cancelar()`: desiste da assinatura depois de um pagamento não autorizado (FA3).

## 3. Diagrama de Sequência

O controlador cria o `CartaoCredito`, que identifica a bandeira. A `Assinatura` registra um `Pagamento` com o valor total do pedido (o pagamento é da assinatura). O `ProcessadorPagamento` pede a autorização à `OperadoraCartao` (ator secundário, sistema externo). Se for autorizado, o pagamento é aprovado com o código de autorização, a `Assinatura` passa para `ATIVA`, o `Pedido` passa para `APROVADO`, a assinatura gera o `Protocolo` e a Tela 11 mostra a confirmação. Se não for autorizado, a assinatura continua em `AGUARDANDO_PAGAMENTO` e o assinante pode informar outro cartão ou desistir; se desistir, a assinatura é cancelada sem ativação do plano (FA3).

```mermaid
sequenceDiagram
    title Cenário 6 - Realizar Pagamento e Confirmar Assinatura (Telas 10 e 11)
    actor A as Assinante
    participant T as :TelaPagamento
    participant C as :ControladorAssinatura
    participant CC as cartao: CartaoCredito
    participant S as s: Assinatura
    participant Ped as ped: Pedido
    participant Pag as pag: Pagamento
    participant PR as :ProcessadorPagamento
    participant OP as :OperadoraCartao
    participant GP as :GeradorProtocolo
    participant Pro as prot: Protocolo
    participant CAS as :ColecaoAssinaturas

    A->>T: informarDadosCartao(numero, nome, validade, cvv)
    A->>T: finalizarAssinatura()
    T->>+C: finalizarAssinatura(numero: String, nomeTitular: String, validade: String, cvv: String): Protocolo
    C->>CC: «cria» CartaoCredito(numero, nomeTitular, validade, cvv)
    CC->>CC: identificarBandeira(): String
    C->>Ped: getValorTotal(): Decimal
    C->>S: registrarPagamento(valor: Decimal, cartao: CartaoCredito): Pagamento
    S->>Pag: «cria» Pagamento(valor: Decimal, cartao: CartaoCredito)
    C->>+PR: processar(pag: Pagamento): boolean
    PR->>OP: autorizar(cartao: CartaoCredito, valor: Decimal): String
    alt operadora autorizou
        PR->>Pag: aprovar(codigoAutorizacao: String): void
    else operadora não autorizou
        PR->>Pag: recusar(): void
    end
    PR-->>-C: aprovado: boolean
    alt pagamento aprovado
        C->>S: ativar(): void
        Note over S: status = ATIVA
        S->>S: calcularDataPrimeiraEntrega(): Date
        C->>Ped: aprovar(): void
        Note over Ped: status = APROVADO
        C->>S: gerarProtocolo(): Protocolo
        S->>GP: gerarNumero(): String
        S->>Pro: «cria» Protocolo(numero: String)
        C->>CAS: adicionar(s: Assinatura): void
        C-->>T: prot: Protocolo
        T-->>A: exibe Tela 11 - plano, refeições, periodicidade, endereço, primeira entrega e protocolo
    else pagamento não autorizado
        Note over S: status continua AGUARDANDO_PAGAMENTO
        C-->>T: null
        T-->>A: informa que o pagamento não foi aprovado e permite outro cartão ou nova tentativa
        opt assinante desiste
            A->>T: cancelar()
            T->>C: cancelarAssinatura(): void
            C->>S: cancelar(): void
            Note over S: status = CANCELADA
            T-->>A: encerra o processo sem ativar o plano
        end
    end
    deactivate C
```

## 4. Diagrama de Classes de Projeto

```mermaid
classDiagram
    direction LR
    class TelaPagamento {
        <<fronteira>>
        +informarDadosCartao(numero: String, nome: String, validade: String, cvv: String) void
        +finalizarAssinatura() void
        +cancelar() void
    }
    class ControladorAssinatura {
        <<controle>>
        -assinaturaAtual: Assinatura
        -pedidoAtual: Pedido
        +finalizarAssinatura(numero: String, nomeTitular: String, validade: String, cvv: String) Protocolo
        +cancelarAssinatura() void
    }
    class ProcessadorPagamento {
        <<processador>>
        +processar(pag: Pagamento) boolean
    }
    class OperadoraCartao {
        <<sistema externo>>
        +autorizar(cartao: CartaoCredito, valor: Decimal) String
    }
    class GeradorProtocolo {
        <<serviço>>
        +gerarNumero()$ String
    }
    class ColecaoAssinaturas {
        <<coleção>>
        -assinaturas: Assinatura[]
        +adicionar(s: Assinatura) void
    }
    class CartaoCredito {
        <<entidade>>
        -numero: String
        -nomeTitular: String
        -validade: String
        -cvv: String
        -bandeira: String
        +CartaoCredito(numero: String, nomeTitular: String, validade: String, cvv: String)
        -identificarBandeira() String
    }
    class Assinatura {
        <<entidade>>
        -dataPrimeiraEntrega: Date
        -renovacaoAutomatica: Boolean
        -status: StatusAssinatura
        +registrarPagamento(valor: Decimal, cartao: CartaoCredito) Pagamento
        +ativar() void
        -calcularDataPrimeiraEntrega() Date
        +gerarProtocolo() Protocolo
        +cancelar() void
    }
    class Pedido {
        <<entidade>>
        -valorTotal: Decimal
        -status: StatusPedido
        +getValorTotal() Decimal
        +aprovar() void
    }
    class Pagamento {
        <<entidade>>
        -valor: Decimal
        -dataPagamento: DateTime
        -codigoAutorizacao: String [0..1]
        -status: StatusPagamento
        +Pagamento(valor: Decimal, cartao: CartaoCredito)
        +aprovar(codigoAutorizacao: String) void
        +recusar() void
    }
    class Protocolo {
        <<entidade>>
        -numero: String
        -dataEmissao: DateTime
        +Protocolo(numero: String)
    }
    TelaPagamento "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "1" ProcessadorPagamento : usa
    ControladorAssinatura "1" --> "1" ColecaoAssinaturas : registra em
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    ControladorAssinatura "1" --> "0..1" Assinatura : assinaturaAtual
    ControladorAssinatura ..> CartaoCredito : cria
    ProcessadorPagamento "1" --> "1" OperadoraCartao : autoriza com
    ProcessadorPagamento ..> Pagamento : processa
    Assinatura "1" --> "0..*" Pagamento : é paga por
    Pagamento "0..*" --> "1" CartaoCredito : utiliza
    Assinatura "1" -- "1..*" Pedido : gera
    Assinatura "1" --> "0..1" Protocolo : gera
    Assinatura ..> GeradorProtocolo : usa
    ColecaoAssinaturas "1" o-- "0..*" Assinatura : armazena
    TelaPagamento ..> Protocolo : exibe
```

## 5. Métodos identificados no diagrama de sequência

| Classe | Métodos |
|---|---|
| TelaPagamento | `+informarDadosCartao(numero: String, nome: String, validade: String, cvv: String) void`<br>`+finalizarAssinatura() void`<br>`+cancelar() void` |
| ControladorAssinatura | `+finalizarAssinatura(numero: String, nomeTitular: String, validade: String, cvv: String) Protocolo`<br>`+cancelarAssinatura() void` |
| ProcessadorPagamento | `+processar(pag: Pagamento) boolean` |
| OperadoraCartao | `+autorizar(cartao: CartaoCredito, valor: Decimal) String` (código de autorização, ou nulo se não autorizar) |
| GeradorProtocolo | `+gerarNumero() String` (método estático) |
| ColecaoAssinaturas | `+adicionar(s: Assinatura) void` |
| CartaoCredito | `+CartaoCredito(numero: String, nomeTitular: String, validade: String, cvv: String)`<br>`-identificarBandeira() String` |
| Assinatura | `+registrarPagamento(valor: Decimal, cartao: CartaoCredito) Pagamento`<br>`+ativar() void`<br>`-calcularDataPrimeiraEntrega() Date`<br>`+gerarProtocolo() Protocolo`<br>`+cancelar() void` |
| Pedido | `+getValorTotal() Decimal`<br>`+aprovar() void` |
| Pagamento | `+Pagamento(valor: Decimal, cartao: CartaoCredito)`<br>`+aprovar(codigoAutorizacao: String) void`<br>`+recusar() void` |
| Protocolo | `+Protocolo(numero: String)` |

## 6. Fluxos alternativos tratados

- **FA3 - Pagamento não autorizado:** fragmento `alt [pagamento não autorizado]`. A assinatura continua em `AGUARDANDO_PAGAMENTO` e o assinante pode informar outro cartão ou tentar de novo (nova chamada a `finalizarAssinatura`). O fragmento `opt [assinante desiste]` cancela a assinatura sem ativar o plano.

## 7. Autoavaliação (checklist)

Checklist de autoavaliação da Entrega 3 preenchido para este cenário. Arquivo: [Checklist_Autoavaliacao_Cenario_6.docx](https://github.com/valternarcizo/minha-refeicao/blob/main/docs/autoavaliacao/Checklist_Autoavaliacao_Cenario_6.docx)

| Critério | Verificação | Autoavaliação | Evidência nesta página |
|---|---|:-:|---|
| 1. Estímulos do ator e respostas do sistema (1,0) | Cada ação do ator prevista no cenário aparece como mensagem ou interação correspondente. | Sim | Seções 2 e 3 |
|  | O sistema responde a cada estímulo, inclusive nas condições de erro previstas. | Sim | Seção 3: retornos à tela |
|  | As interações estão na ordem do cenário de uso e correspondem ao protótipo. | Sim | Seções 1 e 3 |
| 2. Objetos envolvidos na resposta aos estímulos (2,0) | As lifelines representam instâncias/objetos pertinentes ao cenário, com nomes e tipos claros. | Sim | Seção 3: lifelines |
|  | Foram identificados objetos de interface (boundary), controle (control) e domínio (entity), quando necessários. | Sim | Seção 4: estereótipos |
|  | Cada objeto tem uma responsabilidade justificável; não há objetos supérfluos. | Sim | Seção 4 |
|  | Integrações externas previstas no cenário estão representadas (ex.: operadora de cartão). | Sim | Seção 3: :OperadoraCartao |
| 3. Distribuição das responsabilidades entre objetos (2,0) | A interface recebe interações do ator, sem concentrar regras de negócio indevidamente. | Sim | Seção 3: telas só repassam |
|  | Objetos de controle coordenam o fluxo e delegam responsabilidades adequadamente. | Sim | Seção 3: ControladorAssinatura |
|  | Objetos de domínio executam responsabilidades coerentes com seus dados. | Sim | Seção 5: métodos por classe |
|  | Não há um único objeto realizando todas as operações do cenário. | Sim | Seções 3 e 5 |
| 4. Mensagens e assinaturas de métodos (2,0) | As mensagens têm nomes de operações significativos e verbos adequados. | Sim | Seção 3 |
|  | As assinaturas apresentam parâmetros e tipos coerentes quando necessários. | Sim | Seção 3: metodo(p: Tipo): Retorno |
|  | Retornos e resultados relevantes são claros e consistentes com as mensagens. | Sim | Seção 3: retornos tracejados |
|  | Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | Sim | Seção 3: alt e opt |
|  | Os fluxos alternativos e de exceção do cenário foram contemplados. | Sim | Seção 6: FA3 (alt + opt) |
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

- [x] Autorização com operadora de cartão e tratamento de pagamento não autorizado.
- [x] Após aprovação: pagamento registrado, assinatura Ativa, pedido Aprovado, protocolo e confirmação.

**Conferência da publicação:** seção da Wiki por cenário, protótipo e diagramas na mesma versão, consistência entre os diagramas e link acessível. ✔

---
Anterior: [Cenário 5 - Informar Endereço de Entrega](Cen%C3%A1rio-5-%E2%80%90-Informar-Endere%C3%A7o-de-Entrega) | [Início](Home) | Próximo: [Diagrama de Classes de Projeto Consolidado](Diagrama-de-Classes-de-Projeto-Consolidado)
