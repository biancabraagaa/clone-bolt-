# Recoprel Compras Inteligentes

# SISTEMA DE CONTROLE E PLANEJAMENTO MENSAL DE COMPRAS – RECOPREL



Desenvolva um sistema web profissional para a empresa Recoprel Comercial Ltda., distribuidora atacadista de medicamentos e produtos hospitalares.



**OBJETIVO PRINCIPAL**



um sistema que recebe todos os Pedidos de Compra (OC) dos clientes durante o mês, cria automaticamente os produtos e suas necessidades e gera uma planilha consolidada com o total de cada item vendido, permitindo identificar o quantitativo que a empresa precisa comprar dos fornecedores para atender aos pedidos do mês.



## 1. PRINCIPAL DO PAINEL

Criar um dashboard com:

- Total de pedidos de compra cadastrados no mês.

- Quantidade total de itens solicitados.

- Número de produtos diferentes.

- Total de unidades solicitadas.

- Produtos com maior demanda.

- Produtos que necessitam de pedidos.



## 2. IMPORTAÇÃO DE ORDENS DE COMPRA

Crie uma área para importar pedidos de compra nos formatos PDF, Excel e CSV.



O sistema deve:

- Ler automaticamente os documentos enviados.

- identificar número de OC, cliente, dados e produtos.

- Extrair código do item, descrição, unidade de fornecimento e quantidade solicitada.

- Permitir importar vários pedidos de compra simultaneamente.

- Reconhecer produtos iguais mesmo quando aparecerem em ordens diferentes.

- Somar automaticamente as quantidades dos mesmos produtos.

- Permitir conferência e manual de correção antes de salvar os dados.



Utilização leitura de PDF e OCR quando necessário.



## 3. PLANILHA CONSOLIDADA DO MÊS

Crie uma tabela automática com as seguintes colunas:



- Código do produto

- Descrição do produto

- Unidade de fornecimento

- Quantidade total solicitada

- Número de pedidos que aparecem

- Clientes que solicitaram o produto



Exemplo:



Dipirona 500mg – 1.000 unidades na OC 01 + 500 unidades na OC 02 + 300 unidades na OC 03 = 1.800 unidades permitidas.



A soma deve ser automaticamente e considerada todas as ordens cadastradas no período selecionado.



## 4. PLANEJAMENTO DE COMPRAS

Crie uma área que mostre o quantitativo necessário para comprar cada produto.



Colunas:

- Produto

- Quantidade total solicitada pelos clientes

- Estoque atual (campo preenchido manualmente)

- Quantidade já comprada de fornecedores

- Quantidade pendente de compra

- Quantidade sugerida para comprar



Fórmula principal:



Quantidade sugerida = Quantidade total solicitada - Estoque disponível - Quantidade comprada jáda.



Nunca apresente quantidades negativas como necessidade de compra. Quando o estoque for suficiente, mostre a necessidade zero.



Permitir também incluir margem de segurança opcional.



## 5. FILTROS E ORGANIZAÇÃO

Permitir filtrar por:

- Mês e ano.

- Cliente

- Produto

- Código do produto.

- Ordens de compra.

- Produtos com maior demanda.

- Produtos pendentes de compra.



## 6. EXPORTAÇÃO

Permitir exportar informações em Excel (.xlsx), com:

- Planilha de todas as ordens de compra.

- Planilha consolidada por produto.

- Planilha de planejamento de compras.

- Planilha de histórico mensal.



As planilhas devem ter cabeçalhos organizados, filtros e fórmulas automáticas.



## 7. HISTÓRICO

Manter o histórico de todos os meses, sem misturar os períodos. Permitir consultar meses anteriores, comparar demandas e identificar produtos com maior consumo.



## 8. DESIGN E TECNOLOGIA

Crie uma interface moderna, profissional e intuitiva, com identidade visual corporativa da Recoprel. Utilização de tons de azul e branco, menu lateral, tabelas organizadas, gráficos e indicadores.



O sistema deve ser responsivo e funcionar em computadores.



Utilização de banco de dados para armazenar pedidos, produtos, clientes, estoques e histórico. Garantir que os dados permaneçam salvos mesmo após fechar o sistema.



**REGRAS IMPORTANTES:**

- Não duplique pedidos de compra já importados.

- Não somar produtos diferentes apenas porque possuem propriedades semelhantes.

- Considerar código, apresentação, concentração, embalagem e unidade de fornecimento para identificar produtos iguais.

- Permitir revisão manual de todos os dados extraídos.

- Não exclua informações antigas ao iniciar um novo mês.

- Toda transação deve ser recalculada automaticamente após inclusão ou alteração de uma ordem.



Entregar o sistema funcional, com banco de dados, importação real de arquivos, cálculos automáticos e exportações Excel. Não crie apenas telas demonstrativas com dados fictícios.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/8ee12fa4-3e72-5a7f-91c0-d834cad8160c).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
