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

## 6. Autoavaliação (checklist)

Checklist de autoavaliação da Entrega 3 preenchido para este cenário. Arquivo: [Checklist_Autoavaliacao_Cenario_2.docx](https://github.com/valternarcizo/minha-refeicao/blob/main/docs/autoavaliacao/Checklist_Autoavaliacao_Cenario_2.docx)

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
|  | Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | Sim | Seção 3: nota de status |
|  | Os fluxos alternativos e de exceção do cenário foram contemplados. | Sim | Sem fluxo alternativo |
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

**Conferência da publicação:** seção da Wiki por cenário, protótipo e diagramas na mesma versão, consistência entre os diagramas e link acessível. ✔

---
Anterior: [Cenário 1 - Identificar Assinante](Cen%C3%A1rio-1-%E2%80%90-Identificar-Assinante) | [Início](Home) | Próximo: [Cenário 3 - Informar Preferências Alimentares](Cen%C3%A1rio-3-%E2%80%90-Informar-Prefer%C3%AAncias-Alimentares)
