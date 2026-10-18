# Cenário 2 - Selecionar Plano

**Caso de uso:** Assinar Plano de Refeições  
**Telas do protótipo:** Tela 3 – Seleção do Plano

## 1. Estímulos do ator (Assinante)

- `selecionarPlano(plano)` – o assinante escolhe Semanal, Quinzenal ou Mensal.

## 2. Diagrama de Sequência

O controlador recupera o `Plano` na `ColecaoPlanos` e cria a `Assinatura` (classe associativa entre Assinante e Plano). A assinatura define o dia de entrega a partir da frequência do plano. Em seguida o controlador lista as preferências alimentares para a Tela 4.

```mermaid
sequenceDiagram
    title Cenário 2 - Selecionar Plano (Tela 3)
    actor A as Assinante
    participant T as :TelaPlanos
    participant C as :ControladorAssinatura
    participant CP as :ColecaoPlanos
    participant P as p: Plano
    participant S as s: Assinatura
    participant CPA as :ColecaoPreferencias

    A->>T: selecionarPlano("Mensal - 20 refeições")
    T->>+C: selecionarPlano(planoId: int): void
    C->>CP: buscarPorId(planoId: int): Plano
    C->>S: «create» Assinatura(assinante: Assinante, plano: Plano)
    S->>P: getFrequenciaEntrega(): String
    S->>S: definirDiaSemanaEntrega(frequencia: String): void
    C->>CPA: listarTodas(): PreferenciaAlimentar[]
    C-->>-T: preferencias: PreferenciaAlimentar[]
    T-->>A: exibe Tela 4 - Suas preferências
```

## 3. Diagrama de Classes de Projeto

```mermaid
classDiagram
    direction LR
    class TelaPlanos {
        <<boundary>>
        +selecionarPlano(plano: String) void
    }
    class ControladorAssinatura {
        <<control>>
        -assinanteAtual: Assinante
        -assinaturaAtual: Assinatura
        +selecionarPlano(planoId: int) void
    }
    class ColecaoPlanos {
        <<collection>>
        -planos: Plano[]
        +buscarPorId(planoId: int) Plano
    }
    class ColecaoPreferencias {
        <<collection>>
        -preferencias: PreferenciaAlimentar[]
        +listarTodas() PreferenciaAlimentar[]
    }
    class Plano {
        <<entity>>
        -nome: String
        -quantidadeRefeicoes: Integer
        -frequenciaEntrega: String
        -valor: Decimal
        +getFrequenciaEntrega() String
    }
    class Assinatura {
        <<entity>>
        -diaSemanaEntrega: String
        -dataPrimeiraEntrega: Date
        -renovacaoAutomatica: Boolean
        -status: String
        +Assinatura(assinante: Assinante, plano: Plano)
        -definirDiaSemanaEntrega(frequencia: String) void
    }
    class Assinante {
        <<entity>>
        -celular: String
        -dataAceiteTermos: Date
    }
    class PreferenciaAlimentar {
        <<entity>>
        -nome: String
        -descricao: String
    }
    TelaPlanos "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "1" ColecaoPlanos : consulta
    ControladorAssinatura "1" --> "1" ColecaoPreferencias : consulta
    ControladorAssinatura "1" --> "0..1" Assinatura : assinaturaAtual
    ControladorAssinatura "1" --> "0..1" Assinante : assinanteAtual
    ColecaoPlanos "1" o-- "0..*" Plano : armazena
    ColecaoPreferencias "1" o-- "0..*" PreferenciaAlimentar : armazena
    Assinatura "0..*" --> "1" Assinante : assinante
    Assinatura "0..*" --> "1" Plano : plano
    TelaPlanos ..> PreferenciaAlimentar : exibe
```

## 4. Mapeamento dos métodos (diagrama de sequência → classe)

| Classe | Métodos |
|---|---|
| TelaPlanos | `+selecionarPlano(plano: String) void` |
| ControladorAssinatura | `+selecionarPlano(planoId: int) void` |
| ColecaoPlanos | `+buscarPorId(planoId: int) Plano` |
| ColecaoPreferencias | `+listarTodas() PreferenciaAlimentar[]` |
| Plano | `+getFrequenciaEntrega() String` |
| Assinatura | `+Assinatura(assinante: Assinante, plano: Plano)`<br>`-definirDiaSemanaEntrega(frequencia: String) void` |

---
⬅️ [[Cenário 1 - Identificar Assinante]] · [[Início|Home]] · [[Cenário 3 - Informar Preferências Alimentares]] ➡️
