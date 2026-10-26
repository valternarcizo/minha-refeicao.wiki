# Cenário 2 - Selecionar Plano

**Caso de uso:** Assinar Plano de Refeições  
**Passos do caso de uso:** 5 e 6 do fluxo principal  
**Telas do protótipo:** Tela 3 - Seleção do Plano

## 1. Protótipo

| Tela 3 - Seleção do Plano |
|---|
| ![Tela 3](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/prototipo/tela-03.jpg) |

## 2. Estímulos do ator (Assinante)

- `selecionarPlano(plano)`: o assinante escolhe o plano Semanal, Quinzenal ou Mensal e confirma.

## 3. Diagrama de Sequência

O controlador busca o `Plano` escolhido na `ColecaoPlanos` e cria a `Assinatura`, que liga o assinante ao plano (é a classe associativa do modelo de domínio) e começa com o status `PENDENTE`. A própria assinatura define o dia de entrega a partir da frequência do plano. Por fim, o controlador busca as preferências alimentares para a Tela 4.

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
    C->>S: «cria» Assinatura(assinante: Assinante, plano: Plano)
    Note over S: status = PENDENTE
    S->>P: getFrequenciaEntrega(): String
    S->>S: definirDiaSemanaEntrega(frequencia: String): void
    C->>CPA: listarTodas(): PreferenciaAlimentar[]
    C-->>-T: preferencias: PreferenciaAlimentar[]
    T-->>A: exibe Tela 4 - Suas preferências
```

## 4. Diagrama de Classes de Projeto

```mermaid
classDiagram
    direction LR
    class TelaPlanos {
        <<fronteira>>
        +selecionarPlano(plano: String) void
    }
    class ControladorAssinatura {
        <<controle>>
        -assinanteAtual: Assinante
        -assinaturaAtual: Assinatura
        +selecionarPlano(planoId: int) void
    }
    class ColecaoPlanos {
        <<coleção>>
        -planos: Plano[]
        +buscarPorId(planoId: int) Plano
    }
    class ColecaoPreferencias {
        <<coleção>>
        -preferencias: PreferenciaAlimentar[]
        +listarTodas() PreferenciaAlimentar[]
    }
    class Plano {
        <<entidade>>
        -nome: String
        -quantidadeRefeicoes: Integer
        -frequenciaEntrega: String
        -valor: Decimal
        +getFrequenciaEntrega() String
    }
    class Assinatura {
        <<entidade>>
        -diaSemanaEntrega: String
        -dataPrimeiraEntrega: Date
        -renovacaoAutomatica: Boolean
        -status: StatusAssinatura
        +Assinatura(assinante: Assinante, plano: Plano)
        -definirDiaSemanaEntrega(frequencia: String) void
    }
    class StatusAssinatura {
        <<enumeration>>
        PENDENTE
        AGUARDANDO_PAGAMENTO
        ATIVA
        CANCELADA
    }
    class Assinante {
        <<entidade>>
        -celular: String
        -dataAceiteTermos: Date
    }
    class PreferenciaAlimentar {
        <<entidade>>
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
    Assinatura ..> StatusAssinatura : usa
    TelaPlanos ..> PreferenciaAlimentar : exibe
```

## 5. Métodos identificados no diagrama de sequência

| Classe | Métodos |
|---|---|
| TelaPlanos | `+selecionarPlano(plano: String) void` |
| ControladorAssinatura | `+selecionarPlano(planoId: int) void` |
| ColecaoPlanos | `+buscarPorId(planoId: int) Plano` |
| ColecaoPreferencias | `+listarTodas() PreferenciaAlimentar[]` |
| Plano | `+getFrequenciaEntrega() String` |
| Assinatura | `+Assinatura(assinante: Assinante, plano: Plano)`<br>`-definirDiaSemanaEntrega(frequencia: String) void` |

---
Anterior: [Cenário 1 - Identificar Assinante](Cen%C3%A1rio-1-%E2%80%90-Identificar-Assinante) | [Início](Home) | Próximo: [Cenário 3 - Informar Preferências Alimentares](Cen%C3%A1rio-3-%E2%80%90-Informar-Prefer%C3%AAncias-Alimentares)
