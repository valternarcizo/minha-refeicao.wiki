# Cenário 1 - Identificar Assinante

**Caso de uso:** Assinar Plano de Refeições  
**Passos do caso de uso:** 1 a 5 do fluxo principal e FA1 - Código de confirmação inválido  
**Telas do protótipo:** Telas 1 e 2 - Identificação do Assinante e Validação do Código

## 1. Protótipo

| Tela 1 - Identificação do Assinante | Tela 2 - Validação do Código |
|---|---|
| ![Tela 1](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/prototipo/tela-01.jpg) | ![Tela 2](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/prototipo/tela-02.jpg) |

## 2. Estímulos do ator (Assinante)

- `informarCelular(celular)`: o assinante informa o número de celular e pede o envio do código.
- `informarCodigo(codigo)`: o assinante digita o código recebido por SMS e confirma.

## 3. Diagrama de Sequência

O controlador procura o assinante pelo celular e, se ele ainda não existir, cria um novo e o guarda na coleção. Depois registra o aceite dos termos, pede ao `Assinante` que gere o `CodigoConfirmacao` e usa o `ServicoSMS` para enviar o código. Na validação, o `Assinante` repassa a verificação para o seu código, que conta as tentativas. Se o código estiver correto, o controlador busca os planos ativos para montar a Tela 3. Se estiver errado, o assinante pode tentar de novo; na terceira tentativa inválida o código é encerrado e o sistema pede o envio de um novo código (FA1).

```mermaid
sequenceDiagram
    title Cenário 1 - Identificar Assinante (Telas 1 e 2)
    actor A as Assinante
    participant T as :TelaIdentificacao
    participant C as :ControladorAssinatura
    participant CA as :ColecaoAssinantes
    participant Ass as a: Assinante
    participant Cod as cod: CodigoConfirmacao
    participant SMS as :ServicoSMS
    participant CP as :ColecaoPlanos

    A->>T: informarCelular("(11) 99999-9999")
    T->>+C: identificarAssinante(celular: String): void
    C->>CA: buscarPorCelular(celular: String): Assinante
    alt assinante não cadastrado
        C->>Ass: «cria» Assinante(celular: String)
        C->>CA: adicionar(a: Assinante): void
    end
    C->>Ass: registrarAceiteTermos(data: Date): void
    C->>Ass: gerarCodigoConfirmacao(): CodigoConfirmacao
    Ass->>Cod: «cria» CodigoConfirmacao()
    C->>SMS: enviarCodigo(celular: String, codigo: String): boolean
    C-->>-T: código enviado
    T-->>A: exibe Tela 2 - Verifique seu celular

    A->>T: informarCodigo("4827")
    T->>+C: validarCodigo(codigo: String): boolean
    C->>Ass: validarCodigo(codigo: String): boolean
    Ass->>Cod: verificar(codigo: String): boolean
    Cod->>Cod: registrarTentativa(): void
    alt código válido
        C->>CP: listarPlanosAtivos(): Plano[]
        C-->>T: planos: Plano[]
        T-->>A: exibe Tela 3 - Escolha seu plano
    else código inválido
        C->>Ass: tentativasEsgotadas(): boolean
        Ass->>Cod: tentativasEsgotadas(): boolean
        alt numeroTentativas < 3
            C-->>T: false
            T-->>A: informa que o código não é válido e permite tentar novamente
        else numeroTentativas = 3
            C->>Ass: encerrarCodigo(): void
            Ass->>Cod: invalidar(): void
            C-->>T: false
            T-->>A: encerra a validação e solicita o envio de um novo código
        end
    end
    deactivate C
```

## 4. Diagrama de Classes de Projeto

```mermaid
classDiagram
    direction LR
    class TelaIdentificacao {
        <<fronteira>>
        +informarCelular(celular: String) void
        +informarCodigo(codigo: String) void
    }
    class ControladorAssinatura {
        <<controle>>
        -assinanteAtual: Assinante
        +identificarAssinante(celular: String) void
        +validarCodigo(codigo: String) boolean
    }
    class ColecaoAssinantes {
        <<coleção>>
        -assinantes: Assinante[]
        +buscarPorCelular(celular: String) Assinante
        +adicionar(a: Assinante) void
    }
    class ServicoSMS {
        <<serviço>>
        +enviarCodigo(celular: String, codigo: String) boolean
    }
    class ColecaoPlanos {
        <<coleção>>
        -planos: Plano[]
        +listarPlanosAtivos() Plano[]
    }
    class Assinante {
        <<entidade>>
        -celular: String
        -dataAceiteTermos: Date
        +Assinante(celular: String)
        +registrarAceiteTermos(data: Date) void
        +gerarCodigoConfirmacao() CodigoConfirmacao
        +validarCodigo(codigo: String) boolean
        +tentativasEsgotadas() boolean
        +encerrarCodigo() void
    }
    class CodigoConfirmacao {
        <<entidade>>
        -MAX_TENTATIVAS: Integer = 3$
        -codigo: String
        -dataEnvio: DateTime
        -confirmado: Boolean
        -numeroTentativas: Integer
        +CodigoConfirmacao()
        +verificar(codigo: String) boolean
        -registrarTentativa() void
        +tentativasEsgotadas() boolean
        +invalidar() void
    }
    class Plano {
        <<entidade>>
        -nome: String
        -quantidadeRefeicoes: Integer
        -frequenciaEntrega: String
        -valor: Decimal
    }
    TelaIdentificacao "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "1" ColecaoAssinantes : consulta
    ControladorAssinatura "1" --> "1" ServicoSMS : envia por
    ControladorAssinatura "1" --> "1" ColecaoPlanos : consulta
    ControladorAssinatura "1" --> "0..1" Assinante : assinanteAtual
    ColecaoAssinantes "1" o-- "0..*" Assinante : armazena
    Assinante "1" --> "0..*" CodigoConfirmacao : recebe
    ColecaoPlanos "1" o-- "0..*" Plano : armazena
    TelaIdentificacao ..> Plano : exibe
```

