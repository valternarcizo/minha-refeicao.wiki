# Cenário 4 - Montar Refeições e Revisar Pedido

**Caso de uso:** Assinar Plano de Refeições  
**Passos do caso de uso:** 11 a 19 do fluxo principal e FA2 - Quantidade de refeições incompatível com o plano  
**Telas do protótipo:** Telas 5 a 8 - Pratos, Acompanhamentos, Sobremesas e Resumo do Pedido

## 1. Protótipo

| Tela 5 - Pratos principais | Tela 6 - Acompanhamentos |
|---|---|
| ![Tela 5](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/prototipo/tela-05.jpg) | ![Tela 6](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/prototipo/tela-06.jpg) |
| **Tela 7 - Sobremesas** | **Tela 8 - Resumo do pedido** |
| ![Tela 7](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/prototipo/tela-07.jpg) | ![Tela 8](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/prototipo/tela-08.jpg) |

## 2. Estímulos do ator (Assinante)

- `selecionarPratos(pratos)`: escolhe os pratos principais.
- `selecionarAcompanhamentos(itens)`: escolhe os acompanhamentos.
- `selecionarSobremesas(itens)`: escolhe as sobremesas.
- `confirmarResumo()`: confere o resumo do pedido e continua.

## 3. Diagrama de Sequência

Antes de adicionar os pratos, o `Pedido` verifica no `Plano` da `Assinatura` se a quantidade escolhida cabe no limite de refeições. Se passar do limite, o sistema informa o limite e pede que o assinante ajuste a seleção (FA2). Cada item escolhido é buscado no `Cardapio` e adicionado ao `Pedido`, que cria um `ItemPedido` com a quantidade (composição). Depois das sobremesas, o `Pedido` calcula o valor total a partir do valor do plano e o resumo é mostrado na Tela 8.

```mermaid
sequenceDiagram
    title Cenário 4 - Montar Refeições e Revisar Pedido (Telas 5 a 8)
    actor A as Assinante
    participant T as :TelaMontagemPedido
    participant C as :ControladorAssinatura
    participant Car as c: Cardapio
    participant Ped as ped: Pedido
    participant IP as ip: ItemPedido
    participant S as s: Assinatura
    participant P as p: Plano

    A->>T: selecionarPratos(3 pratos)
    T->>+C: selecionarPratos(idsPratos: int[]): boolean
    C->>Ped: cabeNoPlano(quantidade: int): boolean
    Ped->>S: getPlano(): Plano
    Ped->>P: getQuantidadeRefeicoes(): Integer
    alt quantidade > quantidadeRefeicoes do plano
        C-->>T: false
        T-->>A: informa o limite de refeições do plano e pede para ajustar a seleção
    else quantidade dentro do limite
        loop para cada id em idsPratos
            C->>Car: buscarItem(id: int): ItemCardapio
            C->>Ped: adicionarItem(item: ItemCardapio, quantidade: int): void
            Ped->>IP: «cria» ItemPedido(item: ItemCardapio, quantidade: int)
        end
        C->>Car: listarAcompanhamentos(): Acompanhamento[]
        C-->>T: acompanhamentos: Acompanhamento[]
        T-->>A: exibe Tela 6 - Acompanhamentos
    end
    deactivate C

    A->>T: selecionarAcompanhamentos(2 itens)
    T->>+C: selecionarAcompanhamentos(ids: int[]): void
    loop para cada id em ids
        C->>Car: buscarItem(id: int): ItemCardapio
        C->>Ped: adicionarItem(item: ItemCardapio, quantidade: int): void
        Ped->>IP: «cria» ItemPedido(item: ItemCardapio, quantidade: int)
    end
    C->>Car: listarSobremesas(): Sobremesa[]
    C-->>-T: sobremesas: Sobremesa[]
    T-->>A: exibe Tela 7 - Sobremesas

    A->>T: selecionarSobremesas(2 itens)
    T->>+C: selecionarSobremesas(ids: int[]): Pedido
    loop para cada id em ids
        C->>Car: buscarItem(id: int): ItemCardapio
        C->>Ped: adicionarItem(item: ItemCardapio, quantidade: int): void
        Ped->>IP: «cria» ItemPedido(item: ItemCardapio, quantidade: int)
    end
    C->>Ped: calcularValorTotal(): Decimal
    Ped->>S: getPlano(): Plano
    Ped->>P: getValor(): Decimal
    C-->>-T: resumo: Pedido
    T-->>A: exibe Tela 8 - Resumo do pedido

    A->>T: confirmarResumo()
    T-->>A: exibe Tela 9 - Endereço de entrega
```

