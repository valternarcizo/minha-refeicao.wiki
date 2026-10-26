# Diagrama de Classes de Projeto Consolidado

Este diagrama junta todas as classes, métodos e relacionamentos dos seis cenários do caso de uso **Assinar Plano de Refeições**. Ele está alinhado com a versão revisada do [Diagrama de Classes de Domínio](N1-%E2%80%90-Entrega-2-%E2%80%90-Diagrama-de-Classes-de-Dom%C3%ADnio): `ItemPedido` e `ItemCardapio`, pagamento da `Assinatura`, `OperadoraCartao` e enumerações de status.

```mermaid
classDiagram
    direction LR
    class TelaIdentificacao {
        <<fronteira>>
        +informarCelular(celular: String) void
        +informarCodigo(codigo: String) void
    }
    class TelaPlanos {
        <<fronteira>>
        +selecionarPlano(plano: String) void
    }
    class TelaPreferencias {
        <<fronteira>>
        +marcarPreferencias(preferencias: String[]) void
        +continuar() void
    }
    class TelaMontagemPedido {
        <<fronteira>>
        +selecionarPratos(pratos: String[]) void
        +selecionarAcompanhamentos(itens: String[]) void
        +selecionarSobremesas(itens: String[]) void
        +confirmarResumo() void
    }
    class TelaEndereco {
        <<fronteira>>
        +informarCEP(cep: String) void
        +informarNumeroComplemento(numero: String, complemento: String) void
        +continuar() void
    }
    class TelaPagamento {
        <<fronteira>>
        +informarDadosCartao(numero: String, nome: String, validade: String, cvv: String) void
        +finalizarAssinatura() void
        +cancelar() void
    }
    class ControladorAssinatura {
        <<controle>>
        -assinanteAtual: Assinante
        -assinaturaAtual: Assinatura
        -pedidoAtual: Pedido
        -cardapioAtual: Cardapio
        -enderecoAtual: EnderecoEntrega
        +identificarAssinante(celular: String) void
        +validarCodigo(codigo: String) boolean
        +selecionarPlano(planoId: int) void
        +registrarPreferencias(idsPreferencias: int[]) void
        +selecionarPratos(idsPratos: int[]) boolean
        +selecionarAcompanhamentos(ids: int[]) void
        +selecionarSobremesas(ids: int[]) Pedido
        +informarCEP(cep: String) EnderecoEntrega
        +confirmarEndereco(numero: String, complemento: String) Decimal
        +finalizarAssinatura(numero: String, nomeTitular: String, validade: String, cvv: String) Protocolo
        +cancelarAssinatura() void
    }
    class ColecaoAssinantes {
        <<coleção>>
        -assinantes: Assinante[]
        +buscarPorCelular(celular: String) Assinante
        +adicionar(a: Assinante) void
    }
    class ColecaoPlanos {
        <<coleção>>
        -planos: Plano[]
        +listarPlanosAtivos() Plano[]
        +buscarPorId(planoId: int) Plano
    }
    class ColecaoPreferencias {
        <<coleção>>
        -preferencias: PreferenciaAlimentar[]
        +listarTodas() PreferenciaAlimentar[]
        +buscarPorId(id: int) PreferenciaAlimentar
    }
    class ColecaoCardapios {
        <<coleção>>
        -cardapios: Cardapio[]
        +obterCardapioVigente() Cardapio
    }
    class ColecaoAssinaturas {
        <<coleção>>
        -assinaturas: Assinatura[]
        +adicionar(s: Assinatura) void
    }
    class ServicoSMS {
        <<serviço>>
        +enviarCodigo(celular: String, codigo: String) boolean
    }
    class ServicoConsultaCEP {
        <<serviço>>
        +preencherEndereco(endereco: EnderecoEntrega) boolean
    }
    class ProcessadorPagamento {
        <<processador>>
        +processar(pag: Pagamento) boolean
    }
    class GeradorProtocolo {
        <<serviço>>
        +gerarNumero()$ String
    }
    class OperadoraCartao {
        <<sistema externo>>
        +autorizar(cartao: CartaoCredito, valor: Decimal) String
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
        +adicionarPreferencia(pref: PreferenciaAlimentar) void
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
        +getFrequenciaEntrega() String
        +getQuantidadeRefeicoes() Integer
        +getValor() Decimal
    }
    class Assinatura {
        <<entidade>>
        -diaSemanaEntrega: String
        -dataPrimeiraEntrega: Date
        -renovacaoAutomatica: Boolean
        -status: StatusAssinatura
        +Assinatura(assinante: Assinante, plano: Plano)
        -definirDiaSemanaEntrega(frequencia: String) void
        +gerarPedido() Pedido
        +getPlano() Plano
        +aguardarPagamento() void
        +registrarPagamento(valor: Decimal, cartao: CartaoCredito) Pagamento
        +ativar() void
        -calcularDataPrimeiraEntrega() Date
        +gerarProtocolo() Protocolo
        +cancelar() void
    }
    class PreferenciaAlimentar {
        <<entidade>>
        -nome: String
        -descricao: String
    }
    class Cardapio {
        <<entidade>>
        -nome: String
        +listarPratos(prefs: PreferenciaAlimentar[]) PratoPrincipal[]
        +buscarItem(id: int) ItemCardapio
        +listarAcompanhamentos() Acompanhamento[]
        +listarSobremesas() Sobremesa[]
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
    class Acompanhamento {
        <<entidade>>
    }
    class Sobremesa {
        <<entidade>>
    }
    class Pedido {
        <<entidade>>
        -valorTotal: Decimal
        -dataPedido: DateTime
        -status: StatusPedido
        +Pedido(assinatura: Assinatura)
        +cabeNoPlano(quantidade: int) boolean
        +adicionarItem(item: ItemCardapio, quantidade: int) void
        +calcularValorTotal() Decimal
        +definirEndereco(endereco: EnderecoEntrega) void
        +getValorTotal() Decimal
        +aprovar() void
    }
    class ItemPedido {
        <<entidade>>
        -quantidade: Integer
        +ItemPedido(item: ItemCardapio, quantidade: int)
    }
    class EnderecoEntrega {
        <<entidade>>
        -cep: String
        -rua: String
        -numero: String
        -complemento: String [0..1]
        -bairro: String
        -cidade: String
        -estado: String
        +EnderecoEntrega(cep: String)
        +definirLogradouro(rua: String, bairro: String, cidade: String, estado: String) void
        +completar(numero: String, complemento: String) void
        +validar() boolean
    }
    class Pagamento {
        <<entidade>>
        -valor: Decimal
        -dataPagamento: DateTime
        -codigoAutorizacao: String [0..1]
        -status: StatusPagamento
        +Pagamento(valor: Decimal, cartao: CartaoCredito)
        +aprovar(codigoAutorizacao: String) void
        +recusar() void
    }
    class CartaoCredito {
        <<entidade>>
        -numero: String
        -nomeTitular: String
        -validade: String
        -cvv: String
        -bandeira: String
        +CartaoCredito(numero: String, nomeTitular: String, validade: String, cvv: String)
        -identificarBandeira() String
    }
    class Protocolo {
        <<entidade>>
        -numero: String
        -dataEmissao: DateTime
        +Protocolo(numero: String)
    }
    class StatusAssinatura {
        <<enumeration>>
        PENDENTE
        AGUARDANDO_PAGAMENTO
        ATIVA
        CANCELADA
    }
    class StatusPedido {
        <<enumeration>>
        EM_MONTAGEM
        APROVADO
        ENTREGUE
    }
    class StatusPagamento {
        <<enumeration>>
        PENDENTE
        APROVADO
        RECUSADO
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
    TelaPlanos "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "1" ColecaoPreferencias : consulta
    ControladorAssinatura "1" --> "0..1" Assinatura : assinaturaAtual
    ColecaoPreferencias "1" o-- "0..*" PreferenciaAlimentar : armazena
    Assinatura "0..*" --> "1" Assinante : assinante
    Assinatura "0..*" --> "1" Plano : plano
    Assinatura ..> StatusAssinatura : usa
    TelaPlanos ..> PreferenciaAlimentar : exibe
    TelaPreferencias "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "1" ColecaoCardapios : consulta
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    ControladorAssinatura "1" --> "0..1" Cardapio : cardapioAtual
    ColecaoCardapios "1" o-- "0..*" Cardapio : armazena
    Assinante "0..*" --> "1..*" PreferenciaAlimentar : informa
    Assinatura "1" -- "1..*" Pedido : gera
    Cardapio "0..*" o-- "1..*" ItemCardapio : oferece
    ItemCardapio <|-- PratoPrincipal
    PratoPrincipal "0..*" --> "1..*" PreferenciaAlimentar : atende a
    TelaPreferencias ..> PratoPrincipal : exibe
    TelaMontagemPedido "1" --> "1" ControladorAssinatura : solicita
    ItemCardapio <|-- Acompanhamento
    ItemCardapio <|-- Sobremesa
    Pedido "1" *-- "1..*" ItemPedido : contém
    ItemPedido "0..*" --> "1" ItemCardapio : refere-se a
    TelaMontagemPedido ..> Pedido : exibe resumo
    TelaEndereco "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "1" ServicoConsultaCEP : consulta
    ControladorAssinatura "1" --> "0..1" EnderecoEntrega : enderecoAtual
    Pedido "0..*" --> "1" EnderecoEntrega : é entregue em
    ServicoConsultaCEP ..> EnderecoEntrega : preenche
    TelaEndereco ..> EnderecoEntrega : exibe
    TelaPagamento "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "1" ProcessadorPagamento : usa
    ControladorAssinatura "1" --> "1" ColecaoAssinaturas : registra em
    ControladorAssinatura ..> CartaoCredito : cria
    ProcessadorPagamento "1" --> "1" OperadoraCartao : autoriza com
    ProcessadorPagamento ..> Pagamento : processa
    Assinatura "1" --> "0..*" Pagamento : é paga por
    Pagamento "0..*" --> "1" CartaoCredito : utiliza
    Assinatura "1" --> "0..1" Protocolo : gera
    Assinatura ..> GeradorProtocolo : usa
    ColecaoAssinaturas "1" o-- "0..*" Assinatura : armazena
    TelaPagamento ..> Protocolo : exibe
    Pedido ..> StatusPedido : usa
    Pagamento ..> StatusPagamento : usa
```

