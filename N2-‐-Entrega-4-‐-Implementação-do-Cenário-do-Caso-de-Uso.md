# N2 - Entrega 4 - Implementação do Cenário do Caso de Uso

## Nomes:
## Gustavo Domingues - RA: 10743453
## Valter Augusto - RA: 10736233

**Caso de uso:** Assinar Plano de Refeições  
**Código-fonte:** [github.com/valternarcizo/minha-refeicao](https://github.com/valternarcizo/minha-refeicao) (Java 17+, sem bibliotecas externas)  
**Como executar:** [README do repositório](https://github.com/valternarcizo/minha-refeicao#como-executar)

## 1. Vídeo

🎥 **[Assistir ao vídeo da Entrega 4](https://youtu.be/RAAgM18z8Sc)**

No vídeo mostramos o código-fonte ao lado dos diagramas de sequência e de classes de projeto, explicando como cada mensagem virou um método, e executamos o sistema no fluxo principal e nos fluxos alternativos FA1, FA2 e FA3.

## 2. Introdução

Nesta entrega o modelo dinâmico (os diagramas de sequência dos [6 cenários](N2-%E2%80%90-Entrega-3-%E2%80%90-Diagrama-de-Sequ%C3%AAncia-e-Diagrama-de-Classes-de-Projeto)) foi traduzido para Java. A implementação segue o [Diagrama de Classes de Projeto Consolidado](Diagrama-de-Classes-de-Projeto-Consolidado): as mesmas classes, os mesmos estereótipos, os mesmos métodos (nome, parâmetros e retorno) e os mesmos relacionamentos. O sistema roda no console, percorrendo as Telas 1 a 11 do protótipo, e grava os dados em arquivos **CSV**.

| Requisito da entrega | Como foi atendido |
|---|---|
| Implementar o cenário a partir do diagrama de sequência | Cada mensagem dos diagramas virou uma chamada de método no código (seção 5) |
| Correspondência entre os modelos de análise/design e o Java | Mesmas classes, atributos, métodos e associações do diagrama de classes de projeto (seções 4 e 6) |
| Objetos de fronteira, controle e entidade | Pacotes `fronteira`, `controle` e `dominio`, além de `colecao` e `servico` (seção 3) |
| Persistência em txt, csv ou BD | Arquivos CSV na pasta `dados/`, lidos e gravados pelas coleções (seção 7) |
| Código no Git com README | [Repositório](https://github.com/valternarcizo/minha-refeicao) com [README](https://github.com/valternarcizo/minha-refeicao#readme) de compilação e execução |
| Vídeo com fluxo principal e alternativos | Seção 1; os roteiros de teste estão na seção 8 |

## 3. Arquitetura: do diagrama para os pacotes Java

Cada estereótipo do diagrama de classes de projeto virou um pacote. A tela só recebe a ação do ator e mostra o resultado; o controlador coordena; as entidades guardam os dados e as regras (padrões GRASP **Controlador**, **Criador** e **Especialista na Informação**).

```mermaid
flowchart LR
    A((Assinante)) --> F
    subgraph F["fronteira «fronteira»"]
        T1[TelaIdentificacao]
        T2[TelaPlanos]
        T3[TelaPreferencias]
        T4[TelaMontagemPedido]
        T5[TelaEndereco]
        T6[TelaPagamento]
    end
    F --> C["controle «controle»<br/>ControladorAssinatura"]
    C --> COL["colecao «coleção»<br/>ColecaoAssinantes, ColecaoPlanos,<br/>ColecaoPreferencias, ColecaoCardapios,<br/>ColecaoAssinaturas"]
    C --> SRV["servico «serviço»<br/>ServicoSMS, ServicoConsultaCEP,<br/>ProcessadorPagamento, GeradorProtocolo"]
    SRV --> OP["OperadoraCartao<br/>«sistema externo» (simulado)"]
    C --> D["dominio «entidade»<br/>Assinante, CodigoConfirmacao, Plano, Assinatura,<br/>Pedido, ItemPedido, ItemCardapio..., Pagamento..."]
    COL --> P["persistencia<br/>ArquivoCSV"]
    SRV -.-> P
    P --> CSV[("dados/*.csv")]
```

| Pacote | Estereótipo | Classes |
|---|---|---|
| [`fronteira`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/fronteira) | «fronteira» | `TelaIdentificacao`, `TelaPlanos`, `TelaPreferencias`, `TelaMontagemPedido`, `TelaEndereco`, `TelaPagamento` (+ `Console`, apoio de entrada e saída) |
| [`controle`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle) | «controle» | `ControladorAssinatura` |
| [`colecao`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/colecao) | «coleção» | `ColecaoAssinantes`, `ColecaoPlanos`, `ColecaoPreferencias`, `ColecaoCardapios`, `ColecaoAssinaturas` |
| [`servico`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/servico) | «serviço» / «processador» / «sistema externo» | `ServicoSMS`, `ServicoConsultaCEP`, `ProcessadorPagamento`, `GeradorProtocolo`, `OperadoraCartao` |
| [`dominio`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio) | «entidade» / «enumeration» | `Assinante`, `CodigoConfirmacao`, `Plano`, `Assinatura`, `PreferenciaAlimentar`, `Cardapio`, `ItemCardapio` (abstrata) com `PratoPrincipal`, `Acompanhamento` e `Sobremesa`, `Pedido`, `ItemPedido`, `EnderecoEntrega`, `Pagamento`, `CartaoCredito`, `Protocolo`, `StatusAssinatura`, `StatusPedido`, `StatusPagamento` |
| [`persistencia`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/persistencia) | classe técnica | `ArquivoCSV` (lê e grava os CSV; só as coleções e o serviço de CEP usam) |

## 4. Mapeamento UML → Java

| Elemento da UML | Como aparece no Java | Exemplo no código |
|---|---|---|
| Classe com estereótipo | Classe no pacote do estereótipo | [`ControladorAssinatura`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/ControladorAssinatura.java) |
| Atributo privado `-celular: String` | Campo `private` com getter quando outra classe precisa ler | [`Assinante`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Assinante.java) |
| Atributo estático `MAX_TENTATIVAS = 3$` | `private static final int` | [`CodigoConfirmacao`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/CodigoConfirmacao.java) |
| Método privado `-registrarTentativa()` (mensagem para si mesmo) | Método `private` | [`CodigoConfirmacao`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/CodigoConfirmacao.java), [`CartaoCredito.identificarBandeira()`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/CartaoCredito.java) |
| Método estático `gerarNumero()$` | Método `static` | [`GeradorProtocolo`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/servico/GeradorProtocolo.java) |
| «cria» no diagrama de sequência | `new` dentro da classe criadora (padrão Criador) | `Assinatura.gerarPedido()` faz `new Pedido(this)` |
| `Decimal`, `Date`, `DateTime`, `T[]` | `BigDecimal`, `LocalDate`, `LocalDateTime`, `List<T>` (ou `int[]` nos ids) | [`Pedido`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Pedido.java) |
| Associação navegável `A --> B` | Campo do tipo `B` (ou `List<B>` para `0..*`) dentro de `A` | `Assinatura` tem `plano`, `assinante`, `pagamentos` |
| Associação `1 -- 1..*` (Assinatura gera Pedido) | Referência nos dois sentidos | `Assinatura.pedidos` e `Pedido.assinatura` |
| Agregação `o--` (Coleção armazena) | Lista de objetos que existem independentemente | `ColecaoPlanos.planos` |
| Composição `*--` (Pedido contém ItemPedido) | Os itens só são criados pelo próprio `Pedido` e não são expostos para alteração | `Pedido.adicionarItem()` |
| Generalização `ItemCardapio <\|-- PratoPrincipal` | `abstract class` + `extends`, com o método polimórfico `getCategoria()` | [`ItemCardapio`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/ItemCardapio.java) |
| Dependência `..>` | Uso local (parâmetro, variável ou criação), sem campo | `ControladorAssinatura` cria `CartaoCredito` |
| «enumeration» | `enum` | [`StatusAssinatura`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/StatusAssinatura.java) |
| Fragmento `alt` / `opt` | `if / else` | `ControladorAssinatura.finalizarAssinatura()` |
| Fragmento `loop` | `for` | `ControladorAssinatura.registrarPreferencias()` |
| Nota `status = ATIVA` | Mudança do atributo `status` com o `enum` | `Assinatura.ativar()` |

## 5. Rastreabilidade: diagrama de sequência → código

As colunas seguem a ordem das mensagens em cada diagrama de sequência. Os links abrem o método no GitHub.

### Cenário 1 - Identificar Assinante ([diagrama](Cen%C3%A1rio-1-%E2%80%90-Identificar-Assinante))

| Mensagem no diagrama | Código Java |
|---|---|
| `A->>T: informarCelular` | [`TelaIdentificacao.informarCelular(String)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/fronteira/TelaIdentificacao.java) |
| `T->>C: identificarAssinante(celular)` | [`ControladorAssinatura.identificarAssinante(String)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/ControladorAssinatura.java#L81-L93) |
| `C->>CA: buscarPorCelular` / `alt` não cadastrado: «cria» `Assinante` e `adicionar` | `colecaoAssinantes.buscarPorCelular(celular)`, `new Assinante(celular)`, `colecaoAssinantes.adicionar(a)` |
| `C->>Ass: registrarAceiteTermos`, `gerarCodigoConfirmacao` → «cria» `CodigoConfirmacao` | [`Assinante`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Assinante.java) |
| `C->>SMS: enviarCodigo` | [`ServicoSMS.enviarCodigo(String, String)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/servico/ServicoSMS.java) |
| `T->>C: validarCodigo` → `Ass->>Cod: verificar` → `registrarTentativa` | [`ControladorAssinatura.validarCodigo(String)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/ControladorAssinatura.java#L95-L107), [`CodigoConfirmacao.verificar(String)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/CodigoConfirmacao.java) |
| `alt` válido: `listarPlanosAtivos` | `colecaoPlanos.listarPlanosAtivos()` |
| `alt` inválido: `tentativasEsgotadas` → `encerrarCodigo` → `invalidar` (FA1) | `assinanteAtual.tentativasEsgotadas()`, `assinanteAtual.encerrarCodigo()` |

### Cenário 2 - Selecionar Plano ([diagrama](Cen%C3%A1rio-2-%E2%80%90-Selecionar-Plano))

| Mensagem no diagrama | Código Java |
|---|---|
| `A->>T: selecionarPlano` | [`TelaPlanos.selecionarPlano(String)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/fronteira/TelaPlanos.java) |
| `T->>C: selecionarPlano(planoId)` → `buscarPorId` | [`ControladorAssinatura.selecionarPlano(int)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/ControladorAssinatura.java#L111-L118) |
| «cria» `Assinatura(assinante, plano)`, status `PENDENTE` → `getFrequenciaEntrega` → `definirDiaSemanaEntrega` | [construtor de `Assinatura`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Assinatura.java) |
| `C->>CPA: listarTodas` | `colecaoPreferencias.listarTodas()` |

### Cenário 3 - Informar Preferências Alimentares ([diagrama](Cen%C3%A1rio-3-%E2%80%90-Informar-Prefer%C3%AAncias-Alimentares))

| Mensagem no diagrama | Código Java |
|---|---|
| `A->>T: marcarPreferencias`, `continuar` | [`TelaPreferencias`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/fronteira/TelaPreferencias.java) |
| `T->>C: registrarPreferencias(ids)` com `loop` de `buscarPorId` + `adicionarPreferencia` | [`ControladorAssinatura.registrarPreferencias(int[])`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/ControladorAssinatura.java#L122-L136) |
| `C->>S: gerarPedido` → «cria» `Pedido` (`EM_MONTAGEM`) | [`Assinatura.gerarPedido()`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Assinatura.java), [construtor de `Pedido`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Pedido.java) |
| `getPlano` → `getQuantidadeRefeicoes` | `assinaturaAtual.getPlano().getQuantidadeRefeicoes()` |
| `obterCardapioVigente` → `listarPratos` → `loop atende(prefs)` | [`Cardapio.listarPratos(List)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Cardapio.java), [`PratoPrincipal.atende(List)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/PratoPrincipal.java) |

### Cenário 4 - Montar Refeições e Revisar Pedido ([diagrama](Cen%C3%A1rio-4-%E2%80%90-Montar-Refei%C3%A7%C3%B5es-e-Revisar-Pedido))

| Mensagem no diagrama | Código Java |
|---|---|
| `A->>T: selecionarPratos` | [`TelaMontagemPedido.selecionarPratos(String[])`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/fronteira/TelaMontagemPedido.java) |
| `T->>C: selecionarPratos(ids)` → `cabeNoPlano` → `getPlano` → `getQuantidadeRefeicoes` | [`ControladorAssinatura.selecionarPratos(int[])`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/ControladorAssinatura.java#L140-L152), [`Pedido.cabeNoPlano(int)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Pedido.java) |
| `alt` acima do limite → `false` (FA2) | `if (!pedidoAtual.cabeNoPlano(idsPratos.length)) return false;` |
| `loop`: `buscarItem` → `adicionarItem` → «cria» `ItemPedido` | [`Cardapio.buscarItem(int)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Cardapio.java), [`Pedido.adicionarItem(ItemCardapio, int)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Pedido.java) |
| `listarAcompanhamentos`, `selecionarAcompanhamentos`, `listarSobremesas` | `ControladorAssinatura.selecionarAcompanhamentos(int[])` |
| `selecionarSobremesas` → `calcularValorTotal` → `getValor` → resumo: `Pedido` | [`ControladorAssinatura.selecionarSobremesas(int[])`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/ControladorAssinatura.java#L163-L171), [`Pedido.calcularValorTotal()`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Pedido.java) |
| `A->>T: confirmarResumo` | `TelaMontagemPedido.confirmarResumo()` |

### Cenário 5 - Informar Endereço de Entrega ([diagrama](Cen%C3%A1rio-5-%E2%80%90-Informar-Endere%C3%A7o-de-Entrega))

| Mensagem no diagrama | Código Java |
|---|---|
| `A->>T: informarCEP` | [`TelaEndereco.informarCEP(String)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/fronteira/TelaEndereco.java) |
| `T->>C: informarCEP` → «cria» `EnderecoEntrega` → `preencherEndereco` → `definirLogradouro` | [`ControladorAssinatura.informarCEP(String)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/ControladorAssinatura.java#L175-L184), [`ServicoConsultaCEP.preencherEndereco()`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/servico/ServicoConsultaCEP.java) |
| `alt` CEP não encontrado → `null` | `return null;` e a tela pede para conferir o CEP |
| `T->>C: confirmarEndereco` → `completar` → `validar` → `definirEndereco` → `aguardarPagamento` → `getValorTotal` | [`ControladorAssinatura.confirmarEndereco(String, String)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/ControladorAssinatura.java#L186-L196) |

### Cenário 6 - Realizar Pagamento e Confirmar Assinatura ([diagrama](Cen%C3%A1rio-6-%E2%80%90-Realizar-Pagamento-e-Confirmar-Assinatura))

| Mensagem no diagrama | Código Java |
|---|---|
| `A->>T: informarDadosCartao`, `finalizarAssinatura` | [`TelaPagamento`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/fronteira/TelaPagamento.java) |
| `T->>C: finalizarAssinatura(...)` → «cria» `CartaoCredito` → `identificarBandeira` | [`ControladorAssinatura.finalizarAssinatura(...)`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/ControladorAssinatura.java#L200-L215), [`CartaoCredito`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/CartaoCredito.java) |
| `getValorTotal` → `registrarPagamento` → «cria» `Pagamento` | [`Assinatura.registrarPagamento()`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/dominio/Assinatura.java) |
| `processar` → `autorizar` → `aprovar` / `recusar` | [`ProcessadorPagamento.processar()`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/servico/ProcessadorPagamento.java), [`OperadoraCartao.autorizar()`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/servico/OperadoraCartao.java) |
| `alt` aprovado: `ativar` → `calcularDataPrimeiraEntrega` → `aprovar` → `gerarProtocolo` → `gerarNumero` → «cria» `Protocolo` → `adicionar` | `assinaturaAtual.ativar()`, `pedidoAtual.aprovar()`, `assinaturaAtual.gerarProtocolo()`, `colecaoAssinaturas.adicionar()` |
| `alt` não autorizado → `null` (FA3); `opt` desiste: `cancelar` → `cancelarAssinatura` → `cancelar` | [`TelaPagamento.cancelar()`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/fronteira/TelaPagamento.java), [`ControladorAssinatura.cancelarAssinatura()`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/ControladorAssinatura.java#L217-L221) |

**Exemplo lado a lado (Cenário 6).** O trecho do diagrama e o método correspondente do controlador:

```
T->>C: finalizarAssinatura(numero, nomeTitular, validade, cvv): Protocolo
C->>CC: «cria» CartaoCredito(...)
C->>Ped: getValorTotal(): Decimal
C->>S: registrarPagamento(valor, cartao): Pagamento
C->>PR: processar(pag): boolean
alt pagamento aprovado
    C->>S: ativar()          C->>Ped: aprovar()
    C->>S: gerarProtocolo()  C->>CAS: adicionar(s)
else pagamento não autorizado
    C-->>T: null
```

```java
public Protocolo finalizarAssinatura(String numero, String nomeTitular, String validade, String cvv) {
    CartaoCredito cartao = new CartaoCredito(numero, nomeTitular, validade, cvv);   // «cria»
    BigDecimal valor = pedidoAtual.getValorTotal();
    Pagamento pag = assinaturaAtual.registrarPagamento(valor, cartao);
    boolean aprovado = processadorPagamento.processar(pag);
    if (aprovado) {                                    // alt [pagamento aprovado]
        assinaturaAtual.ativar();                      // status = ATIVA
        pedidoAtual.aprovar();                         // status = APROVADO
        Protocolo prot = assinaturaAtual.gerarProtocolo();
        colecaoAssinaturas.adicionar(assinaturaAtual);
        return prot;
    }
    return null;                                       // [pagamento não autorizado] (FA3)
}
```

## 6. Ciclo de status no código

| Passo | Método que muda o status | Assinatura | Pedido | Pagamento |
|---|---|---|---|---|
| Plano selecionado | `new Assinatura(...)` | `PENDENTE` | - | - |
| Pedido criado | `Assinatura.gerarPedido()` | `PENDENTE` | `EM_MONTAGEM` | - |
| Endereço confirmado | `Assinatura.aguardarPagamento()` | `AGUARDANDO_PAGAMENTO` | `EM_MONTAGEM` | - |
| Pagamento autorizado | `Pagamento.aprovar()`, `Assinatura.ativar()`, `Pedido.aprovar()` | `ATIVA` | `APROVADO` | `APROVADO` |
| Pagamento não autorizado (FA3) | `Pagamento.recusar()` | `AGUARDANDO_PAGAMENTO` | `EM_MONTAGEM` | `RECUSADO` |
| Assinante desiste (FA3) | `Assinatura.cancelar()` | `CANCELADA` | `EM_MONTAGEM` | `RECUSADO` |

A `Assinatura` não aceita transições fora dessa ordem: por exemplo, `ativar()` só funciona em `AGUARDANDO_PAGAMENTO` (senão lança `IllegalStateException`).

## 7. Persistência dos dados (CSV)

Os dados ficam na pasta [`dados/`](https://github.com/valternarcizo/minha-refeicao/tree/main/dados), com separador `;`. As **coleções** são as únicas classes do caso de uso que acessam os arquivos, por meio da classe técnica [`ArquivoCSV`](https://github.com/valternarcizo/minha-refeicao/blob/main/src/main/java/br/mackenzie/minharefeicao/persistencia/ArquivoCSV.java); as entidades não sabem que existem arquivos (baixo acoplamento).

| Arquivo | Classe | Uso |
|---|---|---|
| `planos.csv` | `ColecaoPlanos` | leitura (o plano inativo não aparece na Tela 3) |
| `preferencias.csv` | `ColecaoPreferencias` | leitura |
| `cardapio.csv` | `ColecaoCardapios` | leitura (cria `PratoPrincipal`, `Acompanhamento` ou `Sobremesa` conforme o tipo) |
| `ceps.csv` | `ServicoConsultaCEP` | leitura (base de CEPs do serviço simulado) |
| `assinantes.csv` | `ColecaoAssinantes` | leitura e gravação: um assinante que já existe é encontrado por `buscarPorCelular` na próxima execução |
| `assinaturas.csv` | `ColecaoAssinaturas` | gravação de cada assinatura ativada (protocolo, plano, status, itens, endereço, preferências) |
| `pagamentos.csv` | `ColecaoAssinaturas` | gravação de todas as tentativas de pagamento, inclusive as recusadas |

Exemplo de linha gravada em `assinaturas.csv`:

```
MR-2026-201799;2026-11-03T18:55:42;(11) 99999-9999;2026-11-03;Plano Mensal;ATIVA;Toda segunda-feira;2026-11-09;true;APROVADO;449.90;Rua das Flores, 123 - Apto 101 - Jardim Paulista, São Paulo - SP (CEP 01234-567);8x Frango grelhado com arroz integral|6x Carne moída com purê de batata|...;Tradicional|Vegetariana
```

Por segurança, o número completo do cartão e o CVV não são gravados, só os 4 últimos dígitos.

## 8. Execução: fluxo principal e fluxos alternativos

O programa tem um menu interativo (opção 1 percorre as Telas 1 a 11) e uma **demonstração automática** (`--demo`) em que o "ator" envia às telas exatamente os estímulos dos diagramas de sequência.

| Roteiro | Comando | O que exercita |
|---|---|---|
| 1 | `--demo 1` | Fluxo principal completo, da Tela 1 à Tela 11 |
| 2 | `--demo 2` | **FA1** - código inválido 3 vezes, validação encerrada e novo código |
| 3 | `--demo 3` | **FA2** - 7 refeições no Plano Semanal (limite 5) e ajuste da seleção; CEP não encontrado |
| 4 | `--demo 4` | **FA3** - cartão recusado e novo cartão aprovado |
| 5 | `--demo 5` | **FA3** - cartão recusado e assinante desiste (assinatura `CANCELADA`) |

Trecho da saída do roteiro 3 (FA2):

```
  (Assinante) selecionarPratos(4x Frango grelhado, 3x Penne)  // 7 refeições
  [!] Seu plano permite até 5 refeições e você selecionou 7. Ajuste a seleção.
  (Assinante) selecionarPratos(3x Frango grelhado, 2x Penne)  // seleção ajustada
  [OK] 5 refeições adicionadas ao pedido.
```

Trecho da saída do roteiro 5 (FA3):

```
  (Assinante) finalizarAssinatura()
  [!] Pagamento não aprovado pela operadora do cartão.
  [!] Informe outro cartão, tente novamente ou desista da assinatura.
  Status da assinatura: AGUARDANDO_PAGAMENTO
  (Assinante) cancelar()
  Processo encerrado sem ativar o plano. Status da assinatura: CANCELADA
```

Os dados de teste (cartões aceitos e recusados, CEPs) estão no [README](https://github.com/valternarcizo/minha-refeicao#dados-de-teste).

## 9. Decisões de implementação

- **Serviços externos simulados.** `ServicoSMS` mostra o código no console, `ServicoConsultaCEP` usa a base `ceps.csv` e `OperadoraCartao` (ator secundário) autoriza ou recusa por regras de teste (dígito verificador, validade, cartão final `0002`). As classes e os métodos são os do diagrama, então uma integração real trocaria só a implementação interna.
- **Identificadores.** Os métodos do diagrama recebem ids (`planoId: int`, `idsPratos: int[]`), então `Plano`, `PreferenciaAlimentar` e `ItemCardapio` ganharam o atributo `id`, que vem dos arquivos CSV.
- **Retornos para a tela.** Nos diagramas o controlador devolve dados para a tela exibir (`planos`, `pratos` e `limite`, `acompanhamentos`, `sobremesas`). Como algumas dessas operações retornam `void` ou `boolean`, o controlador guarda esses resultados e a tela os lê por *getters* de consulta (`getPlanosDisponiveis()`, `getPratosDisponiveis()`...), sem regra de negócio.
- **Quantidade de refeições.** Cada id em `idsPratos` representa uma refeição. Na tela o assinante digita, por exemplo, `1x8, 2x6, 5x6`; `Pedido.adicionarItem()` cria o `ItemPedido` na primeira vez e soma a quantidade quando o prato se repete.
- **Classe técnica `ArquivoCSV`.** Não aparece nos diagramas porque não é do domínio: é infraestrutura de persistência usada pelas coleções.

## 10. Distribuição de Responsabilidades

A entrega foi feita em conjunto, com a mesma participação dos dois integrantes na implementação, na documentação e no vídeo.

---

⬅️ Entrega anterior: [N2 - Entrega 3 - Diagramas de Sequência e de Classes de Projeto](N2-%E2%80%90-Entrega-3-%E2%80%90-Diagrama-de-Sequ%C3%AAncia-e-Diagrama-de-Classes-de-Projeto) · 🏠 [Início](Home)
