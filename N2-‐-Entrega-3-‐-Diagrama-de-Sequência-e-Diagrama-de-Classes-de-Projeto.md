# N2 - Entrega 3 - Diagrama de Sequência e Diagrama de Classes de Projeto

## Nomes:
## Gustavo Domingues - RA: 10743453
## Valter Augusto - RA: 10736233

## 1. Introdução

Nesta Wiki estão o **Diagrama de Sequência** e o **Diagrama de Classes de Projeto** de cada cenário do caso de uso **“Assinar Plano de Refeições”**, da plataforma **Minha Refeição**. Os cenários seguem a mesma sequência de telas do protótipo da N1, e as classes de domínio são as mesmas do Diagrama de Classes de Domínio entregue anteriormente.

**Fluxo do protótipo:** Identificação → Validação → Plano → Preferências → Pratos → Acompanhamentos → Sobremesas → Resumo → Endereço → Pagamento → Confirmação

## 2. Cenários do caso de uso

| Cenário | Telas do protótipo | Estímulos do ator |
|---|---|---|
| [Cenário 1 - Identificar Assinante](Cen%C3%A1rio-1-%E2%80%90-Identificar-Assinante) | Telas 1 e 2 | informarCelular, informarCodigo |
| [Cenário 2 - Selecionar Plano](Cen%C3%A1rio-2-%E2%80%90-Selecionar-Plano) | Tela 3 | selecionarPlano |
| [Cenário 3 - Informar Preferências Alimentares](Cen%C3%A1rio-3-%E2%80%90-Informar-Prefer%C3%AAncias-Alimentares) | Tela 4 | marcarPreferencias, continuar |
| [Cenário 4 - Montar Refeições e Revisar Pedido](Cen%C3%A1rio-4-%E2%80%90-Montar-Refei%C3%A7%C3%B5es-e-Revisar-Pedido) | Telas 5 a 8 | selecionarPratos, selecionarAcompanhamentos, selecionarSobremesas, confirmarResumo |
| [Cenário 5 - Informar Endereço de Entrega](Cen%C3%A1rio-5-%E2%80%90-Informar-Endere%C3%A7o-de-Entrega) | Tela 9 | informarCEP, informarNumeroComplemento, continuar |
| [Cenário 6 - Realizar Pagamento e Confirmar Assinatura](Cen%C3%A1rio-6-%E2%80%90-Realizar-Pagamento-e-Confirmar-Assinatura) | Telas 10 e 11 | informarDadosCartao, finalizarAssinatura, cancelar |
| [Diagrama de Classes de Projeto Consolidado](Diagrama-de-Classes-de-Projeto-Consolidado) | Todas | - |

Cada página de cenário tem: as telas do protótipo, os estímulos gerados pelo ator, o diagrama de sequência, o diagrama de classes de projeto, uma tabela com os métodos de cada classe e, quando houver, os fluxos alternativos tratados.

### Fluxos alternativos do caso de uso

| Fluxo alternativo | Onde é tratado | Fragmento UML |
|---|---|---|
| FA1 - Código de confirmação inválido (limite de 3 tentativas) | [Cenário 1](Cen%C3%A1rio-1-%E2%80%90-Identificar-Assinante) | `alt` aninhado |
| FA2 - Quantidade de refeições incompatível com o plano | [Cenário 4](Cen%C3%A1rio-4-%E2%80%90-Montar-Refei%C3%A7%C3%B5es-e-Revisar-Pedido) | `alt` |
| FA3 - Pagamento não autorizado | [Cenário 6](Cen%C3%A1rio-6-%E2%80%90-Realizar-Pagamento-e-Confirmar-Assinatura) | `alt` + `opt` |

### Ciclo de status

A assinatura começa como `PENDENTE` (Cenário 2), passa para `AGUARDANDO_PAGAMENTO` depois que o endereço é armazenado (Cenário 5) e para `ATIVA` quando o pagamento é autorizado; nesse momento o pedido passa para `APROVADO` (Cenário 6). Se o pagamento não for autorizado, a assinatura continua em `AGUARDANDO_PAGAMENTO`; se o assinante desistir, ela é `CANCELADA`.

## 3. Classes de projeto novas

Além das classes de domínio, os diagramas de sequência geraram as seguintes classes de projeto:

