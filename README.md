# 📊 Projeto — Clusterização de Espécies de Pinguins com K-Means

<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/787fa040-f186-4a29-94a0-7c9efcf224bf" />

Aplicação do algoritmo K-Means para identificar agrupamentos naturais em dados morfológicos de pinguins, comparando os clusters encontrados com as espécies conhecidas.

## 📌 Sobre o Projeto

Este projeto aplica técnicas de Machine Learning não supervisionado utilizando o algoritmo K-Means para explorar padrões presentes no dataset Palmer Penguins.

O objetivo é investigar se características físicas dos pinguins, como comprimento e profundidade do bico, comprimento das nadadeiras e massa corporal, são suficientes para formar agrupamentos naturais semelhantes às espécies existentes, sem utilizar previamente a informação da classe.

## 🎯 Problema de Negócio / Pergunta de Pesquisa
*Problema:* Identificar grupos naturalmente semelhantes em uma base de dados biológicos sem utilizar rótulos previamente conhecidos.

*Objetivo:* Aplicar o algoritmo K-Means para segmentar indivíduos em grupos com base em características físicas e avaliar visualmente se esses agrupamentos correspondem às espécies presentes no dataset.

Público / Impacto

*Este tipo de abordagem pode ser utilizado por:*

- pesquisadores em biologia;

- cientistas de dados;

- profissionais de ecologia;

- equipes que trabalham com descoberta de padrões em grandes volumes de dados.

## 📊 Fonte de Dados
*Origem:* Dataset Palmer Penguins, disponibilizado através da biblioteca Seaborn (sns.load_dataset('penguins')).

Variáveis utilizadas

Após o tratamento dos dados foram utilizadas apenas variáveis numéricas:

- bill_length_mm

- bill_depth_mm

- flipper_length_mm

- body_mass_g

As colunas categóricas foram removidas antes da modelagem.

Variáveis originais do dataset

O notebook descreve inicialmente as seguintes informações:

species

island

bill_length_mm

bill_depth_mm

flipper_length_mm

body_mass_g

sex

#### Pré-processamento realizado

Foi solicitado e executado:

- remoção de valores ausentes;

- exclusão das variáveis categóricas;

- manutenção apenas das variáveis numéricas;

- padronização dos dados utilizando StandardScaler antes da aplicação do algoritmo.

## 🛠 Tecnologias Utilizadas
- Python

- pandas

- seaborn

- plotly.express

- plotly.graph_objects

- Machine Learning

- scikit-learn

- KMeans

- StandardScaler

*Ambiente:* Jupyter Notebook

## 🔍 Metodologia
*Coleta dos dados:* Leitura do dataset Palmer Penguins utilizando a biblioteca Seaborn.

### Limpeza e tratamento
- identificação e remoção dos valores ausentes;

- remoção das colunas categóricas;

- seleção apenas das variáveis numéricas.

- Análise exploratória (EDA)

Foi utilizada a função pairplot para visualizar as relações entre as variáveis e identificar possíveis agrupamentos antes da modelagem.

### Padronização

As variáveis foram normalizadas utilizando StandardScaler, evitando que atributos em escalas maiores influenciassem excessivamente o algoritmo.

### Modelagem

Aplicação do algoritmo K-Means com:

número de clusters = 3
inicialização baseada nos centroides
agrupamento considerando as quatro variáveis numéricas.
Visualização

Foram construídos gráficos de dispersão apresentando:

os pontos pertencentes a cada cluster;
a localização dos centroides encontrados pelo algoritmo.
📈 Resultados
Modelo aplicado

K-Means

Número de clusters: 3

Visualizações produzidas

O notebook solicita dois gráficos de dispersão:

bill_length_mm × bill_depth_mm
outro gráfico utilizando uma combinação diferente das variáveis

Essas visualizações permitem observar a separação dos clusters e a posição dos centroides.

Explorar o algoritmo de clustering K-means aplicado a um contexto diferente do usual. Em vez de segmentar perfis de viajantes ou clientes de e-commerce, vamos usar dados biológicos para segmentar diferentes espécies de pinguins com base em características físicas. Esta abordagem destaca a versatilidade do K-means para diversas áreas além de vendas.

• Implementação da técnica RFV (Recência, Frequência e Valor) para segmentação de espécies de pinguins.

• Utilização de algoritmos de agrupamento como K-means e métodos hierárquicos, em dados biológicos para segmentar diferentes espécies de pinguins com base em características físicas.

• Criação de aplicação interativa de gráficos para análise e visualização dos segmentos. Esta abordagem destaca a versatilidade do K-means para diversas áreas além de vendas e marketing.

## 👩‍💻 Sobre a Autora

Desenvolvido por Marina Napoleão — Cientista de Dados / Analista de Dados. 
### LinkedIn <https://www.linkedin.com/in/marina-napoleao/>
### GitHub <https://github.com/marinanapoleao> 
