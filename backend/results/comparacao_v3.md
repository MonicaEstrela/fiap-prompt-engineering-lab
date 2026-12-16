# Agente v2 × buscas do v3

Gerado por `python comparar.py --v3` em 2026-12-15 22:20 · coleção `quantum_kb` · 33 perguntas (29 com resposta) · top-3 · 20 candidatos para o reranker.

| Estratégia | Hit@3 | MRR | ms/pergunta | Tokens/pergunta | Desatualizados no top-3 |
|---|---:|---:|---:|---:|---:|
| v2 | 0.90 | 0.834 | 12.4 | 304 | 0 |
| bm25 | 0.83 | 0.791 | 0.1 | 308 | 0 |
| hibrido | 0.97 | 0.872 | 12.7 | 319 | 0 |
| hibrido_rerank | 0.93 | 0.925 | 698.3 | 301 | 0 |

## Posição do trecho certo por pergunta

`—` = fora do top-10.

| Pergunta | Armadilha | v2 | bm25 | hibrido | hibrido_rerank |
|---|---|---|---|---|---|
| q01 | versao | 1 | 1 | 1 | 1 |
| q02 | versao | 1 | 7 | 3 | 1 |
| q03 | excecao | 1 | 1 | 1 | 1 |
| q04 | excecao | 1 | 1 | 1 | 1 |
| q05 | tabela | 1 | 2 | 1 | 1 |
| q06 | prazos_parecidos | 1 | 1 | 1 | 1 |
| q07 | regra_curta | 1 | 1 | 1 | 1 |
| q11 | tabela | 1 | 1 | 1 | 1 |
| q12 | excecao | 1 | 1 | 1 | 1 |
| q13 | prazos_parecidos | 1 | 1 | 1 | 1 |
| q14 | excecao | 1 | 1 | 1 | 1 |
| q16 | versao | 1 | 1 | 1 | 1 |
| q17 | excecao | 1 | 1 | 1 | 1 |
| g01 | do_grupo | 1 | 1 | 1 | 1 |
| g02 | do_grupo | 1 | 3 | 1 | 1 |
| g03 | do_grupo | 2 | 1 | 1 | 1 |
| g04 | do_grupo | 3 | 1 | 1 | 1 |
| g05 | do_grupo | 1 | 1 | 1 | 1 |
| g06 | do_grupo | 1 | — | 8 | 1 |
| g07 | do_grupo | 1 | 1 | 1 | 1 |
| g08 | do_grupo | 1 | 1 | 1 | 1 |
| g09 | do_grupo | 1 | 1 | 1 | 1 |
| g10 | do_grupo | 1 | 1 | 1 | 1 |
| r01 | nome_exato | 5 | 2 | 2 | 13 |
| r02 | nome_exato | 1 | 1 | 1 | 1 |
| r03 | giria | 5 | 1 | 1 | 4 |
| r04 | giria | 2 | 6 | 2 | 1 |
| r05 | giria | 3 | 7 | 3 | 1 |
| r06 | conversa | 8 | 6 | 2 | 2 |

## Decisão do grupo

- Estratégia escolhida para o agente v3 e por quê (com os números acima):

O Grupo 06 adotou a arquitetura híbrida com reranking no agente v3,
conforme a proposta do laboratório.

A comparação foi realizada com 33 perguntas, das quais 29
possuíam resposta na base de conhecimento.

A busca híbrida RRF apresentou o maior Hit@3 (0,97), com
latência média de recuperação de 12,7 ms por pergunta.

A estratégia híbrida com reranking apresentou o maior MRR
(0,925), contra 0,834 do agente v2, e reduziu o contexto
médio de 304 para 301 tokens por pergunta.

Entretanto, o reranking aumentou a latência para 698,3 ms
por pergunta e reduziu o Hit@3 de 0,97 para 0,93 em relação
à busca híbrida sem reranking.

Foram observadas regressões nas perguntas r01 e r03.
Portanto, o reranking não apresentou superioridade em
todos os critérios avaliados.

Para um cenário de produção, a busca híbrida RRF apresenta
o melhor equilíbrio inicial entre recuperação e latência.

Todas as estratégias mantiveram zero trechos desatualizados.

## Calibração do limiar

A calibração do reranker foi realizada separadamente com
27 perguntas, sendo 23 com resposta e 4 sem resposta.

- Limiar anterior: 0,84 (similaridade vetorial).
- Novo limiar sugerido: -0,941 (logit do reranker).
- Hit@1, Hit@3 e Hit@5: 23/23.
- Perguntas válidas abaixo do novo limiar: 3 de 23.
- Perguntas sem resposta acima do novo limiar: 0 de 4.
- Candidatos: 20.
- Top-k: 3.

O limiar -0,941 foi selecionado como ponto de partida
conservador, buscando reduzir abstenções indevidas sem
liberar perguntas sem evidência no conjunto calibrado.

O resultado não garante ausência de respostas inventadas
pelo LLM. A avaliação de geração e os testes de regressão
serão necessários para validar o comportamento final.

