# Tempo de implementação com e sem IA

Projeto final da disciplina Métodos de Computação Experimental e Quantitativa (MCEQ), Engenharia de Software, PUC-Campinas, 2º semestre de 2026.

**Equipe:** Anderson Lucas do Nascimento Gondim, Daniel Henrique Inoue Jange, Pedro Facine Nery

## Pergunta de pesquisa

Em tarefas reais de desenvolvimento open-source, o uso permitido de ferramentas de IA generativa por desenvolvedores experientes altera o tempo total de implementação das issues, em comparação ao desenvolvimento sem IA?

- H0: não há diferença na média do log do tempo total de implementação, por desenvolvedor, entre tarefas com IA e sem IA
- H1 (bilateral): há diferença

Desenho: pareado por desenvolvedor (16 desenvolvedores fizeram tarefas nas duas condições).

## Dados

- **Origem:** METR, estudo "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity" (Becker et al., 2025, arXiv:2507.09089)
- **Repositório original:** https://github.com/METR/Measuring-Early-2025-AI-on-Exp-OSS-Devs
- **Arquivo usado:** `data_complete.csv` (246 tarefas, 16 desenvolvedores)
- **Data de acesso:** 16/11/2026
- **Licença:** o repositório original não declara licença. Por isso o arquivo não é redistribuído aqui: o script `baixar_dados.py` baixa direto da fonte.
- **Tipo de estudo:** experimento publicado (cada tarefa foi sorteada para ser feita com ou sem IA)

## Como reexecutar

**Pelo Google Colab (mais fácil):** abrir `analise.ipynb` no Colab e usar *Ambiente de execução → Executar tudo*. O notebook baixa os dados sozinho.

**No computador:**
1. Instalar as bibliotecas: `pip install -r requirements.txt`
2. Baixar os dados: `python baixar_dados.py` (o arquivo vai para `dados/brutos/`)
3. Abrir e executar `analise.ipynb` do início ao fim

## Análise complementar (4 grupos)

Recomendada na orientação de 26/11/2026 e registrada em `adendo_protocolo.md` antes de ser executada. Compara 4 grupos: complexidade estimada antes do sorteio (curta: até 60 min; longa: mais de 60 min) × condição (sem IA / com IA). Está na parte 11 do notebook.

## Estrutura

```
protocolo.pdf         protocolo de 1 página (escrito antes da análise)
adendo_protocolo.md   plano da análise complementar com 4 grupos (escrito antes de executá-la)
analise.ipynb         análise completa: limpeza, descritiva, figuras e testes
baixar_dados.py       script que baixa os dados da fonte original
requirements.txt      bibliotecas usadas
figura1.png           Figura 1 do artigo (teste principal), gerada pela parte 6
figura2.png           Figura 2 (4 grupos), gerada pela parte 11
dados/brutos/         dados originais, criados pelo script (não editar à mão)
dados/limpos/         dados limpos, gerados pela análise
```
