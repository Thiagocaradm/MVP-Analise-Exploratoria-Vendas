# MVP - Análise Exploratória de Vendas

## 1. Sobre o projeto

MVP desenvolvido para a disciplina de Análise de Dados e Boas Práticas da PUC-Rio.

Autor: Thiago Conceição Carvalho

O projeto investiga o comportamento histórico das vendas e os padrões de demanda de um varejista online, utilizando Python para análise exploratória e pré-processamento dos dados.

## 2. Objetivo

Investigar a concentração das quantidades comercializadas por produto e as variações mensais das vendas, considerando a qualidade dos registros e os impactos das decisões de pré-processamento.

## 3. Perguntas de pesquisa

**H1:** As quantidades comercializadas estão concentradas em um grupo reduzido de produtos?

**H2:** Como as quantidades comercializadas variam ao longo dos meses e quais períodos apresentam os maiores e menores volumes?

## 4. Base de dados

- Nome: Online Retail
- Fonte: UCI Machine Learning Repository
- Período: 01/12/2010 a 09/12/2011
- Registros originais: 541.909
- Variáveis: 8
- Formato original: Excel (.xlsx)

Fonte oficial:
https://archive.ics.uci.edu/dataset/352/online+retail

Os dados são disponibilizados publicamente pela UCI e utilizados para fins acadêmicos.

## 5. Tecnologias utilizadas

- Python
- pandas
- numpy
- matplotlib
- seaborn
- openpyxl
- scikit-learn
- Jupyter Notebook
- Google Colab

As versões das principais bibliotecas estão documentadas no notebook.

## 6. Metodologia

O trabalho contempla:

1. Definição do problema e das hipóteses.
2. Documentação da origem e das variáveis.
3. Análise exploratória dos dados.
4. Investigação de valores ausentes, duplicidades e inconsistências.
5. Estatísticas descritivas e visualizações.
6. Decisões de pré-processamento D1, D2 e D3.
7. Comparação entre alternativas de tratamento.
8. Avaliação dos impactos sobre H1 e H2.
9. Conclusões e limitações.

Não foram treinados modelos de Machine Learning.

## 7. Reprodução do projeto

1. Abra o notebook disponível neste repositório.
2. Utilize Python 3 com as bibliotecas indicadas.
3. Execute as células na ordem apresentada.
4. O notebook utiliza um arquivo Online Retail.xlsx disponibilizado no Google Drive.
5. O carregamento dos dados é realizado automaticamente pela internet.

Notebook no Google Colab:

https://colab.research.google.com/drive/1twVCoLS6Uf9j_5z4J_PSSO6PsuB3-Su3?usp=sharing

Observação: a execução completa foi realizada no Jupyter local. A validação no ambiente do Google Colab permanece pendente devido a uma falha de conexão com o ambiente de execução.

## 8. Limitações

- A base contém registros de cancelamentos e movimentações especiais.
- Existem valores ausentes e registros duplicados.
- A maior parte dos registros está associada ao Reino Unido.
- Dezembro de 2011 contém dados somente até o dia 9.
- O período disponível não permite confirmar sazonalidade recorrente.
- Os dados não incluem informações de estoque disponível ou ruptura.

## 9. Uso de Inteligência Artificial

O desenvolvimento, a execução e a responsabilidade pelo MVP são do aluno.

O Microsoft Copilot foi utilizado como ferramenta complementar de orientação técnica, apoio à redação e verificação da consistência dos resultados.

As decisões metodológicas e conclusões apresentadas são de responsabilidade do autor.
