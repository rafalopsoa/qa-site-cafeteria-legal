# ☕ Portfólio QA - Cafeteria Legal

Bem-vindo ao repositório de Qualidade de Software do projeto **Cafeteria Legal**! 

Este projeto tem como objetivo demonstrar a estruturação, modelagem e planejamento de testes manuais e exploratórios aplicados a um e-commerce web.

## 💻 Sobre a Aplicação
A [Cafeteria Legal](https://cafeteria-legal.vercel.app/) é uma aplicação de simulação de um sistema de uma cafeteria. O sistema contempla um catálogo completo de produtos, customização avançada de pedidos, gestão de carrinho de compras e uma área de fidelização de clientes (gamificação).

## 🛠️ Ferramentas e Tecnologias Utilizadas
* **Gestão de Tarefas e Ágil:** Jira Software (Quadro Kanban)
* **Gestão de Casos de Teste:** Zephyr Scale
* **Modelagem de Testes:** BDD (Gherkin) e Step-by-Step (Passo a Passo tradicional)
* **Controle de Versão:** Git e GitHub

## 📂 Arquitetura de Testes e Épicos
Para garantir uma cobertura organizada e rastreabilidade eficiente, o planejamento dos testes foi dividido em quatro módulos principais (Épicos), com suas respectivas Histórias de Usuário e Casos de Teste:

1. **Checkout e Carrinho:** Validação do fluxo de adição de itens (quantidades iguais e produtos distintos), cálculos matemáticos de subtotal e ações de limpeza de carrinho.
2. **Navegação e Catálogo:** Validação dos filtros combinados de categorias (ex: Gelados, Doces) e funcionamento do gatilho de pedido rápido.
3. **Detalhes e Customização do Produto:** Testes focados nas lógicas de interface, como exclusividade de botões de tamanho (P, M, G), modalidades de consumo (Loja/Levar) e customização detalhada de ingredientes.
4. **Engajamento e Área do Cliente:** Validação da funcionalidade de lista de favoritos e da jornada de inscrição no "Desafio do Dia".

## 📑 Metodologia de Escrita
Os cenários foram documentados visando a máxima clareza para a equipe de desenvolvimento, utilizando o formato Behavior-Driven Development (BDD), o que facilita futuras automações.

**Exemplo de Cenário - Customização de Tamanho (BDD):**
> **Dado** que o usuário visualiza a seção "Tamanho" no card do "Cappuccino"
> **Quando** ele seleciona a opção "M"
> **Então** o botão "M" deve ser destacado com fundo amarelo
> **E** as opções "P" e "G" devem ser desmarcadas
> **E** o preço do produto deve refletir o valor correspondente ao tamanho médio

## 📊 Relatórios e Matriz de Rastreabilidade
Na pasta `/relatorios` deste repositório, encontram-se as evidências extraídas diretamente do Jira/Zephyr, comprovando a execução e o controle de qualidade do ciclo:
* **Relatórios de Execução:** Documentos detalhando os passos executados, massa de dados utilizada e o status final de cada cenário testado.
* **Matriz de Rastreabilidade:** Documentação completa conectando as *User Stories* aos respectivos *Test Cases*, execuções e *Bugs* gerados durante o processo de homologação.

---

```
