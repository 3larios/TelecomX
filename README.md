# 📉 Análise de Churn - TelecomX

Este projeto realiza uma análise exploratória dos dados de clientes da **TelecomX**, com foco na identificação de padrões associados ao **churn** — o cancelamento de serviços por parte dos clientes. Através de gráficos e métricas, buscamos compreender quais características estão mais presentes entre os clientes que deixaram a empresa, auxiliando na criação de estratégias de retenção.

---

## 🎯 Objetivos

- Identificar os principais fatores que influenciam o cancelamento de clientes.
- Analisar características demográficas e contratuais da base.
- Explorar correlações entre variáveis (ex: tempo de contrato e churn).
- Fornecer visualizações claras para comunicar os resultados.
- Auxiliar a tomada de decisões estratégicas com base em dados.

---

## 📁 Estrutura do Projeto
TelecomX/
├── imagens/ # Gráficos gerados durante a análise
├── churn_analysis.ipynb # Notebook principal com a análise exploratória
└── README.md # Documentação do projeto


---

## 📊 Principais Visualizações

### 1. Distribuição Geral de Churn  
Mostra a proporção entre clientes que cancelaram e os que permaneceram ativos.

![Distribuição de Churn](https://raw.githubusercontent.com/3larios/TelecomX/main/statuschurn.png)

### 2. Distribuição por Gênero dos Clientes  
Visualiza a composição da base de clientes por gênero.

![Distribuição por Gênero](https://raw.githubusercontent.com/3larios/TelecomX/main/customergender.png)

> ⚠️ Outros gráficos também foram gerados com base em tempo de contrato, método de pagamento, serviços contratados, entre outros fatores.

---

## 🛠️ Tecnologias e Ferramentas

- **Python**: Linguagem base para manipulação e análise.
- **Pandas**: Manipulação e limpeza de dados.
- **Matplotlib** & **Seaborn**: Criação de gráficos e visualizações.
- **Jupyter Notebook**: Ambiente interativo para desenvolvimento.
- **Git/GitHub**: Controle de versão e hospedagem do projeto.

---

## 🔎 Funcionalidades da Análise

- Leitura e compreensão da base de dados.
- Limpeza e tratamento de dados inconsistentes.
- Criação de gráficos de distribuição para variáveis categóricas e numéricas.
- Comparação entre perfis de clientes que cancelaram e os que permaneceram.
- Geração de insights com base em correlações visuais.

---

## ✅ Conclusões

A análise identificou **padrões claros** no comportamento dos clientes da TelecomX. Alguns pontos relevantes:

- **Clientes com contratos mensais** têm maior propensão ao churn.
- **Métodos de pagamento eletrônicos** como débito automático tendem a manter clientes por mais tempo.
- **Tempo de contrato baixo** está diretamente relacionado ao cancelamento.
- Não houve diferença significativa entre os gêneros em relação ao churn.

Esses insights podem servir como base para **ações preventivas**, como campanhas específicas para clientes em risco, mudanças na estrutura contratual e estratégias personalizadas de retenção.

---

## 🚀 Próximos Passos

- Aplicar modelos de Machine Learning para prever churn.
- Criar um dashboard interativo com ferramentas como Power BI ou Plotly Dash.
- Automatizar relatórios com base em novos dados da empresa.

---

## 🤝 Contribuições

Sinta-se à vontade para abrir **Issues** ou enviar **Pull Requests**. Feedbacks são sempre bem-vindos!

---

