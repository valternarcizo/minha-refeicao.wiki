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

---
Anterior: [Cenário 4 - Montar Refeições e Revisar Pedido](Cen%C3%A1rio-4-%E2%80%90-Montar-Refei%C3%A7%C3%B5es-e-Revisar-Pedido) | [Início](Home) | Próximo: [Cenário 6 - Realizar Pagamento e Confirmar Assinatura](Cen%C3%A1rio-6-%E2%80%90-Realizar-Pagamento-e-Confirmar-Assinatura)
