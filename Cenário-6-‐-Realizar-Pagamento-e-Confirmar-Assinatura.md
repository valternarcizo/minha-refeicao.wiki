# Cenário 6 - Realizar Pagamento e Confirmar Assinatura

**Caso de uso:** Assinar Plano de Refeições  
**Telas do protótipo:** Telas 10 e 11 - Pagamento e Confirmação da Assinatura

## 1. Estímulos do ator (Assinante)

- `informarDadosCartao(numero, nome, validade, cvv)`: informa os dados do cartão de crédito.
- `finalizarAssinatura()`: clica em Finalizar assinatura.

## 2. Diagrama de Sequência

O controlador cria o `CartaoCredito`, que identifica a bandeira. O `Pedido` registra um `Pagamento` e o `ProcessadorPagamento` pede a autorização para a `OperadoraCartao` (sistema externo). Se o pagamento for aprovado, o pedido é marcado como pago, a `Assinatura` é ativada e calcula a data da primeira entrega, e depois gera o `Protocolo` com o número fornecido pelo `GeradorProtocolo`. A assinatura é guardada na `ColecaoAssinaturas` e a Tela 11 é exibida. Se o pagamento for recusado, a tela mostra a mensagem de erro.

```mermaid
sequenceDiagram
    title Cenário 6 - Realizar Pagamento e Confirmar Assinatura (Telas 10 e 11)
    actor A as Assinante
    participant T as :TelaPagamento
    participant C as :ControladorAssinatura
    participant CC as cartao: CartaoCredito
    participant Ped as ped: Pedido
    participant Pag as pag: Pagamento
    participant PR as :ProcessadorPagamento
    participant OP as :OperadoraCartao
    participant S as s: Assinatura
    participant GP as GeradorProtocolo
    participant Pro as prot: Protocolo
    participant CAS as :ColecaoAssinaturas

    A->>T: informarDadosCartao(numero, nome, validade, cvv)
    A->>T: finalizarAssinatura()
    T->>+C: finalizarAssinatura(numero: String, nomeTitular: String, validade: String, cvv: String): Protocolo
    C->>CC: «cria» CartaoCredito(numero, nomeTitular, validade, cvv)
    CC->>CC: identificarBandeira(): String
    C->>Ped: registrarPagamento(cartao: CartaoCredito): Pagamento
    Ped->>Pag: «cria» Pagamento(valor: Decimal, cartao: CartaoCredito)
    C->>+PR: processar(pag: Pagamento): boolean
    PR->>OP: autorizar(cartao: CartaoCredito, valor: Decimal): boolean
    alt autorizado
        PR->>Pag: aprovar(): void
    else não autorizado
        PR->>Pag: recusar(): void
    end
    PR-->>-C: aprovado: boolean
    alt pagamento aprovado
        C->>Ped: marcarComoPago(): void
        C->>S: ativar(): void
        S->>S: calcularDataPrimeiraEntrega(): Date
        C->>S: gerarProtocolo(): Protocolo
        S->>GP: gerarNumero(): String
        S->>Pro: «cria» Protocolo(numero: String)
        C->>CAS: adicionar(s: Assinatura): void
        C-->>T: prot: Protocolo
        T-->>A: exibe Tela 11 - Assinatura realizada com sucesso
    else pagamento recusado
        C-->>T: null
        T-->>A: exibe mensagem de pagamento recusado
    end
    deactivate C
```

## 3. Diagrama de Classes de Projeto

```mermaid
classDiagram
    direction LR
    class TelaPagamento {
        <<fronteira>>
        +informarDadosCartao(numero: String, nome: String, validade: String, cvv: String) void
        +finalizarAssinatura() void
    }
    class ControladorAssinatura {
        <<controle>>
        -assinaturaAtual: Assinatura
        -pedidoAtual: Pedido
        +finalizarAssinatura(numero: String, nomeTitular: String, validade: String, cvv: String) Protocolo
    }
    class ProcessadorPagamento {
        <<processador>>
        +processar(pag: Pagamento) boolean
    }
    class OperadoraCartao {
        <<sistema externo>>
        +autorizar(cartao: CartaoCredito, valor: Decimal) boolean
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
    class Pedido {
        <<entidade>>
        -valorTotal: Decimal
        -status: String
        +registrarPagamento(cartao: CartaoCredito) Pagamento
        +marcarComoPago() void
    }
    class Pagamento {
        <<entidade>>
        -valor: Decimal
        -dataPagamento: DateTime
        -status: String
        +Pagamento(valor: Decimal, cartao: CartaoCredito)
        +aprovar() void
        +recusar() void
    }
    class Assinatura {
        <<entidade>>
        -dataPrimeiraEntrega: Date
        -renovacaoAutomatica: Boolean
        -status: String
        +ativar() void
        -calcularDataPrimeiraEntrega() Date
        +gerarProtocolo() Protocolo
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
    Pedido "1" --> "0..*" Pagamento : possui
    Pagamento "0..*" --> "1" CartaoCredito : utiliza
    Assinatura "1" -- "1..*" Pedido : gera
    Assinatura "1" *-- "0..1" Protocolo : é identificada por
    Assinatura ..> GeradorProtocolo : usa
    ColecaoAssinaturas "1" o-- "0..*" Assinatura : armazena
    TelaPagamento ..> Protocolo : exibe
```

## 4. Métodos identificados no diagrama de sequência

| Classe | Métodos |
|---|---|
| TelaPagamento | `+informarDadosCartao(numero: String, nome: String, validade: String, cvv: String) void`<br>`+finalizarAssinatura() void` |
| ControladorAssinatura | `+finalizarAssinatura(numero: String, nomeTitular: String, validade: String, cvv: String) Protocolo` |
| ProcessadorPagamento | `+processar(pag: Pagamento) boolean` |
| OperadoraCartao | `+autorizar(cartao: CartaoCredito, valor: Decimal) boolean` |
| GeradorProtocolo | `+gerarNumero() String` (método estático) |
| ColecaoAssinaturas | `+adicionar(s: Assinatura) void` |
| CartaoCredito | `+CartaoCredito(numero: String, nomeTitular: String, validade: String, cvv: String)`<br>`-identificarBandeira() String` |
| Pedido | `+registrarPagamento(cartao: CartaoCredito) Pagamento`<br>`+marcarComoPago() void` |
| Pagamento | `+Pagamento(valor: Decimal, cartao: CartaoCredito)`<br>`+aprovar() void`<br>`+recusar() void` |
| Assinatura | `+ativar() void`<br>`-calcularDataPrimeiraEntrega() Date`<br>`+gerarProtocolo() Protocolo` |
| Protocolo | `+Protocolo(numero: String)` |

---
Anterior: [Cenário 5 - Informar Endereço de Entrega](Cen%C3%A1rio-5-%E2%80%90-Informar-Endere%C3%A7o-de-Entrega) | [Início](Home) | Próximo: [Diagrama de Classes de Projeto Consolidado](Diagrama-de-Classes-de-Projeto-Consolidado)
