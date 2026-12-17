# Teste de Nivelamento — Inteligência Artificial

Exercícios de Python puro que preparam a base da disciplina: junção de tabelas, estatística descritiva, divisão treino/teste e tratamento de dados nulos, validados por testes automáticos.

## Sobre

O notebook gera duas tabelas simuladas de 200 alunos (notas e presença) e resolve as questões **sem bibliotecas de análise**, só com listas e dicionários:

| Questão | O que faz |
|---|---|
| 1. Manipulação de dados | *Inner join* manual pela chave `aluno_id`, mantendo só alunos com presença ≥ 75% |
| 2. Estatística | Média e desvio padrão amostral (N − 1) das horas de estudo |
| 3. Divisão manual | Separação em treino e teste por fatiamento, com proporção configurável |
| 4. Dados nulos | Troca de notas ausentes pela média das notas válidas |
| 5 e 6. Cálculo e agrupamento | Questões finais do teste, com verificação automática |

O pandas entra só nos testes, para conferir as respostas.

## Resultado

Os 6 testes automáticos (`unittest`) passam:

```
Ran 6 tests in 0.060s

OK
```

## Tecnologias

Python · `unittest` · pandas (verificação) · Google Colab

## Como executar

1. Abra `Teste_de_Nivelamento .ipynb` no [Google Colab](https://colab.research.google.com/) ou no Jupyter.
2. Execute as células em ordem. A penúltima grava `teste_nivelamento.py` e a última roda os testes.

## Contexto

Teste de nivelamento da disciplina **Inteligência Artificial** — Sistemas de Informação, Universidade Federal do Amapá (Unifap).
