# Cenário 4 - Montar Refeições e Revisar Pedido

**Caso de uso:** Assinar Plano de Refeições  
**Telas do protótipo:** Telas 5 a 8 - Pratos, Acompanhamentos, Sobremesas e Resumo do Pedido

## 1. Estímulos do ator (Assinante)

- `selecionarPratos(pratos)`: escolhe os pratos principais.
- `selecionarAcompanhamentos(itens)`: escolhe os acompanhamentos.
- `selecionarSobremesas(itens)`: escolhe as sobremesas.
- `confirmarResumo()`: confere o resumo do pedido e continua.

## 2. Diagrama de Sequência

Para cada item escolhido, o controlador busca o item no `Cardapio` e o adiciona ao `Pedido`. Depois das sobremesas, o `Pedido` calcula o valor total consultando o `Plano` da `Assinatura`, e o resumo é mostrado na Tela 8. Ao confirmar o resumo, o pedido fica aguardando o endereço e o pagamento.

```mermaid
sequenceDiagram
    title Cenário 4 - Montar Refeições e Revisar Pedido (Telas 5 a 8)
    actor A as Assinante
    participant T as :TelaMontagemPedido
    participant C as :ControladorAssinatura
    participant Car as c: Cardapio
    participant Ped as ped: Pedido
    participant S as s: Assinatura
    participant P as p: Plano

    A->>T: selecionarPratos(3 pratos)
    T->>+C: selecionarPratos(idsPratos: int[]): void
    loop para cada id em idsPratos
        C->>Car: buscarPrato(id: int): PratoPrincipal
        C->>Ped: adicionarPrato(prato: PratoPrincipal): void
    end
    C->>Car: listarAcompanhamentos(): Acompanhamento[]
    C-->>-T: acompanhamentos: Acompanhamento[]
    T-->>A: exibe Tela 6 - Acompanhamentos

    A->>T: selecionarAcompanhamentos(2 itens)
    T->>+C: selecionarAcompanhamentos(ids: int[]): void
    loop para cada id em ids
        C->>Car: buscarAcompanhamento(id: int): Acompanhamento
        C->>Ped: adicionarAcompanhamento(acomp: Acompanhamento): void
    end
    C->>Car: listarSobremesas(): Sobremesa[]
    C-->>-T: sobremesas: Sobremesa[]
    T-->>A: exibe Tela 7 - Sobremesas

    A->>T: selecionarSobremesas(2 itens)
    T->>+C: selecionarSobremesas(ids: int[]): Pedido
    loop para cada id em ids
        C->>Car: buscarSobremesa(id: int): Sobremesa
        C->>Ped: adicionarSobremesa(sobremesa: Sobremesa): void
    end
    C->>Ped: calcularValorTotal(): Decimal
    Ped->>S: getPlano(): Plano
    Ped->>P: getValor(): Decimal
    C-->>-T: resumo: Pedido
    T-->>A: exibe Tela 8 - Resumo do pedido

    A->>T: confirmarResumo()
    T->>+C: confirmarPedido(): void
    C->>Ped: confirmar(): void
    C-->>-T: pedido confirmado
    T-->>A: exibe Tela 9 - Endereço de entrega
```

## 3. Diagrama de Classes de Projeto

```mermaid
classDiagram
    direction LR
    class TelaMontagemPedido {
        <<fronteira>>
        +selecionarPratos(pratos: String[]) void
        +selecionarAcompanhamentos(itens: String[]) void
        +selecionarSobremesas(itens: String[]) void
        +confirmarResumo() void
    }
    class ControladorAssinatura {
        <<controle>>
        -pedidoAtual: Pedido
        -cardapioAtual: Cardapio
        +selecionarPratos(idsPratos: int[]) void
        +selecionarAcompanhamentos(ids: int[]) void
        +selecionarSobremesas(ids: int[]) Pedido
        +confirmarPedido() void
    }
    class Cardapio {
        <<entidade>>
        -nome: String
        +buscarPrato(id: int) PratoPrincipal
        +listarAcompanhamentos() Acompanhamento[]
        +buscarAcompanhamento(id: int) Acompanhamento
        +listarSobremesas() Sobremesa[]
        +buscarSobremesa(id: int) Sobremesa
    }
    class Pedido {
        <<entidade>>
        -valorTotal: Decimal
        -dataPedido: DateTime
        -status: String
        +adicionarPrato(prato: PratoPrincipal) void
        +adicionarAcompanhamento(acomp: Acompanhamento) void
        +adicionarSobremesa(sobremesa: Sobremesa) void
        +calcularValorTotal() Decimal
        +confirmar() void
    }
    class Assinatura {
        <<entidade>>
        -diaSemanaEntrega: String
        -status: String
        +getPlano() Plano
    }
    class Plano {
        <<entidade>>
        -nome: String
        -quantidadeRefeicoes: Integer
        -valor: Decimal
        +getValor() Decimal
    }
    class PratoPrincipal {
        <<entidade>>
        -nome: String
        -foto: String
    }
    class Acompanhamento {
        <<entidade>>
        -nome: String
        -foto: String
    }
    class Sobremesa {
        <<entidade>>
        -nome: String
        -foto: String
    }
    TelaMontagemPedido "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "0..1" Cardapio : cardapioAtual
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    Cardapio "0..*" o-- "1..*" PratoPrincipal : oferece
    Cardapio "0..*" o-- "1..*" Acompanhamento : oferece
    Cardapio "0..*" o-- "1..*" Sobremesa : oferece
    Pedido "0..*" --> "1..*" PratoPrincipal : seleciona
    Pedido "0..*" --> "0..*" Acompanhamento : seleciona
    Pedido "0..*" --> "0..*" Sobremesa : seleciona
    Assinatura "1" -- "1..*" Pedido : gera
    Assinatura "0..*" --> "1" Plano : plano
    TelaMontagemPedido ..> Pedido : exibe resumo
```

## 4. Métodos identificados no diagrama de sequência

| Classe | Métodos |
|---|---|
| TelaMontagemPedido | `+selecionarPratos(pratos: String[]) void`<br>`+selecionarAcompanhamentos(itens: String[]) void`<br>`+selecionarSobremesas(itens: String[]) void`<br>`+confirmarResumo() void` |
| ControladorAssinatura | `+selecionarPratos(idsPratos: int[]) void`<br>`+selecionarAcompanhamentos(ids: int[]) void`<br>`+selecionarSobremesas(ids: int[]) Pedido`<br>`+confirmarPedido() void` |
| Cardapio | `+buscarPrato(id: int) PratoPrincipal`<br>`+listarAcompanhamentos() Acompanhamento[]`<br>`+buscarAcompanhamento(id: int) Acompanhamento`<br>`+listarSobremesas() Sobremesa[]`<br>`+buscarSobremesa(id: int) Sobremesa` |
| Pedido | `+adicionarPrato(prato: PratoPrincipal) void`<br>`+adicionarAcompanhamento(acomp: Acompanhamento) void`<br>`+adicionarSobremesa(sobremesa: Sobremesa) void`<br>`+calcularValorTotal() Decimal`<br>`+confirmar() void` |
| Assinatura | `+getPlano() Plano` |
| Plano | `+getValor() Decimal` |

---
Anterior: [Cenário 3 - Informar Preferências Alimentares](Cen%C3%A1rio-3-%E2%80%90-Informar-Prefer%C3%AAncias-Alimentares) | [Início](Home) | Próximo: [Cenário 5 - Informar Endereço de Entrega](Cen%C3%A1rio-5-%E2%80%90-Informar-Endere%C3%A7o-de-Entrega)
