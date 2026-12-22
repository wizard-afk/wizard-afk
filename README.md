# Oi, eu sou Sara Gibmaier 👋

Sou formada em Ciência da Computação pela Unoesc Videira. Gosto de análise de dados, automação e desenvolvimento web.

Também sou voluntária no LEO Clube, na preparação de lideranças e campanhas.

[LinkedIn](https://www.linkedin.com/in/saragibmaier)

## Meu TCC: prever o desempenho de anúncios

**Qual modelo prevê melhor o ROAS e o CPA de amanhã: ARIMA, Prophet ou XGBoost?** Foi o que Nicole Tomazoni Pelentir e eu investigamos, com orientação da Dra. Luciana Menon. ROAS é o retorno sobre o investimento em anúncios; CPA é o custo por aquisição.

![Erro médio em relação ao baseline. ROAS: XGBoost 38,5% menor e Prophet 33,9% menor. CPA: Prophet 43% menor.](tcc-resultados.svg)

| Métrica | Menor erro | MAE | Redução vs. baseline |
|---|---|---|---|
| **ROAS** | XGBoost | 25,68 | 38,5% |
| **CPA** | Prophet | R$ 1,14 | 43,0% |

**O que concluímos:** o Prophet teve o menor erro no CPA e o XGBoost, no ROAS. Nos dois casos, a diferença entre eles não foi estatisticamente significativa (Friedman e Nemenyi, α = 0,05).

**Como testamos:**

- 608 dias de dados reais de mídia paga e vendas de uma empresa de cosméticos.
- 92 previsões fora da amostra de treino inicial, de junho a agosto de 2026.
- Previsão de um dia à frente, com novo treino a cada dia (walk-forward).
- Baseline: mediana móvel de 15 dias.

O código fica em repositório privado porque inclui os dados da empresa.

## Projeto em destaque

### [Compiladores_meme](https://github.com/wizard-afk/Compiladores_meme)

Uma linguagem de programação feita de memes brasileiros, com um compilador que a traduz para Python. Tem lexer, parser e gerador de código próprios, sem bibliotecas externas.

```text
olha ela saudar(nome):
    devolva "Oi, " + nome

receba visitante = "GitHub"
Posso fala?(saudar(visitante))
```

## Automação

### [Assistente de investimentos](https://github.com/wizard-afk/dio-lab-assistente-investimentos-rpa-n8n)

Fluxo em n8n e Python que cruza o perfil de cada cliente com opções de investimento e gera mensagens personalizadas. Feito em um desafio da DIO.

## Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![C%23](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
