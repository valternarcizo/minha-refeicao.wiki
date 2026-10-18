# Minha Refeição – N2: Diagramas de Sequência e Diagramas de Classes de Projeto

## Nomes:
## Gustavo Domingues - RA: 10743453
## Valter Augusto - RA: 10736233

## 1. Introdução

Esta Wiki apresenta, para cada cenário do caso de uso **“Assinar Plano de Refeições”** da plataforma **Minha Refeição**, o **Diagrama de Sequência** e o **Diagrama de Classes de Projeto** correspondente. Os cenários seguem o fluxo do protótipo (sequência de 11 telas da N1) e as classes de domínio partem do Diagrama de Classes de Domínio da N1.

**Fluxo do protótipo:** Identificação → Validação → Plano → Preferências → Pratos → Acompanhamentos → Sobremesas → Resumo → Endereço → Pagamento → Confirmação

## 2. Cenários do caso de uso

| Cenário | Telas do protótipo | Estímulos do ator |
|---|---|---|
| [[Cenário 1 - Identificar Assinante]] | Telas 1 e 2 | informarCelular, informarCodigo |
| [[Cenário 2 - Selecionar Plano]] | Tela 3 | selecionarPlano |
| [[Cenário 3 - Informar Preferências Alimentares]] | Tela 4 | marcarPreferencias, continuar |
| [[Cenário 4 - Montar Refeições e Revisar Pedido]] | Telas 5 a 8 | selecionarPratos, selecionarAcompanhamentos, selecionarSobremesas, confirmarResumo |
| [[Cenário 5 - Informar Endereço de Entrega]] | Tela 9 | informarCEP, informarNumeroComplemento, continuar |
| [[Cenário 6 - Realizar Pagamento e Confirmar Assinatura]] | Telas 10 e 11 | informarDadosCartao, finalizarAssinatura |
| [[Diagrama de Classes de Projeto Consolidado]] | Todas | – |

Cada página de cenário contém: os estímulos gerados pelo ator, o diagrama de sequência (objetos e mensagens com assinatura completa), o diagrama de classes de projeto e a tabela de mapeamento dos métodos para as classes.

## 3. Classes de projeto novas (geradas a partir dos diagramas de sequência)

| Tipo | Classe | Responsabilidade |
|---|---|---|
| Fronteira «boundary» | `TelaIdentificacao`, `TelaPlanos`, `TelaPreferencias`, `TelaMontagemPedido`, `TelaEndereco`, `TelaPagamento` | Recebem os estímulos do ator (telas do protótipo) e repassam ao controlador |
| Controlador «control» | `ControladorAssinatura` | Controlador do caso de uso (GRASP Controller): recebe as operações do sistema e coordena os objetos; mantém o assinante, a assinatura, o pedido e o cardápio da sessão |
| Collection «collection» | `ColecaoAssinantes`, `ColecaoPlanos`, `ColecaoPreferencias`, `ColecaoCardapios`, `ColecaoAssinaturas` | Armazenam e buscam os objetos de domínio (por id, por celular, ativos/vigentes) |
| Serviço / Processador | `ServicoSMS`, `ServicoConsultaCEP`, `ProcessadorPagamento`, `GeradorProtocolo` | Envio do código por SMS, preenchimento do endereço pelo CEP, processamento do pagamento e geração do número de protocolo |
| Sistema externo «external» | `OperadoraCartao` | Autoriza a transação do cartão de crédito |

As classes de domínio da N1 (`Assinante`, `CodigoConfirmacao`, `Plano`, `Assinatura`, `PreferenciaAlimentar`, `Cardapio`, `PratoPrincipal`, `Acompanhamento`, `Sobremesa`, `Pedido`, `EnderecoEntrega`, `Pagamento`, `CartaoCredito`, `Protocolo`) aparecem como «entity» e recebem os métodos identificados nas sequências.

**Notação usada nos diagramas de classes:** `-->` associação navegável · `--` associação bidirecional · `o--` agregação · `*--` composição · `..>` dependência (uso/criação, parâmetro ou retorno). Nos diagramas de sequência, `«create»` indica a criação do objeto e as mensagens trazem a assinatura completa `metodo(parametro: Tipo): Retorno`.

## 4. Padrões utilizados

Cada estímulo do assinante nas telas do protótipo vira uma operação do `ControladorAssinatura`, que distribui o trabalho entre collections, serviços e entidades, seguindo os padrões GRASP **Controlador**, **Criador** (ex.: `Assinatura` cria `Pedido`, `Pedido` cria `EnderecoEntrega` e `Pagamento`, `Assinatura` cria `Protocolo`) e **Especialista da Informação** (ex.: `Pedido.calcularValorTotal()`, `CodigoConfirmacao.verificar()`). Os métodos das mensagens dos diagramas de sequência foram mapeados para a classe que recebe a mensagem, e os relacionamentos dos diagramas de classes de projeto refletem a navegabilidade necessária para cada troca de mensagens.

## 5. Protótipo de referência

📄 [N1 – Protótipo (Sequência de Telas)](https://github.com/ggustavooliveiraa/Proj-Soft/blob/main/N1%20-Prot%C3%B3tipo%20(Sequencia%20de%20Telas).pdf) · [Wiki da N1](https://github.com/ggustavooliveiraa/Proj-Soft/wiki)
