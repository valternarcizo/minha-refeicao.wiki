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

## 7. Autoavaliação (checklist)

Checklist de autoavaliação da Entrega 3 preenchido para este cenário. Arquivo: [Checklist_Autoavaliacao_Cenario_4.docx](https://github.com/valternarcizo/minha-refeicao/blob/main/docs/autoavaliacao/Checklist_Autoavaliacao_Cenario_4.docx)

| Critério | Verificação | Autoavaliação | Evidência nesta página |
|---|---|:-:|---|
| 1. Estímulos do ator e respostas do sistema (1,0) | Cada ação do ator prevista no cenário aparece como mensagem ou interação correspondente. | Sim | Seções 2 e 3 |
|  | O sistema responde a cada estímulo, inclusive nas condições de erro previstas. | Sim | Seção 3: retornos à tela |
|  | As interações estão na ordem do cenário de uso e correspondem ao protótipo. | Sim | Seções 1 e 3 |
| 2. Objetos envolvidos na resposta aos estímulos (2,0) | As lifelines representam instâncias/objetos pertinentes ao cenário, com nomes e tipos claros. | Sim | Seção 3: lifelines |
|  | Foram identificados objetos de interface (boundary), controle (control) e domínio (entity), quando necessários. | Sim | Seção 4: estereótipos |
|  | Cada objeto tem uma responsabilidade justificável; não há objetos supérfluos. | Sim | Seção 4 |
|  | Integrações externas previstas no cenário estão representadas (ex.: operadora de cartão). | Sim | Não se aplica |
| 3. Distribuição das responsabilidades entre objetos (2,0) | A interface recebe interações do ator, sem concentrar regras de negócio indevidamente. | Sim | Seção 3: telas só repassam |
|  | Objetos de controle coordenam o fluxo e delegam responsabilidades adequadamente. | Sim | Seção 3: ControladorAssinatura |
|  | Objetos de domínio executam responsabilidades coerentes com seus dados. | Sim | Seção 5: métodos por classe |
|  | Não há um único objeto realizando todas as operações do cenário. | Sim | Seções 3 e 5 |
| 4. Mensagens e assinaturas de métodos (2,0) | As mensagens têm nomes de operações significativos e verbos adequados. | Sim | Seção 3 |
|  | As assinaturas apresentam parâmetros e tipos coerentes quando necessários. | Sim | Seção 3: metodo(p: Tipo): Retorno |
|  | Retornos e resultados relevantes são claros e consistentes com as mensagens. | Sim | Seção 3: retornos tracejados |
|  | Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | Sim | Seção 3: alt e loop |
|  | Os fluxos alternativos e de exceção do cenário foram contemplados. | Sim | Seção 6: FA2 (alt) |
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

- [x] Seleção do plano, preferências alimentares e itens do cardápio.
- [x] Verificação da quantidade de refeições permitida pelo plano.

**Conferência da publicação:** seção da Wiki por cenário, protótipo e diagramas na mesma versão, consistência entre os diagramas e link acessível. ✔

---
Anterior: [Cenário 3 - Informar Preferências Alimentares](Cen%C3%A1rio-3-%E2%80%90-Informar-Prefer%C3%AAncias-Alimentares) | [Início](Home) | Próximo: [Cenário 5 - Informar Endereço de Entrega](Cen%C3%A1rio-5-%E2%80%90-Informar-Endere%C3%A7o-de-Entrega)
