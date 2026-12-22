# Oi, eu sou Sara Gibmaier 👋

## Sou formada em Ciência da Computação pela Unoesc Videira. Gosto de análise de dados, automação e desenvolvimento web.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/saragibmaier)

# Meu TCC: prever o desempenho de anúncios

### Qual modelo prevê melhor o ROAS e o CPA de amanhã: ARIMA, Prophet ou XGBoost?

Foi o que Nicole Tomazoni Pelentir e eu investigamos, com orientação da Dra. Luciana Menon. ROAS é o retorno sobre o investimento em anúncios; CPA é o custo por aquisição.

![Erro médio em relação ao baseline. ROAS: XGBoost 38,5% menor e Prophet 33,9% menor. CPA: Prophet 43% menor.](tcc-resultados.svg)

### O Prophet teve o menor erro no CPA e o XGBoost, no ROAS.

Nos dois casos, a diferença entre eles não foi estatisticamente significativa (Friedman e Nemenyi, α = 0,05).

<details>
<summary><h3>📊 Ver os números</h3></summary>

| Métrica | Menor erro | MAE | Redução vs. baseline |
|---|---|---|---|
| **ROAS** | XGBoost | 25,68 | 38,5% |
| **CPA** | Prophet | R$ 1,14 | 43,0% |

</details>

<details>
<summary><h3>🔬 Ver como testamos</h3></summary>

- 608 dias de dados reais de mídia paga e vendas de uma empresa de cosméticos.
- 92 previsões fora da amostra de treino inicial, de junho a agosto de 2026.
- Previsão de um dia à frente, com novo treino a cada dia (walk-forward).
- Baseline: mediana móvel de 15 dias.

</details>

O código fica em repositório privado porque inclui os dados da empresa.

# Projeto em destaque

## [Compiladores_meme](https://github.com/wizard-afk/Compiladores_meme)

Uma linguagem de programação feita de memes brasileiros, com um compilador que a traduz para Python. Tem lexer, parser e gerador de código próprios, sem bibliotecas externas.

```text
olha ela saudar(nome):
    devolva "Oi, " + nome

receba visitante = "GitHub"
Posso fala?(saudar(visitante))
```

<details>
<summary><h3>🐍 Ver o Python que ele gera</h3></summary>

```python
def saudar(nome):
    return ('Oi, ' + nome)
visitante = 'GitHub'
print(saudar(visitante))
```

Saída: `Oi, GitHub`

</details>

# Automação

## [Assistente de investimentos](https://github.com/wizard-afk/dio-lab-assistente-investimentos-rpa-n8n)

Fluxo em n8n e Python que cruza o perfil de cada cliente com opções de investimento e gera mensagens personalizadas. Feito em um desafio da DIO.

# Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
