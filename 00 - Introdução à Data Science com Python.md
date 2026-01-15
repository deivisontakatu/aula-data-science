# 📊 Aula 01 – Introdução à Data Science com Python

## 🎯 Objetivo da Aula

Apresentar os conceitos fundamentais de **Data Science**, contextualizando sua importância, áreas de atuação e o papel da linguagem **Python** no processo de análise de dados. Ao final da aula, o estudante deverá compreender:

- O que é Data Science  
- Onde é aplicada  
- O ciclo básico de um projeto de dados  
- Por que Python é amplamente utilizado nessa área  

---

## 1. O que é Data Science?

**Data Science (Ciência de Dados)** é uma área interdisciplinar que combina:

- Estatística
- Matemática
- Programação
- Conhecimento do domínio do problema

com o objetivo de **extrair conhecimento e gerar valor a partir de dados**.

Ela permite identificar padrões, prever comportamentos e apoiar a tomada de decisões baseada em dados.


::contentReference[oaicite:0]{index=0}


---

## 2. Onde a Data Science é aplicada?

A Ciência de Dados está presente em diversas áreas, como:

- 📈 **Negócios e Marketing** (análise de clientes, previsões de vendas)
- 🏥 **Saúde** (diagnósticos, análise de exames)
- 💳 **Finanças** (detecção de fraudes, análise de risco)
- 🤖 **Inteligência Artificial** (machine learning, visão computacional)
- 🌐 **Tecnologia** (recomendação de produtos, análise de logs)

---

## 3. O Papel do Python na Data Science

Python é uma das linguagens mais utilizadas em Data Science devido a:

- Sintaxe simples e legível
- Grande comunidade
- Extenso ecossistema de bibliotecas

Principais bibliotecas utilizadas:

- **NumPy** – cálculos numéricos
- **Pandas** – manipulação e análise de dados
- **Matplotlib / Seaborn** – visualização de dados
- **Scikit-learn** – machine learning


::contentReference[oaicite:1]{index=1}


---

## 4. Ciclo Básico de um Projeto de Data Science

Um projeto típico de Data Science segue as etapas:

1. **Coleta de dados**
2. **Limpeza e preparação**
3. **Análise exploratória**
4. **Modelagem**
5. **Avaliação**
6. **Comunicação dos resultados**


::contentReference[oaicite:2]{index=2}


---

## 5. Primeiro Contato com Python para Dados

Exemplo simples em Python:

```python
import pandas as pd

dados = {
    "Aluno": ["Ana", "Bruno", "Carlos"],
    "Nota": [8.5, 7.0, 9.2]
}

df = pd.DataFrame(dados)
print(df)
