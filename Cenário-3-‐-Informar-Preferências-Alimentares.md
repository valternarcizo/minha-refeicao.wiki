# Cenário 3 - Informar Preferências Alimentares

**Caso de uso:** Assinar Plano de Refeições  
**Telas do protótipo:** Tela 4 - Preferências Alimentares

## 1. Estímulos do ator (Assinante)

- `marcarPreferencias(preferencias)`: o assinante marca Tradicional, Vegetariana e/ou Sem lactose.
- `continuar()`: o assinante confirma as preferências.

## 2. Diagrama de Sequência

Cada preferência marcada é buscada na `ColecaoPreferencias` e adicionada ao `Assinante`. Em seguida a `Assinatura` cria o `Pedido`. O controlador pega o `Cardapio` vigente, que devolve apenas os pratos principais que atendem às preferências do assinante.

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
    C->>CC: obterCardapioVigente(): Cardapio
    C->>Car: listarPratos(prefs: PreferenciaAlimentar[]): PratoPrincipal[]
    loop para cada prato do cardápio
        Car->>PP: atende(prefs: PreferenciaAlimentar[]): boolean
    end
    C-->>-T: pratos: PratoPrincipal[]
    T-->>A: exibe Tela 5 - Escolha seus pratos
```

## 3. Diagrama de Classes de Projeto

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
        -status: String
        +gerarPedido() Pedido
    }
    class Pedido {
        <<entidade>>
        -valorTotal: Decimal
        -dataPedido: DateTime
        -status: String
        +Pedido(assinatura: Assinatura)
    }
    class Cardapio {
        <<entidade>>
        -nome: String
        +listarPratos(prefs: PreferenciaAlimentar[]) PratoPrincipal[]
    }
    class PratoPrincipal {
        <<entidade>>
        -nome: String
        -foto: String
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
    Assinante "0..*" --> "1..*" PreferenciaAlimentar : escolhe
    Assinatura "1" -- "1..*" Pedido : gera
    Cardapio "0..*" o-- "1..*" PratoPrincipal : oferece
    PratoPrincipal "0..*" --> "1..*" PreferenciaAlimentar : atende a
    TelaPreferencias ..> PratoPrincipal : exibe
```

## 4. Métodos identificados no diagrama de sequência

| Classe | Métodos |
|---|---|
| TelaPreferencias | `+marcarPreferencias(preferencias: String[]) void`<br>`+continuar() void` |
| ControladorAssinatura | `+registrarPreferencias(idsPreferencias: int[]) void` |
| ColecaoPreferencias | `+buscarPorId(id: int) PreferenciaAlimentar` |
| ColecaoCardapios | `+obterCardapioVigente() Cardapio` |
| Assinante | `+adicionarPreferencia(pref: PreferenciaAlimentar) void` |
| Assinatura | `+gerarPedido() Pedido` |
| Pedido | `+Pedido(assinatura: Assinatura)` |
| Cardapio | `+listarPratos(prefs: PreferenciaAlimentar[]) PratoPrincipal[]` |
| PratoPrincipal | `+atende(prefs: PreferenciaAlimentar[]) boolean` |

---
Anterior: [Cenário 2 - Selecionar Plano](Cen%C3%A1rio-2-%E2%80%90-Selecionar-Plano) | [Início](Home) | Próximo: [Cenário 4 - Montar Refeições e Revisar Pedido](Cen%C3%A1rio-4-%E2%80%90-Montar-Refei%C3%A7%C3%B5es-e-Revisar-Pedido)