## 5. Métodos identificados no diagrama de sequência

| Classe | Métodos |
|---|---|
| TelaIdentificacao | `+informarCelular(celular: String) void`<br>`+informarCodigo(codigo: String) void` |
| ControladorAssinatura | `+identificarAssinante(celular: String) void`<br>`+validarCodigo(codigo: String) boolean` |
| ColecaoAssinantes | `+buscarPorCelular(celular: String) Assinante`<br>`+adicionar(a: Assinante) void` |
| ServicoSMS | `+enviarCodigo(celular: String, codigo: String) boolean` |
| ColecaoPlanos | `+listarPlanosAtivos() Plano[]` |
| Assinante | `+Assinante(celular: String)`<br>`+registrarAceiteTermos(data: Date) void`<br>`+gerarCodigoConfirmacao() CodigoConfirmacao`<br>`+validarCodigo(codigo: String) boolean`<br>`+tentativasEsgotadas() boolean`<br>`+encerrarCodigo() void` |
| CodigoConfirmacao | `+CodigoConfirmacao()`<br>`+verificar(codigo: String) boolean`<br>`-registrarTentativa() void`<br>`+tentativasEsgotadas() boolean`<br>`+invalidar() void` |

## 6. Fluxos alternativos tratados

- **FA1 - Código de confirmação inválido:** fragmento `alt [código inválido]`. Com menos de 3 tentativas o assinante tenta novamente; na terceira tentativa inválida o código é invalidado e o sistema pede o envio de um novo código. O limite fica na constante `MAX_TENTATIVAS` de `CodigoConfirmacao`, que é quem conta as tentativas (Especialista na Informação).

## 7. Autoavaliação (checklist)

Checklist de autoavaliação da Entrega 3 preenchido para este cenário. Arquivo: [Checklist_Autoavaliacao_Cenario_1.docx](https://github.com/valternarcizo/minha-refeicao/blob/main/docs/autoavaliacao/Checklist_Autoavaliacao_Cenario_1.docx)

| Critério | Verificação | Autoavaliação | Evidência nesta página |
|---|---|:-:|---|
| 1. Estímulos do ator e respostas do sistema (1,0) | Cada ação do ator prevista no cenário aparece como mensagem ou interação correspondente. | Sim | Seções 2 e 3 |
|  | O sistema responde a cada estímulo, inclusive nas condições de erro previstas. | Sim | Seção 3: retornos à tela |
|  | As interações estão na ordem do cenário de uso e correspondem ao protótipo. | Sim | Seções 1 e 3 |
| 2. Objetos envolvidos na resposta aos estímulos (2,0) | As lifelines representam instâncias/objetos pertinentes ao cenário, com nomes e tipos claros. | Sim | Seção 3: lifelines |
|  | Foram identificados objetos de interface (boundary), controle (control) e domínio (entity), quando necessários. | Sim | Seção 4: estereótipos |
|  | Cada objeto tem uma responsabilidade justificável; não há objetos supérfluos. | Sim | Seção 4 |
|  | Integrações externas previstas no cenário estão representadas (ex.: operadora de cartão). | Sim | Seção 3: :ServicoSMS |
| 3. Distribuição das responsabilidades entre objetos (2,0) | A interface recebe interações do ator, sem concentrar regras de negócio indevidamente. | Sim | Seção 3: telas só repassam |
|  | Objetos de controle coordenam o fluxo e delegam responsabilidades adequadamente. | Sim | Seção 3: ControladorAssinatura |
|  | Objetos de domínio executam responsabilidades coerentes com seus dados. | Sim | Seção 5: métodos por classe |
|  | Não há um único objeto realizando todas as operações do cenário. | Sim | Seções 3 e 5 |
| 4. Mensagens e assinaturas de métodos (2,0) | As mensagens têm nomes de operações significativos e verbos adequados. | Sim | Seção 3 |
|  | As assinaturas apresentam parâmetros e tipos coerentes quando necessários. | Sim | Seção 3: metodo(p: Tipo): Retorno |
|  | Retornos e resultados relevantes são claros e consistentes com as mensagens. | Sim | Seção 3: retornos tracejados |
|  | Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | Sim | Seção 3: alt |
|  | Os fluxos alternativos e de exceção do cenário foram contemplados. | Sim | Seção 6: FA1 (alt aninhado) |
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

- [x] Validação de celular e código SMS, inclusive código inválido e limite de tentativas.

**Conferência da publicação:** seção da Wiki por cenário, protótipo e diagramas na mesma versão, consistência entre os diagramas e link acessível. ✔

---
[Início](Home) | Próximo: [Cenário 2 - Selecionar Plano](Cen%C3%A1rio-2-%E2%80%90-Selecionar-Plano)