## 4. Diagrama de Classes de Projeto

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
        +selecionarPratos(idsPratos: int[]) boolean
        +selecionarAcompanhamentos(ids: int[]) void
        +selecionarSobremesas(ids: int[]) Pedido
    }
    class Cardapio {
        <<entidade>>
        -nome: String
        +buscarItem(id: int) ItemCardapio
        +listarAcompanhamentos() Acompanhamento[]
        +listarSobremesas() Sobremesa[]
    }
    class Pedido {
        <<entidade>>
        -valorTotal: Decimal
        -dataPedido: DateTime
        -status: StatusPedido
        +cabeNoPlano(quantidade: int) boolean
        +adicionarItem(item: ItemCardapio, quantidade: int) void
        +calcularValorTotal() Decimal
    }
    class ItemPedido {
        <<entidade>>
        -quantidade: Integer
        +ItemPedido(item: ItemCardapio, quantidade: int)
    }
    class Assinatura {
        <<entidade>>
        -diaSemanaEntrega: String
        -status: StatusAssinatura
        +getPlano() Plano
    }
    class Plano {
        <<entidade>>
        -nome: String
        -quantidadeRefeicoes: Integer
        -valor: Decimal
        +getQuantidadeRefeicoes() Integer
        +getValor() Decimal
    }
    class ItemCardapio {
        <<abstract>>
        -nome: String
        -foto: String
    }
    class PratoPrincipal {
        <<entidade>>
    }
    class Acompanhamento {
        <<entidade>>
    }
    class Sobremesa {
        <<entidade>>
    }
    TelaMontagemPedido "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "0..1" Cardapio : cardapioAtual
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    Cardapio "0..*" o-- "1..*" ItemCardapio : oferece
    ItemCardapio <|-- PratoPrincipal
    ItemCardapio <|-- Acompanhamento
    ItemCardapio <|-- Sobremesa
    Pedido "1" *-- "1..*" ItemPedido : contém
    ItemPedido "0..*" --> "1" ItemCardapio : refere-se a
    Assinatura "1" -- "1..*" Pedido : gera
    Assinatura "0..*" --> "1" Plano : plano
    TelaMontagemPedido ..> Pedido : exibe resumo
```

## 5. Métodos identificados no diagrama de sequência

| Classe | Métodos |
|---|---|
| TelaMontagemPedido | `+selecionarPratos(pratos: String[]) void`<br>`+selecionarAcompanhamentos(itens: String[]) void`<br>`+selecionarSobremesas(itens: String[]) void`<br>`+confirmarResumo() void` |
| ControladorAssinatura | `+selecionarPratos(idsPratos: int[]) boolean`<br>`+selecionarAcompanhamentos(ids: int[]) void`<br>`+selecionarSobremesas(ids: int[]) Pedido` |
| Cardapio | `+buscarItem(id: int) ItemCardapio`<br>`+listarAcompanhamentos() Acompanhamento[]`<br>`+listarSobremesas() Sobremesa[]` |
| Pedido | `+cabeNoPlano(quantidade: int) boolean`<br>`+adicionarItem(item: ItemCardapio, quantidade: int) void`<br>`+calcularValorTotal() Decimal` |
| ItemPedido | `+ItemPedido(item: ItemCardapio, quantidade: int)` |
| Assinatura | `+getPlano() Plano` |
| Plano | `+getQuantidadeRefeicoes() Integer`<br>`+getValor() Decimal` |

## 6. Fluxos alternativos tratados

- **FA2 - Quantidade de refeições incompatível com o plano:** fragmento `alt [quantidade > quantidadeRefeicoes do plano]`. O `Pedido` verifica o limite no `Plano` antes de adicionar os pratos; se passar, a Tela 5 mostra o limite e o assinante ajusta a seleção, voltando ao mesmo ponto do fluxo.

---
Anterior: [Cenário 3 - Informar Preferências Alimentares](Cen%C3%A1rio-3-%E2%80%90-Informar-Prefer%C3%AAncias-Alimentares) | [Início](Home) | Próximo: [Cenário 5 - Informar Endereço de Entrega](Cen%C3%A1rio-5-%E2%80%90-Informar-Endere%C3%A7o-de-Entrega)
