# Instacart — Modelagem e Análise de Dados de Pedidos

## Descrição do Projeto
Projeto de análise de dados aplicado aos dados da Instacart — plataforma de entrega de supermercado onde os clientes fazem pedidos e recebem suas compras em casa, funcionando de forma similar ao iFood ou Uber Eats. O objetivo principal foi realizar o pré-processamento dos dados e conduzir uma análise exploratória completa para responder perguntas de negócio sobre o comportamento de compra dos clientes.

---

## Metodologia
1. **Visão geral dos dados**
   - Leitura e inspeção de cinco tabelas distintas: pedidos, produtos, corredores, departamentos e itens por pedido.
2. **Pré-processamento dos dados**
   - Identificação e remoção de duplicatas, tratamento de valores ausentes e correção de tipos de dados.
3. **Análise Exploratória de Dados (EDA)**
   - Análise temporal (pedidos por hora e por dia da semana), distribuição de frequência de compras, ranking de produtos mais populares e análise de comportamento de recompra.
4. **Interpretação e conclusões**
   - Resposta às perguntas de negócio com base em gráficos e tabelas geradas ao longo da análise.

---

## Principais Insights

- **Horário de pico de pedidos**
  Das 9h às 16h a plataforma recebe uma média superior a 35 mil pedidos por hora, concentrando o maior volume de demanda do dia.

- **Dias com maior volume de compras alimentícias**
  Domingos e segundas-feiras são os dias com maior número de pedidos de produtos alimentícios, sugerindo um padrão de planejamento semanal de compras.

- **Frequência de recompra**
  Os clientes costumam esperar entre 3 e 9 dias para realizar um novo pedido. Há também um pico relevante no intervalo de 30 dias, indicando uma parcela de clientes com ciclo de compra mensal.

- **Tamanho médio dos pedidos**
  A mediana de itens por pedido é de 8 produtos. Pedidos com 5 itens são os mais frequentes, e a distribuição cai progressivamente conforme o número de itens aumenta.

- **Produtos mais populares**
  Os 20 produtos mais comprados são majoritariamente orgânicos — frutas e vegetais frescos lideram o ranking, tanto no geral quanto entre os itens de recompra frequente.

- **Perfil de recompra**
  Os itens mais presentes em pedidos repetidos coincidem em grande parte com os produtos mais vendidos no geral, indicando que uma parcela significativa das vendas é gerada por clientes assíduos e fiéis à plataforma.

- **Distribuição de pedidos por cliente**
  A distribuição segue um padrão exponencial: a maioria dos clientes realizou apenas 1 pedido, enquanto o número máximo de pedidos registrado por um único cliente foi 28.

- **Diferença entre quartas e sábados**
  O comportamento de pedidos ao longo do dia é similar nos dois dias, com exceção do intervalo das 12h às 14h, que apresenta volume mais elevado aos sábados.

---

## 📂 Conteúdo do Repositório

- **Notebook (.ipynb):** análise completa com pré-processamento, EDA e conclusões por etapa
- **ecommerce_dataset (.zip):** dados utilizados no projeto (5 tabelas em CSV)
- **README (.md):** este arquivo

---

## Tecnologias e Bibliotecas
- Linguagem: **Python**
- Bibliotecas: **pandas**, **matplotlib**
- Notebook: **Jupyter Notebook**

---

## Dicionário de Dados

O projeto utiliza cinco tabelas inter-relacionadas:

- **`instacart_orders.csv`** — pedidos realizados no aplicativo (`order_id`, `user_id`, `order_number`, `order_dow`, `order_hour_of_day`, `days_since_prior_order`)
- **`products.csv`** — catálogo de produtos disponíveis (`product_id`, `product_name`, `aisle_id`, `department_id`)
- **`order_products.csv`** — itens incluídos em cada pedido (`order_id`, `product_id`, `add_to_cart_order`, `reordered`)
- **`aisles.csv`** — categorias de corredor (`aisle_id`, `aisle`)
- **`departments.csv`** — categorias de departamento (`department_id`, `department`)

---

## Contato

Willian De Souza Pereira — ws13292@gmail.com

LinkedIn: https://linkedin.com/in/willian-de-souza-pereira-b69109202

---

## Licença

Este repositório está disponível para estudo e demonstração. Sinta-se à vontade para clonar, adaptar e abrir *issues* com dúvidas ou sugestões.