| Tipo | Classes | Responsabilidade |
|---|---|---|
| Fronteira | `TelaIdentificacao`, `TelaPlanos`, `TelaPreferencias`, `TelaMontagemPedido`, `TelaEndereco`, `TelaPagamento` | Representam as telas do protótipo: recebem as ações do assinante e chamam o controlador |
| Controlador | `ControladorAssinatura` | Controlador do caso de uso: recebe cada operação vinda das telas e coordena os demais objetos. Guarda o assinante, a assinatura, o pedido e o cardápio em uso |
| Coleções | `ColecaoAssinantes`, `ColecaoPlanos`, `ColecaoPreferencias`, `ColecaoCardapios`, `ColecaoAssinaturas` | Guardam os objetos de domínio e fazem as buscas (por id, por celular, planos ativos, cardápio vigente) |
| Serviços e processadores | `ServicoSMS`, `ServicoConsultaCEP`, `ProcessadorPagamento`, `GeradorProtocolo` | Enviam o código por SMS, preenchem o endereço pelo CEP, processam o pagamento e geram o número do protocolo |
| Sistema externo | `OperadoraCartao` | Autoriza o pagamento no cartão de crédito |

As classes de domínio seguem a versão revisada do [Diagrama de Classes de Domínio](N1-%E2%80%90-Entrega-2-%E2%80%90-Diagrama-de-Classes-de-Dom%C3%ADnio) (`Assinante`, `CodigoConfirmacao`, `Plano`, `Assinatura`, `PreferenciaAlimentar`, `Cardapio`, `ItemCardapio` com `PratoPrincipal`, `Acompanhamento` e `Sobremesa`, `Pedido`, `ItemPedido`, `EnderecoEntrega`, `Pagamento`, `CartaoCredito`, `Protocolo`). Elas aparecem com o estereótipo «entidade» e recebem os métodos que surgiram nos diagramas de sequência. Os status usam as enumerações `StatusAssinatura`, `StatusPedido` e `StatusPagamento`.

## 4. Notação utilizada

- **Diagramas de sequência:** as mensagens mostram a assinatura do método no formato `metodo(parametro: Tipo): Retorno`; «cria» indica a criação de um objeto; os blocos `alt` e `loop` são os fragmentos da UML para alternativa e repetição.
- **Diagramas de classes de projeto:** seta cheia = associação navegável; linha sem seta = associação nos dois sentidos; losango vazio = agregação; losango cheio = composição; seta tracejada = dependência (a classe só usa ou cria a outra, sem guardar referência).
- **Estereótipos:** «fronteira», «controle», «coleção», «serviço», «processador», «sistema externo» e «entidade».

## 5. Critérios usados na distribuição das responsabilidades

Cada ação do assinante nas telas vira uma operação do `ControladorAssinatura`, que distribui o trabalho entre as coleções, os serviços e as entidades. As telas só recebem as ações e mostram os resultados, sem regras de negócio. Usamos os padrões GRASP **Controlador**, **Criador** (por exemplo, `Assinatura` cria `Pedido`, `Pagamento` e `Protocolo`; `Pedido` cria `ItemPedido`; o controlador cria `EnderecoEntrega` e `CartaoCredito` com os dados digitados) e **Especialista na Informação** (por exemplo, `Pedido.calcularValorTotal()`, `Pedido.cabeNoPlano()` e `CodigoConfirmacao.tentativasEsgotadas()`). Todo método que aparece em uma mensagem do diagrama de sequência foi colocado na classe que recebe essa mensagem, e as associações do diagrama de classes de projeto existem porque um objeto precisa enviar mensagens para o outro.

## 6. Distribuição de Responsabilidades

A entrega foi feita em conjunto, com a mesma participação dos dois integrantes nos seis cenários, nos diagramas de sequência e nos diagramas de classes de projeto.

## 7. Material de referência da N1

- [N1 - Protótipo (Sequência de Telas)](https://github.com/valternarcizo/minha-refeicao/blob/main/docs/N1-Prototipo-Sequencia-de-Telas.pdf)
- [N1 - Entrega 1 - Protótipo e Lista de Classes Candidatas](N1-%E2%80%90-Entrega-1-%E2%80%90-Prot%C3%B3tipo-e-Lista-de-Classes-Candidatas)
- [N1 - Entrega 2 - Diagrama de Classes de Domínio](N1-%E2%80%90-Entrega-2-%E2%80%90-Diagrama-de-Classes-de-Dom%C3%ADnio)

---

⬅️ Entrega anterior: [N1 - Entrega 2 - Diagrama de Classes de Domínio](N1-%E2%80%90-Entrega-2-%E2%80%90-Diagrama-de-Classes-de-Dom%C3%ADnio) · 🏠 [Início](Home) · ➡️ Próxima entrega: [N2 - Entrega 4 - Implementação do Cenário do Caso de Uso](N2-%E2%80%90-Entrega-4-%E2%80%90-Implementa%C3%A7%C3%A3o-do-Cen%C3%A1rio-do-Caso-de-Uso)
