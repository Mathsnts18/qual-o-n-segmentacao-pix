# Qual o N? Segmentação de usuários PF e PJ pelo volume de PIX

Uma fintech trata todos os usuários da mesma forma e suspeita que Pessoas Físicas (PF) e
Pessoas Jurídicas (PJ) usam o produto de jeitos diferentes. A pergunta desta análise:

> **A partir de quantos PIX por mês faz sentido classificar um usuário como provável PJ?**

## Resposta

**Quem faz mais de 40 PIX no mês é classificado como provável PJ.**

![Probabilidade de ser PJ em função de N](img/curva-probabilidade.png)

| | Classificado como PF | Classificado como PJ |
|---|---:|---:|
| **É PF** | 4.050 | 220 |
| **É PJ** | 224 | 506 |

- **Precisão:** 70% dos usuários marcados são PJ (contra 14,6% sem olhar o número de PIX)
- **Recall:** a regra encontra 69% das empresas da base

## Dados

5.000 usuários, sendo 4.270 PF (85,4%) e 730 PJ (14,6%).

| Coluna | Descrição |
|---|---|
| `user_id` | identificador do usuário |
| `tipo_usuario` | PF ou PJ |
| `qtd_pix_mes` | PIX feitos no último mês |

## Principais achados

Nem PF nem PJ são grupos homogêneos. Cada um se divide em três:

| | Grupo baixo | Grupo intermediário | Grupo alto |
|---|---|---|---|
| **PF** | 82% dos PFs, média de 8 PIX | 13%, média de 26 | 5%, média de 60 |
| **PJ** | 31% dos PJs, média de 15 PIX | 50%, média de 80 | 19%, média de 198 |

- A média de 82 PIX dos PJs esconde três picos: o desvio de 63 vem da distância entre os grupos.
- Entre 29 e 52 PIX não existe nenhum PJ. É esse vão que sustenta o corte em 40.
- Os 220 PFs acima do corte se comportam como PJ e podem ser empresas cadastradas como pessoa física.
- Os PJs de baixo volume se comportam como PF. Baixar o corte para alcançá-los traria centenas ou milhares de PFs junto.

## Método

1. Análise exploratória: estatísticas por tipo, histogramas, violino e análise por subgrupo.
2. Teorema de Bayes para calcular `P(PJ | PIX > N)` para cada valor de N.
3. Escolha do N combinando a curva de probabilidade com a estrutura dos dados.

## Impacto no negócio

- **Comercial:** abordar os PFs com uso de empresa e oferecer a migração para uma conta PJ.
- **Marketing:** direcionar campanhas diferentes para cada segmento.
- **Produto:** adaptar a experiência para quem tem uso de empresa, com apoio à contabilidade e ao fluxo de caixa.

## Limitações

- A regra usa uma única variável e um único mês de dados.
- O corte foi escolhido e avaliado na mesma base, sem conjunto de teste.
- Os custos de cada tipo de erro não foram informados. Com eles, o N ideal pode mudar.

## Como rodar

Requer [uv](https://docs.astral.sh/uv/).

A base não está neste repositório, porque pertence ao curso. Quem tiver acesso ao exercício no curso _Pensando como Analista_ pode salvá-la em `data/base_usuarios_pix.csv` (colunas `user_id`, `tipo_usuario` e `qtd_pix_mes`).

```bash
uv sync
```

Depois, abra `qual-o-n.ipynb` no VS Code ou no Jupyter e use o kernel `.venv`.

## Créditos

Enunciado e base do exercício prático do curso _Pensando como Analista_, da Físico Turista School.
