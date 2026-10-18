# Diagrama de Classes de Projeto Consolidado

Este diagrama junta todas as classes, métodos e relacionamentos dos seis cenários do caso de uso **Assinar Plano de Refeições**.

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
    }
    class ControladorAssinatura {
        <<controle>>
        -assinanteAtual: Assinante
        -assinaturaAtual: Assinatura
        -pedidoAtual: Pedido
        -cardapioAtual: Cardapio
        +identificarAssinante(celular: String) void
        +validarCodigo(codigo: String) boolean
        +selecionarPlano(planoId: int) void
        +registrarPreferencias(idsPreferencias: int[]) void
        +selecionarPratos(idsPratos: int[]) void
        +selecionarAcompanhamentos(ids: int[]) void
        +selecionarSobremesas(ids: int[]) Pedido
        +confirmarPedido() void
        +informarCEP(cep: String) EnderecoEntrega
        +confirmarEndereco(numero: String, complemento: String) Decimal
        +finalizarAssinatura(numero: String, nomeTitular: String, validade: String, cvv: String) Protocolo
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
        +preencherEndereco(endereco: EnderecoEntrega) void
    }
    class ProcessadorPagamento {
        <<processador>>
        +processar(pag: Pagamento) boolean
    }
    class OperadoraCartao {
        <<sistema externo>>
        +autorizar(cartao: CartaoCredito, valor: Decimal) boolean
    }
    class GeradorProtocolo {
        <<serviço>>
        +gerarNumero()$ String
    }
    class Assinante {
        <<entidade>>
        -celular: String
        -dataAceiteTermos: Date
        +Assinante(celular: String)
        +registrarAceiteTermos(data: Date) void
        +gerarCodigoConfirmacao() CodigoConfirmacao
        +validarCodigo(codigo: String) boolean
        +adicionarPreferencia(pref: PreferenciaAlimentar) void
    }
    class CodigoConfirmacao {
        <<entidade>>
        -codigo: String
        -dataEnvio: DateTime
        -confirmado: Boolean
        -numeroTentativas: Integer
        +CodigoConfirmacao()
        +verificar(codigo: String) boolean
        -registrarTentativa() void
    }
    class Plano {
        <<entidade>>
        -nome: String
        -quantidadeRefeicoes: Integer
        -frequenciaEntrega: String
        -valor: Decimal
        +getFrequenciaEntrega() String
        +getValor() Decimal
    }
    class Assinatura {
        <<entidade>>
        -diaSemanaEntrega: String
        -dataPrimeiraEntrega: Date
        -renovacaoAutomatica: Boolean
        -status: String
        +Assinatura(assinante: Assinante, plano: Plano)
        -definirDiaSemanaEntrega(frequencia: String) void
        +gerarPedido() Pedido
        +getPlano() Plano
        +ativar() void
        -calcularDataPrimeiraEntrega() Date
        +gerarProtocolo() Protocolo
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
        +buscarPrato(id: int) PratoPrincipal
        +listarAcompanhamentos() Acompanhamento[]
        +buscarAcompanhamento(id: int) Acompanhamento
        +listarSobremesas() Sobremesa[]
        +buscarSobremesa(id: int) Sobremesa
    }
    class PratoPrincipal {
        <<entidade>>
        -nome: String
        -foto: String
        +atende(prefs: PreferenciaAlimentar[]) boolean
    }
    class Acompanhamento {
        <<entidade>>
        -nome: String
        -foto: String
    }
    class Sobremesa {
        <<entidade>>
        -nome: String
        -foto: String
    }
    class Pedido {
        <<entidade>>
        -valorTotal: Decimal
        -dataPedido: DateTime
        -status: String
        +Pedido(assinatura: Assinatura)
        +adicionarPrato(prato: PratoPrincipal) void
        +adicionarAcompanhamento(acomp: Acompanhamento) void
        +adicionarSobremesa(sobremesa: Sobremesa) void
        +calcularValorTotal() Decimal
        +confirmar() void
        +criarEndereco(cep: String) EnderecoEntrega
        +completarEndereco(numero: String, complemento: String) void
        +getValorTotal() Decimal
        +registrarPagamento(cartao: CartaoCredito) Pagamento
        +marcarComoPago() void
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
        -status: String
        +Pagamento(valor: Decimal, cartao: CartaoCredito)
        +aprovar() void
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
    TelaIdentificacao "1" --> "1" ControladorAssinatura : solicita
    TelaPlanos "1" --> "1" ControladorAssinatura : solicita
    TelaPreferencias "1" --> "1" ControladorAssinatura : solicita
    TelaMontagemPedido "1" --> "1" ControladorAssinatura : solicita
    TelaEndereco "1" --> "1" ControladorAssinatura : solicita
    TelaPagamento "1" --> "1" ControladorAssinatura : solicita
    ControladorAssinatura "1" --> "1" ColecaoAssinantes : consulta
    ControladorAssinatura "1" --> "1" ColecaoPlanos : consulta
    ControladorAssinatura "1" --> "1" ColecaoPreferencias : consulta
    ControladorAssinatura "1" --> "1" ColecaoCardapios : consulta
    ControladorAssinatura "1" --> "1" ColecaoAssinaturas : registra em
    ControladorAssinatura "1" --> "1" ServicoSMS : envia por
    ControladorAssinatura "1" --> "1" ServicoConsultaCEP : consulta
    ControladorAssinatura "1" --> "1" ProcessadorPagamento : usa
    ControladorAssinatura "1" --> "0..1" Assinante : assinanteAtual
    ControladorAssinatura "1" --> "0..1" Assinatura : assinaturaAtual
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    ControladorAssinatura "1" --> "0..1" Cardapio : cardapioAtual
    ControladorAssinatura ..> CartaoCredito : cria
    ColecaoAssinantes "1" o-- "0..*" Assinante : armazena
    ColecaoPlanos "1" o-- "0..*" Plano : armazena
    ColecaoPreferencias "1" o-- "0..*" PreferenciaAlimentar : armazena
    ColecaoCardapios "1" o-- "0..*" Cardapio : armazena
    ColecaoAssinaturas "1" o-- "0..*" Assinatura : armazena
    ProcessadorPagamento "1" --> "1" OperadoraCartao : autoriza com
    ProcessadorPagamento ..> Pagamento : processa
    ServicoConsultaCEP ..> EnderecoEntrega : preenche
    Assinatura ..> GeradorProtocolo : usa
    Assinante "1" --> "0..*" CodigoConfirmacao : recebe
    Assinante "0..*" --> "1..*" PreferenciaAlimentar : escolhe
    Assinatura "0..*" --> "1" Assinante : assinante
    Assinatura "0..*" --> "1" Plano : plano
    Assinatura "1" -- "1..*" Pedido : gera
    Assinatura "1" *-- "0..1" Protocolo : é identificada por
    Cardapio "0..*" o-- "1..*" PratoPrincipal : oferece
    Cardapio "0..*" o-- "1..*" Acompanhamento : oferece
    Cardapio "0..*" o-- "1..*" Sobremesa : oferece
    PratoPrincipal "0..*" --> "1..*" PreferenciaAlimentar : atende a
    Pedido "0..*" --> "1..*" PratoPrincipal : seleciona
    Pedido "0..*" --> "0..*" Acompanhamento : seleciona
    Pedido "0..*" --> "0..*" Sobremesa : seleciona
    Pedido "1" *-- "1" EnderecoEntrega : possui
    Pedido "1" --> "0..*" Pagamento : possui
    Pagamento "0..*" --> "1" CartaoCredito : utiliza
```

---
Anterior: [Cenário 6 - Realizar Pagamento e Confirmar Assinatura](Cen%C3%A1rio-6-%E2%80%90-Realizar-Pagamento-e-Confirmar-Assinatura) | [Início](Home)