## Estereótipos

| Estereótipo | Classes |
|---|---|
| «fronteira» | `TelaIdentificacao`, `TelaPlanos`, `TelaPreferencias`, `TelaMontagemPedido`, `TelaEndereco`, `TelaPagamento` |
| «controle» | `ControladorAssinatura` |
| «coleção» | `ColecaoAssinantes`, `ColecaoPlanos`, `ColecaoPreferencias`, `ColecaoCardapios`, `ColecaoAssinaturas` |
| «serviço» / «processador» | `ServicoSMS`, `ServicoConsultaCEP`, `GeradorProtocolo`, `ProcessadorPagamento` |
| «sistema externo» | `OperadoraCartao` (ator secundário do caso de uso) |
| «entidade» | `Assinante`, `CodigoConfirmacao`, `Plano`, `Assinatura`, `PreferenciaAlimentar`, `Cardapio`, `ItemCardapio` e subclasses, `Pedido`, `ItemPedido`, `EnderecoEntrega`, `Pagamento`, `CartaoCredito`, `Protocolo` |
| «enumeration» | `StatusAssinatura`, `StatusPedido`, `StatusPagamento` |

## Ciclo de status

| Passo do caso de uso | Assinatura | Pedido | Pagamento |
|---|---|---|---|
| Plano selecionado (Cenário 2) | `PENDENTE` | - | - |
| Pedido criado (Cenário 3) | `PENDENTE` | `EM_MONTAGEM` | - |
| Endereço armazenado (Cenário 5) | `AGUARDANDO_PAGAMENTO` | `EM_MONTAGEM` | - |
| Pagamento autorizado (Cenário 6) | `ATIVA` | `APROVADO` | `APROVADO` |
| Pagamento não autorizado (FA3) | `AGUARDANDO_PAGAMENTO` | `EM_MONTAGEM` | `RECUSADO` |
| Assinante desiste (FA3) | `CANCELADA` | `EM_MONTAGEM` | `RECUSADO` |

---
Anterior: [Cenário 6 - Realizar Pagamento e Confirmar Assinatura](Cen%C3%A1rio-6-%E2%80%90-Realizar-Pagamento-e-Confirmar-Assinatura) | [Início](Home)
