# 📊 Exemplo Básico de Data Science com Python

## 🎯 Objetivo do Exemplo

Demonstrar, de forma simples, como utilizar Python para:
- Criar um conjunto de dados
- Organizar os dados em uma tabela
- Realizar uma análise básica

---

## 1. Criando um Conjunto de Dados

Neste exemplo, vamos trabalhar com notas de alunos.

```python
import pandas as pd

dados = {
    "Aluno": ["Ana", "Bruno", "Carlos", "Daniela"],
    "Nota": [8.5, 7.0, 9.2, 6.8]
}
```

## 2. Criando um DataFrame

O DataFrame é uma estrutura de dados em forma de tabela, muito usada em Data Science.

```python
df = pd.DataFrame(dados)
print(df)
```

**📌 Saída esperada:**

| Aluno | Nota |
|-------|------|
| Ana | 8.5 |
| Bruno | 7.0 |
| Carlos | 9.2 |
| Daniela | 6.8 |

## 3. Análise Básica dos Dados

### 3.1 Média das notas

```python
media = df["Nota"].mean()
print("Média das notas:", media)
```

### 3.2 Maior nota

```python
maior_nota = df["Nota"].max()
print("Maior nota:", maior_nota)
```

### 3.3 Menor nota

```python
menor_nota = df["Nota"].min()
print("Menor nota:", menor_nota)
```

## 4. Conclusão

Com poucas linhas de código, foi possível:

- Organizar dados
- Visualizar informações
- Extrair conhecimento simples a partir dos dados

Esse é o primeiro passo em Data Science com Python.

## 📝 Atividade Proposta

1. Adicione mais um aluno e uma nota ao conjunto de dados.
2. Calcule a média novamente.
3. Descubra quantos alunos têm nota maior ou igual a 7.

**📌 Próximo passo:** Visualização de dados com gráficos simples.
