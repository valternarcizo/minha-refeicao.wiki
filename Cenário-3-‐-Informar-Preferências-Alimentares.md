# Cenário 3 - Informar Preferências Alimentares

**Caso de uso:** Assinar Plano de Refeições  
**Passos do caso de uso:** 7 a 10 do fluxo principal  
**Telas do protótipo:** Tela 4 - Preferências Alimentares

## 1. Protótipo

| Tela 4 - Preferências Alimentares |
|---|
| ![Tela 4](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/prototipo/tela-04.jpg) |

## 2. Estímulos do ator (Assinante)

- `marcarPreferencias(preferencias)`: o assinante marca Tradicional, Vegetariana e/ou Sem lactose.
- `continuar()`: o assinante confirma as preferências.

## 3. Diagrama de Sequência

Cada preferência marcada é buscada na `ColecaoPreferencias` e adicionada ao `Assinante`. Em seguida a `Assinatura` cria o `Pedido` (status `EM_MONTAGEM`). O controlador pega o `Cardapio` vigente, que devolve apenas os pratos principais que atendem às preferências do assinante, e consulta no `Plano` a quantidade de refeições permitida, que é mostrada na Tela 5 como limite da seleção.

```mermaid
sequenceDiagram
    title Cenário 3 - Informar Preferências Alimentares (Tela 4)
    actor A as Assinante
    participant T as :TelaPreferencias
    participant C as :ControladorAssinatura
    participant CPA as :ColecaoPreferencias
    participant Ass as a: Assinante
    participant S as s: Assinatura
    participant Ped as ped: Pedido
    participant P as p: Plano
    participant CC as :ColecaoCardapios
    participant Car as c: Cardapio
    participant PP as pp: PratoPrincipal

    A->>T: marcarPreferencias("Tradicional", "Vegetariana")
    A->>T: continuar()
    T->>+C: registrarPreferencias(idsPreferencias: int[]): void
    loop para cada id em idsPreferencias
        C->>CPA: buscarPorId(id: int): PreferenciaAlimentar
        C->>Ass: adicionarPreferencia(pref: PreferenciaAlimentar): void
    end
    C->>S: gerarPedido(): Pedido
    S->>Ped: «cria» Pedido(assinatura: Assinatura)
    Note over Ped: status = EM_MONTAGEM
    C->>S: getPlano(): Plano
    C->>P: getQuantidadeRefeicoes(): Integer
    C->>CC: obterCardapioVigente(): Cardapio
    C->>Car: listarPratos(prefs: PreferenciaAlimentar[]): PratoPrincipal[]
    loop para cada prato do cardápio
        Car->>PP: atende(prefs: PreferenciaAlimentar[]): boolean
    end
    C-->>-T: pratos: PratoPrincipal[], limite: Integer
    T-->>A: exibe Tela 5 - Escolha seus pratos (até "limite" refeições)
```

## 4. Diagrama de Classes de Projeto

```mermaid
classDiagram
    direction LR
    class TelaPreferencias {
        <<fronteira>>
        +marcarPreferencias(preferencias: String[]) void
        +continuar() void
    }
    class ControladorAssinatura {
        <<controle>>
        -assinanteAtual: Assinante
        -assinaturaAtual: Assinatura
        -pedidoAtual: Pedido
        -cardapioAtual: Cardapio
        +registrarPreferencias(idsPreferencias: int[]) void
    }
    class ColecaoPreferencias {
        <<coleção>>
        -preferencias: PreferenciaAlimentar[]
        +buscarPorId(id: int) PreferenciaAlimentar
    }
    class ColecaoCardapios {
        <<coleção>>
        -cardapios: Cardapio[]
        +obterCardapioVigente() Cardapio
    }
    class Assinante {
        <<entidade>>
        -celular: String
        -dataAceiteTermos: Date
        +adicionarPreferencia(pref: PreferenciaAlimentar) void
    }
    class PreferenciaAlimentar {
        <<entidade>>
        -nome: String
        -descricao: String
    }
    class Assinatura {
        <<entidade>>
        -diaSemanaEntrega: String
        -status: StatusAssinatura
        +gerarPedido() Pedido
        +getPlano() Plano
    }
    class Plano {
        <<entidade>>
        -nome: String
        -quantidadeRefeicoes: Integer
        +getQuantidadeRefeicoes() Integer
    }
    class Pedido {
        <<entidade>>
        -valorTotal: Decimal
        -dataPedido: DateTime
        -status: StatusPedido
        +Pedido(assinatura: Assinatura)
    }
    class Cardapio {
        <<entidade>>
        -nome: String
        +listarPratos(prefs: PreferenciaAlimentar[]) PratoPrincipal[]
    }
    class ItemCardapio {
        <<abstract>>
        -nome: String
        -foto: String
    }
    class PratoPrincipal {
        <<entidade>>
        +atende(prefs: PreferenciaAlimentar[]) boolean
    }
    TelaPreferencias "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "1" ColecaoPreferencias : consulta
    ControladorAssinatura "1" --> "1" ColecaoCardapios : consulta
    ControladorAssinatura "1" --> "0..1" Assinante : assinanteAtual
    ControladorAssinatura "1" --> "0..1" Assinatura : assinaturaAtual
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    ControladorAssinatura "1" --> "0..1" Cardapio : cardapioAtual
    ColecaoPreferencias "1" o-- "0..*" PreferenciaAlimentar : armazena
    ColecaoCardapios "1" o-- "0..*" Cardapio : armazena
    Assinante "0..*" --> "1..*" PreferenciaAlimentar : informa
    Assinatura "1" -- "1..*" Pedido : gera
    Assinatura "0..*" --> "1" Plano : plano
    Cardapio "0..*" o-- "1..*" ItemCardapio : oferece
    ItemCardapio <|-- PratoPrincipal
    PratoPrincipal "0..*" --> "1..*" PreferenciaAlimentar : atende a
    TelaPreferencias ..> PratoPrincipal : exibe
```

## 5. Métodos identificados no diagrama de sequência

| Classe | Métodos |
|---|---|
| TelaPreferencias | `+marcarPreferencias(preferencias: String[]) void`<br>`+continuar() void` |
| ControladorAssinatura | `+registrarPreferencias(idsPreferencias: int[]) void` |
| ColecaoPreferencias | `+buscarPorId(id: int) PreferenciaAlimentar` |
| ColecaoCardapios | `+obterCardapioVigente() Cardapio` |
| Assinante | `+adicionarPreferencia(pref: PreferenciaAlimentar) void` |
| Assinatura | `+gerarPedido() Pedido`<br>`+getPlano() Plano` |
| Plano | `+getQuantidadeRefeicoes() Integer` |
| Pedido | `+Pedido(assinatura: Assinatura)` |
| Cardapio | `+listarPratos(prefs: PreferenciaAlimentar[]) PratoPrincipal[]` |
| PratoPrincipal | `+atende(prefs: PreferenciaAlimentar[]) boolean` |

---
Anterior: [Cenário 2 - Selecionar Plano](Cen%C3%A1rio-2-%E2%80%90-Selecionar-Plano) | [Início](Home) | Próximo: [Cenário 4 - Montar Refeições e Revisar Pedido](Cen%C3%A1rio-4-%E2%80%90-Montar-Refei%C3%A7%C3%B5es-e-Revisar-Pedido)
