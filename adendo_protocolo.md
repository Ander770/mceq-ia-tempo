# Adendo ao protocolo: análise complementar com 4 grupos

**Data:** 27/11/2026, registrado antes de executar a análise.

**Motivo:** na orientação de 26/11/2026, o professor recomendou dividir os dados em mais grupos, com pelo menos 30 issues em cada um. Esta análise é complementar e não substitui o teste principal do protocolo (teste t pareado).

**Pergunta:** o tempo total de implementação é diferente entre tarefas curtas e longas, feitas com e sem IA? O efeito da IA muda conforme a complexidade da tarefa?

**Grupos (4):** a condição (sem IA / com IA) cruzada com a complexidade estimada pelo desenvolvedor antes do sorteio (`predicted_time_no_ai`):

| Grupo | Critério | n |
|---|---|---|
| Curta / Sem IA | estimada em até 60 min, sem IA | 41 |
| Curta / Com IA | estimada em até 60 min, com IA | 48 |
| Longa / Sem IA | estimada em mais de 60 min, sem IA | 62 |
| Longa / Com IA | estimada em mais de 60 min, com IA | 79 |

Base: as mesmas 230 issues do teste principal (após excluir as 16 sem tempo pós-revisão). O corte de 60 minutos foi fixado antes da análise e não será alterado.

**Variável dependente:** logaritmo natural do tempo total de implementação (minutos).

**Hipóteses:**
- H0: a média do log do tempo é igual nos 4 grupos.
- H1: pelo menos um grupo tem média diferente.

**Teste (α = 0,05):**
1. Pressupostos: Shapiro-Wilk nos resíduos e Levene entre os grupos.
2. Se os dois forem atendidos: ANOVA de um fator, com Tukey HSD nas comparações entre pares e η² como tamanho de efeito.
3. Se algum falhar: Kruskal-Wallis, com Mann-Whitney par a par corrigido por Holm e ε² como tamanho de efeito.
4. Complemento: ANOVA de dois fatores (IA × complexidade) com o desenvolvedor como bloco, para testar a interação.

**Limitação:** issues de um mesmo desenvolvedor não são independentes. O modelo com o desenvolvedor como bloco (item 4) reduz esse problema.
