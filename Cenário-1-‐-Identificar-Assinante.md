# Cenário 1 - Identificar Assinante

**Caso de uso:** Assinar Plano de Refeições  
**Telas do protótipo:** Telas 1 e 2 – Identificação do Assinante e Validação do Código

## 1. Estímulos do ator (Assinante)

- `informarCelular(celular)` – o assinante informa o número de celular e solicita o código.
- `informarCodigo(codigo)` – o assinante digita o código recebido por SMS e confirma.

## 2. Diagrama de Sequência

O controlador busca o assinante pelo celular (cria um novo, se não existir), registra o aceite dos termos, o próprio `Assinante` gera o `CodigoConfirmacao` (Criador) e o `ServicoSMS` envia o código. Na validação, o `Assinante` delega a verificação ao seu código e, se válido, o controlador obtém os planos ativos da `ColecaoPlanos` para exibir a Tela 3.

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
        C->>Ass: «create» Assinante(celular: String)
        C->>CA: adicionar(a: Assinante): void
    end
    C->>Ass: registrarAceiteTermos(data: Date): void
    C->>Ass: gerarCodigoConfirmacao(): CodigoConfirmacao
    Ass->>Cod: «create» CodigoConfirmacao()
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
        C-->>T: false
        T-->>A: exibe mensagem de código inválido
    end
    deactivate C
```

## 3. Diagrama de Classes de Projeto

```mermaid
classDiagram
    direction LR
    class TelaIdentificacao {
        <<boundary>>
        +informarCelular(celular: String) void
        +informarCodigo(codigo: String) void
    }
    class ControladorAssinatura {
        <<control>>
        -assinanteAtual: Assinante
        +identificarAssinante(celular: String) void
        +validarCodigo(codigo: String) boolean
    }
    class ColecaoAssinantes {
        <<collection>>
        -assinantes: Assinante[]
        +buscarPorCelular(celular: String) Assinante
        +adicionar(a: Assinante) void
    }
    class ServicoSMS {
        <<service>>
        +enviarCodigo(celular: String, codigo: String) boolean
    }
    class ColecaoPlanos {
        <<collection>>
        -planos: Plano[]
        +listarPlanosAtivos() Plano[]
    }
    class Assinante {
        <<entity>>
        -celular: String
        -dataAceiteTermos: Date
        +Assinante(celular: String)
        +registrarAceiteTermos(data: Date) void
        +gerarCodigoConfirmacao() CodigoConfirmacao
        +validarCodigo(codigo: String) boolean
    }
    class CodigoConfirmacao {
        <<entity>>
        -codigo: String
        -dataEnvio: DateTime
        -confirmado: Boolean
        -numeroTentativas: Integer
        +CodigoConfirmacao()
        +verificar(codigo: String) boolean
        -registrarTentativa() void
    }
    class Plano {
        <<entity>>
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

## 4. Mapeamento dos métodos (diagrama de sequência → classe)

| Classe | Métodos |
|---|---|
| TelaIdentificacao | `+informarCelular(celular: String) void`<br>`+informarCodigo(codigo: String) void` |
| ControladorAssinatura | `+identificarAssinante(celular: String) void`<br>`+validarCodigo(codigo: String) boolean` |
| ColecaoAssinantes | `+buscarPorCelular(celular: String) Assinante`<br>`+adicionar(a: Assinante) void` |
| ServicoSMS | `+enviarCodigo(celular: String, codigo: String) boolean` |
| ColecaoPlanos | `+listarPlanosAtivos() Plano[]` |
| Assinante | `+Assinante(celular: String)`<br>`+registrarAceiteTermos(data: Date) void`<br>`+gerarCodigoConfirmacao() CodigoConfirmacao`<br>`+validarCodigo(codigo: String) boolean` |
| CodigoConfirmacao | `+CodigoConfirmacao()`<br>`+verificar(codigo: String) boolean`<br>`-registrarTentativa() void` |

---
[[Início|Home]] · [[Cenário 2 - Selecionar Plano]] ➡️
