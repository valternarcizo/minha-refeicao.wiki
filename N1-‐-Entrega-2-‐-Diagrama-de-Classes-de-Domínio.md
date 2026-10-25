# N1 - Entrega 2 - Diagrama de Classes de Domínio

## Nomes:
## Gustavo Domingues - RA: 10743453
## Valter Augusto - RA: 10736233

## 1. Introdução

O Diagrama de Classes de Domínio representa os principais conceitos existentes no cenário de uso **“Assinar Plano de Refeições”**, da plataforma **Minha Refeição**.

O modelo apresenta as classes identificadas a partir da análise do cenário, seus atributos relevantes e os relacionamentos necessários para representar a contratação de um plano, a seleção das refeições, o endereço de entrega e o pagamento da assinatura.

Por se tratar de um modelo de domínio, foram representados os elementos relacionados ao contexto do negócio, sem a inclusão de métodos ou detalhes específicos da implementação em Java.

---

## 2. Diagrama de Classes de Domínio


<img width="1337" height="1176" alt="e9b517b4-d115-4248-96f0-e4908048b040" src="https://github.com/user-attachments/assets/62ba486f-897c-47fc-9c37-38a3b65c2916" />



---

## 3. Classes identificadas

A partir da análise do cenário de uso, foram identificadas as seguintes classes de domínio:

* **Assinante:** representa o usuário responsável pela contratação do plano de refeições.
* **CodigoConfirmacao:** representa o código enviado por SMS para validar o número de celular informado pelo assinante.
* **Plano:** representa uma modalidade de assinatura, contendo a quantidade de refeições, a frequência de entrega e o valor.
* **Assinatura:** representa a contratação de um plano por um assinante.
* **PreferenciaAlimentar:** representa as preferências informadas pelo assinante, como tradicional, vegetariana ou sem lactose.
* **Cardapio:** representa o conjunto de refeições disponíveis para seleção.
* **PratoPrincipal:** representa os pratos principais disponibilizados no cardápio.
* **Acompanhamento:** representa os acompanhamentos disponíveis para as refeições.
* **Sobremesa:** representa as sobremesas disponíveis para seleção.
* **Pedido:** representa a composição de refeições escolhida pelo assinante.
* **EnderecoEntrega:** representa o local definido para a entrega das refeições.
* **Pagamento:** representa uma tentativa de pagamento referente ao pedido.
* **CartaoCredito:** representa os dados do cartão utilizados no pagamento.
* **Protocolo:** representa o comprovante gerado após a confirmação da assinatura.

---

## 4. Atributos das classes

### Assinante

* `celular: String`
* `dataAceiteTermos: Date`

### CodigoConfirmacao

* `codigo: String`
* `dataEnvio: DateTime`
* `confirmado: Boolean`
* `numeroTentativas: Integer`

### Plano

* `nome: String`
* `quantidadeRefeicoes: Integer`
* `frequenciaEntrega: String`
* `valor: Decimal`

### Assinatura

* `diaSemanaEntrega: String`
* `dataPrimeiraEntrega: Date`
* `renovacaoAutomatica: Boolean`
* `status: String`

### PreferenciaAlimentar

* `nome: String`
* `descricao: String`

### Cardapio

* `nome: String`

### PratoPrincipal

* `nome: String`
* `foto: String`

### Acompanhamento

* `nome: String`
* `foto: String`

### Sobremesa

* `nome: String`
* `foto: String`

### Pedido

* `valorTotal: Decimal`
* `dataPedido: DateTime`
* `status: String`

### EnderecoEntrega

* `cep: String`
* `rua: String`
* `numero: String`
* `complemento: String [0..1]`
* `bairro: String`
* `cidade: String`
* `estado: String`

### Pagamento

* `valor: Decimal`
* `dataPagamento: DateTime`
* `status: String`

### CartaoCredito

* `numero: String`
* `nomeTitular: String`
* `validade: String`
* `cvv: String`
* `bandeira: String`

### Protocolo

* `numero: String`
* `dataEmissao: DateTime`

---

## 5. Associações e multiplicidades

As principais associações representadas no modelo são:

