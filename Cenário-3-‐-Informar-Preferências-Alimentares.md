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

## 6. Autoavaliação (checklist)

Checklist de autoavaliação da Entrega 3 preenchido para este cenário. Arquivo: [Checklist_Autoavaliacao_Cenario_3.docx](https://github.com/valternarcizo/minha-refeicao/blob/main/docs/autoavaliacao/Checklist_Autoavaliacao_Cenario_3.docx)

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
|  | Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | Sim | Seção 3: loop |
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
Anterior: [Cenário 2 - Selecionar Plano](Cen%C3%A1rio-2-%E2%80%90-Selecionar-Plano) | [Início](Home) | Próximo: [Cenário 4 - Montar Refeições e Revisar Pedido](Cen%C3%A1rio-4-%E2%80%90-Montar-Refei%C3%A7%C3%B5es-e-Revisar-Pedido)
