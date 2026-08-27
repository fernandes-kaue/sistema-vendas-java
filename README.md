# Sistema de Vendas

Aplicação de linha de comando em Java para cadastrar clientes e produtos, controlar estoque e acompanhar vendas realizadas por diferentes canais.

Projeto acadêmico desenvolvido em grupo na disciplina de Linguagem de Programação I do IFBA, período 2024.2.

## Funcionalidades

- Cadastro e listagem de clientes e produtos
- Registro de vendas com identificador, data, canal e status
- Validação de disponibilidade em estoque
- Atualização manual da quantidade em estoque
- Alteração do status da venda
- Consulta de vendas por cliente, identificador, canal e período
- Cadastro de cliente ou produto durante o fluxo de venda

## Modelo do domínio

- `Cliente`: nome e dados de contato
- `Produto`: nome, valor e quantidade em estoque
- `Venda`: cliente, produto, valor pago, status, canal e data
- `Controle`: regras e operações da aplicação

Os dados permanecem em memória durante a execução; o projeto não possui persistência em banco de dados.

## Tecnologias

- Java
- Programação orientada a objetos
- Collections e Streams
- Tratamento de entrada e exceções

## Como executar

~~~bash
cd trabalhoSistemaDeVendas/sistemaDeVendas/src
javac *.java
java Main
~~~

Requer um JDK instalado e disponível no `PATH`.

## Autores

- Kauê Fernandes
- Arthur Sousa
- Allisson Viana
- Filipe Silva
