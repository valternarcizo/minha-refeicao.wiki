# Cenário 5 - Informar Endereço de Entrega

**Caso de uso:** Assinar Plano de Refeições  
**Telas do protótipo:** Tela 9 - Endereço de Entrega

## 1. Estímulos do ator (Assinante)

- `informarCEP(cep)`: o assinante digita o CEP.
- `informarNumeroComplemento(numero, complemento)` e `continuar()`: completa e confirma o endereço.

## 2. Diagrama de Sequência

O `Pedido` cria o seu `EnderecoEntrega` (composição) e o `ServicoConsultaCEP` preenche rua, bairro, cidade e estado. Na confirmação, o pedido completa e valida o endereço, e o controlador devolve o valor total para a Tela 10.

```mermaid
sequenceDiagram
    title Cenário 5 - Informar Endereço de Entrega (Tela 9)
    actor A as Assinante
    participant T as :TelaEndereco
    participant C as :ControladorAssinatura
    participant Ped as ped: Pedido
    participant E as endereco: EnderecoEntrega
    participant CEP as :ServicoConsultaCEP

    A->>T: informarCEP("01234-567")
    T->>+C: informarCEP(cep: String): EnderecoEntrega
    C->>Ped: criarEndereco(cep: String): EnderecoEntrega
    Ped->>E: «cria» EnderecoEntrega(cep: String)
    C->>CEP: preencherEndereco(endereco: EnderecoEntrega): void
    CEP->>E: definirLogradouro(rua: String, bairro: String, cidade: String, estado: String): void
    C-->>-T: endereco: EnderecoEntrega
    T-->>A: exibe rua, bairro, cidade e estado preenchidos

    A->>T: informarNumeroComplemento("123", "Apto 101")
    A->>T: continuar()
    T->>+C: confirmarEndereco(numero: String, complemento: String): Decimal
    C->>Ped: completarEndereco(numero: String, complemento: String): void
    Ped->>E: completar(numero: String, complemento: String): void
    Ped->>E: validar(): boolean
    C->>Ped: getValorTotal(): Decimal
    C-->>-T: valorTotal: Decimal
    T-->>A: exibe Tela 10 - Pagamento
```

## 3. Diagrama de Classes de Projeto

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
        -pedidoAtual: Pedido
        +informarCEP(cep: String) EnderecoEntrega
        +confirmarEndereco(numero: String, complemento: String) Decimal
    }
    class ServicoConsultaCEP {
        <<serviço>>
        +preencherEndereco(endereco: EnderecoEntrega) void
    }
    class Pedido {
        <<entidade>>
        -valorTotal: Decimal
        -status: String
        +criarEndereco(cep: String) EnderecoEntrega
        +completarEndereco(numero: String, complemento: String) void
        +getValorTotal() Decimal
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
    Pedido "1" *-- "1" EnderecoEntrega : possui
    ServicoConsultaCEP ..> EnderecoEntrega : preenche
    TelaEndereco ..> EnderecoEntrega : exibe
```

## 4. Métodos identificados no diagrama de sequência

| Classe | Métodos |
|---|---|
| TelaEndereco | `+informarCEP(cep: String) void`<br>`+informarNumeroComplemento(numero: String, complemento: String) void`<br>`+continuar() void` |
| ControladorAssinatura | `+informarCEP(cep: String) EnderecoEntrega`<br>`+confirmarEndereco(numero: String, complemento: String) Decimal` |
| ServicoConsultaCEP | `+preencherEndereco(endereco: EnderecoEntrega) void` |
| Pedido | `+criarEndereco(cep: String) EnderecoEntrega`<br>`+completarEndereco(numero: String, complemento: String) void`<br>`+getValorTotal() Decimal` |
| EnderecoEntrega | `+EnderecoEntrega(cep: String)`<br>`+definirLogradouro(rua: String, bairro: String, cidade: String, estado: String) void`<br>`+completar(numero: String, complemento: String) void`<br>`+validar() boolean` |

---
Anterior: [Cenário 4 - Montar Refeições e Revisar Pedido](Cen%C3%A1rio-4-%E2%80%90-Montar-Refei%C3%A7%C3%B5es-e-Revisar-Pedido) | [Início](Home) | Próximo: [Cenário 6 - Realizar Pagamento e Confirmar Assinatura](Cen%C3%A1rio-6-%E2%80%90-Realizar-Pagamento-e-Confirmar-Assinatura)