* Um **Assinante** pode receber nenhum ou vários códigos de confirmação, enquanto cada **CodigoConfirmacao** pertence a exatamente um assinante.
* Um **Assinante** pode assinar diferentes planos, e um **Plano** pode ser contratado por diferentes assinantes.
* A classe **Assinatura** representa o relacionamento entre o assinante e o plano contratado.
* Um **Assinante** seleciona uma ou mais preferências alimentares, e uma mesma preferência pode ser selecionada por vários assinantes.
* Uma **Assinatura** gera um ou mais pedidos, enquanto cada **Pedido** pertence a uma assinatura.
* Um **Pedido** seleciona um ou mais pratos principais, acompanhamentos e sobremesas.
* Um **Cardapio** oferece um ou mais pratos principais, acompanhamentos e sobremesas.
* Um **Pedido** possui um endereço de entrega.
* Um **Pedido** pode possuir nenhuma ou várias tentativas de pagamento, enquanto cada **Pagamento** pertence a um único pedido.
* Cada **Pagamento** utiliza um cartão de crédito, e um mesmo **CartaoCredito** pode ser utilizado em diferentes pagamentos.
* Uma **Assinatura** pode gerar um protocolo após a confirmação do pagamento.

---

## 6. Tipos de relacionamento utilizados

### Associação simples

A associação simples foi utilizada para representar relações gerais entre as classes, como:

* Assinante e CodigoConfirmacao;
* Assinante e PreferenciaAlimentar;
* Assinatura e Pedido;
* Pedido e Pagamento;
* Pagamento e CartaoCredito.

### Classe associativa

A classe **Assinatura** foi utilizada como classe associativa no relacionamento entre **Assinante** e **Plano**.

Esse relacionamento possui informações próprias, como dia da semana da entrega, data da primeira entrega, renovação automática e status da assinatura.

### Agregação

A agregação foi utilizada entre **Cardapio** e os elementos oferecidos:

* PratoPrincipal;
* Acompanhamento;
* Sobremesa.

O cardápio agrupa esses elementos, mas eles podem existir independentemente de um cardápio específico.

### Composição

A composição foi utilizada nos relacionamentos em que uma classe representa uma parte diretamente vinculada a outra:

* Assinatura e Protocolo;
* Pedido e EnderecoEntrega.

O protocolo é gerado para uma assinatura específica, enquanto o endereço de entrega representa o local definido para aquele pedido.

---

## 7. Distribuição de Responsabilidades

A entrega foi feita em conjunto, com a mesma participação dos dois integrantes:

| Atividade | Gustavo Domingues | Valter Augusto |
|---|:-:|:-:|
| Definição das classes, atributos e associações | ✔ | ✔ |
| Elaboração do diagrama no draw.io | ✔ | ✔ |
| Redação desta página da Wiki | ✔ | ✔ |

Arquivo-fonte do diagrama: [DiagramaDominio.drawio](https://github.com/valternarcizo/Minha-Refeicao-N2/blob/main/docs/DiagramaDominio.drawio)

---

## 8. Considerações finais

O Diagrama de Classes de Domínio apresenta os principais elementos envolvidos na realização da assinatura de um plano de refeições.

O modelo permite visualizar como o assinante escolhe um plano, registra preferências alimentares, seleciona as refeições, informa o endereço de entrega, realiza o pagamento e recebe um protocolo de confirmação.

As classes, atributos, associações, sentidos de leitura e multiplicidades foram definidos de acordo com as informações presentes no cenário de uso proposto.

---

⬅️ Entrega anterior: [N1 - Entrega 1 - Protótipo e Lista de Classes Candidatas](N1-%E2%80%90-Entrega-1-%E2%80%90-Prot%C3%B3tipo-e-Lista-de-Classes-Candidatas) · ➡️ Próxima entrega: [N2 - Entrega 3 - Diagrama de Sequência e Diagrama de Classes de Projeto](N2-%E2%80%90-Entrega-3-%E2%80%90-Diagrama-de-Sequ%C3%AAncia-e-Diagrama-de-Classes-de-Projeto)
