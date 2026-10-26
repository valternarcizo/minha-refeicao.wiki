# N1 - Entrega 2 - Diagrama de Classes de Domínio

## Nomes:
## Gustavo Domingues - RA: 10743453
## Valter Augusto - RA: 10736233

## 1. Introdução

O Diagrama de Classes de Domínio representa os principais conceitos existentes no cenário de uso **“Assinar Plano de Refeições”**, da plataforma **Minha Refeição**.

O modelo apresenta as classes identificadas a partir da análise do cenário, seus atributos relevantes e os relacionamentos necessários para representar a contratação de um plano, a seleção das refeições, o endereço de entrega e o pagamento da assinatura.

Por se tratar de um modelo de domínio, foram representados os elementos relacionados ao contexto do negócio, sem a inclusão de métodos ou detalhes específicos da implementação em Java.

> **Versão revisada:** este diagrama foi atualizado a partir do feedback da professora na correção da Entrega 2. As mudanças estão resumidas na seção 8.

---

## 2. Diagrama de Classes de Domínio

![Diagrama de Classes de Domínio - versão revisada](https://raw.githubusercontent.com/valternarcizo/minha-refeicao/main/docs/DiagramaDominio-v2.png?v=3)

Arquivo-fonte do diagrama (draw.io): [DiagramaDominio-v2.drawio](https://github.com/valternarcizo/minha-refeicao/blob/main/docs/DiagramaDominio-v2.drawio)

---

## 3. Classes identificadas

* **Assinante:** usuário responsável pela contratação do plano de refeições.
* **CodigoConfirmacao:** código enviado por SMS para validar o número de celular informado pelo assinante.
* **Plano:** modalidade de assinatura, com a quantidade de refeições, a frequência de entrega e o valor.
* **Assinatura:** contratação de um plano por um assinante (classe associativa).
* **PreferenciaAlimentar:** preferências informadas pelo assinante, como tradicional, vegetariana ou sem lactose.
* **Cardapio:** conjunto de itens disponíveis para seleção.
* **ItemCardapio:** classe abstrata que generaliza os alimentos oferecidos no cardápio.
* **PratoPrincipal, Acompanhamento e Sobremesa:** especializações de ItemCardapio.
* **Pedido:** composição de refeições escolhida pelo assinante.
* **ItemPedido:** cada alimento escolhido no pedido, com a sua quantidade.
* **EnderecoEntrega:** local definido para a entrega das refeições.
* **Pagamento:** uma tentativa de pagamento da assinatura.
* **CartaoCredito:** dados do cartão utilizados no pagamento.
* **OperadoraCartao:** operadora de cartão de crédito, responsável por autorizar o pagamento.
* **Protocolo:** comprovante gerado após a confirmação da assinatura.

### Enumerações

* **StatusAssinatura:** PENDENTE, AGUARDANDO_PAGAMENTO, ATIVA, CANCELADA
* **StatusPedido:** EM_MONTAGEM, APROVADO, ENTREGUE
* **StatusPagamento:** PENDENTE, APROVADO, RECUSADO

---

## 4. Atributos das classes

| Classe | Atributos |
|---|---|
| Assinante | `celular: String`, `dataAceiteTermos: Date` |
| CodigoConfirmacao | `codigo: String`, `dataEnvio: DateTime`, `confirmado: Boolean`, `numeroTentativas: Integer` |
| Plano | `nome: String`, `quantidadeRefeicoes: Integer`, `frequenciaEntrega: String`, `valor: Decimal` |
| Assinatura | `diaSemanaEntrega: String`, `dataPrimeiraEntrega: Date`, `renovacaoAutomatica: Boolean`, `status: StatusAssinatura` |
| PreferenciaAlimentar | `nome: String`, `descricao: String` |
| Cardapio | `nome: String` |
| ItemCardapio (abstrata) | `nome: String`, `foto: String` (herdados por PratoPrincipal, Acompanhamento e Sobremesa) |
| Pedido | `valorTotal: Decimal`, `dataPedido: DateTime`, `status: StatusPedido` |
| ItemPedido | `quantidade: Integer` |
| EnderecoEntrega | `cep: String`, `rua: String`, `numero: String`, `complemento: String [0..1]`, `bairro: String`, `cidade: String`, `estado: String` |
| Pagamento | `valor: Decimal`, `dataPagamento: DateTime`, `codigoAutorizacao: String [0..1]`, `status: StatusPagamento` |
| CartaoCredito | `numero: String`, `nomeTitular: String`, `validade: String`, `cvv: String`, `bandeira: String` |
| OperadoraCartao | `nome: String` |
| Protocolo | `numero: String`, `dataEmissao: DateTime` |

---

## 5. Associações e multiplicidades

O sentido de leitura segue a seta ao lado do nome de cada associação no diagrama.

| Associação | Leitura | Multiplicidade |
|---|---|---|
| Assinante — CodigoConfirmacao | Assinante **recebe** CodigoConfirmacao | 1 — 0..* |
| Assinante — Plano | Assinante **contrata** Plano | 0..* — 0..1 |
| Assinante — PreferenciaAlimentar | Assinante **informa** PreferenciaAlimentar | 0..* — 1..* |
| Assinatura — Pedido | Assinatura **gera** Pedido | 1 — 1..* |
| Pedido — ItemPedido | Pedido **contém** ItemPedido | 1 — 1..* |
| ItemPedido — ItemCardapio | ItemPedido **refere-se a** ItemCardapio | 0..* — 1 |
| Cardapio — ItemCardapio | Cardapio **oferece** ItemCardapio | 0..* — 1..* |
| Pedido — EnderecoEntrega | Pedido **é entregue em** EnderecoEntrega | 0..* — 1 |
| Assinatura — Pagamento | Assinatura **é paga por** Pagamento | 1 — 0..* |
| Pagamento — CartaoCredito | Pagamento **utiliza** CartaoCredito | 0..* — 1 |
| OperadoraCartao — Pagamento | OperadoraCartao **autoriza** Pagamento | 1 — 0..* |
| Assinatura — Protocolo | Assinatura **gera** Protocolo | 1 — 0..1 |

* Um assinante contrata **no máximo um plano** por vez, e um plano pode ser contratado por vários assinantes.
* O pagamento pertence à **Assinatura**: é ela que é cobrada, e cada tentativa (aprovada ou recusada) gera um novo Pagamento.
* Os alimentos escolhidos ficam em **ItemPedido**, que guarda a quantidade de cada item.

---

## 6. Tipos de relacionamento utilizados

### Associação simples

Usada nas relações em que as classes existem de forma independente uma da outra: Assinante e CodigoConfirmacao, Assinante e PreferenciaAlimentar, Assinatura e Pedido, Assinatura e Pagamento, Pagamento e CartaoCredito, OperadoraCartao e Pagamento, Pedido e EnderecoEntrega, Assinatura e Protocolo, ItemPedido e ItemCardapio.

* **Pedido e EnderecoEntrega** deixou de ser composição: o mesmo endereço pode ser usado em vários pedidos da assinatura e continua existindo depois que um pedido é entregue.
* **Assinatura e Protocolo** deixou de ser composição: o protocolo é um comprovante emitido uma vez e precisa continuar existindo como registro, mesmo que a assinatura seja cancelada.

### Classe associativa

**Assinatura** é a classe associativa da associação entre **Assinante** e **Plano**. Ela guarda os dados da contratação: dia da semana da entrega, data da primeira entrega, renovação automática e status.

### Composição

**Pedido ◆— ItemPedido:** cada ItemPedido só existe dentro do seu pedido. Ele é criado na montagem do pedido e removido junto com ele.

### Agregação

**Cardapio ◇— ItemCardapio:** o cardápio agrupa os itens oferecidos, mas os itens existem por conta própria e podem fazer parte de vários cardápios (por isso a multiplicidade 0..* do lado do Cardapio). Se um cardápio for retirado, os pratos, acompanhamentos e sobremesas continuam cadastrados.

### Generalização

**ItemCardapio** é uma classe abstrata especializada em **PratoPrincipal**, **Acompanhamento** e **Sobremesa**. Assim, o cardápio e o pedido se relacionam com o item de forma única, sem repetir a mesma associação para cada tipo de alimento.

---

## 7. Distribuição de Responsabilidades

A entrega foi feita em conjunto, com a mesma participação dos dois integrantes:

| Atividade | Gustavo Domingues | Valter Augusto |
|---|:-:|:-:|
| Definição das classes, atributos e associações | ✔ | ✔ |
| Elaboração do diagrama | ✔ | ✔ |
| Revisão a partir do feedback | ✔ | ✔ |
| Redação desta página da Wiki | ✔ | ✔ |

---

## 8. Revisão a partir do feedback

| Ponto do feedback | O que foi alterado |
|---|---|
| Faltou a Operadora de Cartão de Crédito | Criada a classe **OperadoraCartao**, que autoriza o Pagamento, e o atributo `codigoAutorizacao` em Pagamento |
| Quantidade de tentativas e enumerações | `numeroTentativas` mantido em CodigoConfirmacao; criadas as enumerações **StatusAssinatura**, **StatusPedido** e **StatusPagamento** |
| Multiplicidade entre Pedido e alimentos (falta ItemPedido) | Criada **ItemPedido** (com `quantidade`), em composição com Pedido e ligada a ItemCardapio |
| Assinante e Plano muitos-para-muitos | Multiplicidade revista para 0..* — 0..1: o assinante contrata um plano por vez, e Assinatura continua como classe associativa |
| Pagamento é da Assinatura, não do Pedido | Pagamento agora se associa a **Assinatura** |
| Composições inadequadas | Pedido–EnderecoEntrega e Assinatura–Protocolo passaram a ser associações simples |
| Agregações de Cardapio precisam ser justificadas | Agregação mantida e justificada na seção 6, agora com a superclasse ItemCardapio |
| Padronizar a notação | Todas as associações têm nome, sentido de leitura e multiplicidade nas duas pontas |

<details>
<summary>Ver o diagrama da versão original entregue</summary>

<img width="1337" height="1176" alt="Diagrama de Classes de Domínio - versão original" src="https://github.com/user-attachments/assets/62ba486f-897c-47fc-9c37-38a3b65c2916" />

</details>

---

## 9. Considerações finais

O Diagrama de Classes de Domínio apresenta os principais elementos envolvidos na assinatura de um plano de refeições: o assinante escolhe um plano, informa suas preferências, monta o pedido com os itens do cardápio, informa o endereço de entrega, paga a assinatura com autorização da operadora do cartão e recebe um protocolo de confirmação.

---

⬅️ Entrega anterior: [N1 - Entrega 1 - Protótipo e Lista de Classes Candidatas](N1-%E2%80%90-Entrega-1-%E2%80%90-Prot%C3%B3tipo-e-Lista-de-Classes-Candidatas) · ➡️ Próxima entrega: [N2 - Entrega 3 - Diagrama de Sequência e Diagrama de Classes de Projeto](N2-%E2%80%90-Entrega-3-%E2%80%90-Diagrama-de-Sequ%C3%AAncia-e-Diagrama-de-Classes-de-Projeto)
