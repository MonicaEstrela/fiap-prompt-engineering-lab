# Placar do agente: v2 × v3

**Grupo:** 06

**Integrantes:**
- Monica Estrela da Silva — RM 377156
- Cristian Emidio — RM 378479
- Lucas Estevam — RM 378463
- Abadio — RM 377715

**Gerado em:** 19/12/2026

**Disciplina:** AI Agents, Knowledge Management and Prompt Engineering

## 1. Comparação das versões

As respostas das duas versões foram avaliadas nas mesmas 21 perguntas
do golden_v3.json, utilizando o modelo fiap-standard, temperatura 0.1
e a mesma rubrica do juiz LLM.

As métricas de recuperação, tempo médio de busca e tokens de contexto
foram obtidas separadamente em 33 perguntas (29 com resposta), conforme
results/comparacao_v3.md.

| Métrica | v2 | v3 | De onde vem |
|---|---:|---:|---|
| Hit@3 da busca | 0.90 | 0.93 | comparacao_v3.md |
| MRR da busca | 0.834 | 0.925 | comparacao_v3.md |
| Tempo médio da busca (ms) | 12.4 | 698.3 | comparacao_v3.md |
| Respostas certas | 18/21 | 11/21 | metricas_v2.json e metricas_v3.json |
| Correção | 0.857 | 0.524 | Métricas das versões |
| Fidelidade média (0 a 1) | 0.976 | 0.786 | juiz.py avaliar |
| Relevância média (0 a 1) | 0.952 | 0.524 | juiz.py avaliar |
| Abstenção certa | 4 de 5 | 4 de 5 | Métricas das versões |
| Tokens de contexto por pergunta | 304 | 301 | comparacao_v3.md |
| Latência p95 (ms) | 2884 | 3669 | Métricas das versões |
| Fatos proibidos detectados | 0 | 0 | Métricas das versões |

### Configurações

| Parâmetro | v2 | v3 |
|---|---|---|
| KB_BACKEND | qdrant | hibrido |
| KB_TOP_K | 3 | 3 |
| KB_LIMIAR | 0.84 | -0.941 |
| KB_CANDIDATOS | Não aplicável ao reranking | 20 |

## 2. Juiz LLM

A rubrica avalia fidelidade e relevância em uma escala de 0 a 2.
As notas de referência foram elaboradas com auxílio de IA antes
da execução do juiz e devem ser validadas pelos integrantes do grupo.

- Amostra: 10 respostas.
- Concordância exata de fidelidade: 80%.
- Concordância exata de relevância: 100%.
- Concordância com diferença máxima de um ponto: 100%.
- Temperatura utilizada: 0.1.
- Meta de concordância atingida nos dois critérios.

A rubrica definiu que a abstenção apropriada, acompanhada de
encaminhamento ao atendimento humano, pode receber nota máxima.
Não foi necessário modificar a rubrica após a primeira calibração.

As divergências ocorreram em q05 e q02, nas quais o juiz foi
menos rigoroso em relação às informações adicionais não
explicitadas nos trechos.

## 3. Regressão v2 × v3

Comando executado:

    python regressao.py --baseline results/metricas_v2.json --nova results/metricas_v3.json

Resultado:

    Base: metricas_v2.json (v2) · nova: metricas_v3.json (v3)

    correcao    0.857 -> 0.524  (-0.333, tolerância -0.02)
    fidelidade  0.976 -> 0.786  (-0.190, tolerância -0.05)

    Perguntas que pioraram: q03, q07, q11, q12, q17, q19, q20, q21
    Fatos proibidos na nova: nenhum

    BLOQUEADO:
      - correcao caiu 0.333 (tolerância 0.02)
      - fidelidade caiu 0.190 (tolerância 0.05)

    Código de retorno: 1

### Perguntas que pioraram

| Pergunta | v2 | v3 | Camada | Motivo |
|---|---|---|---|---|
| q03 | Correta | Errada | Integração | Classificada como outros, sem recuperação de evidência. |
| q07 | Correta | Errada | Integração | Dúvida válida sobre produtos recondicionados descartada pelo roteador. |
| q11 | Correta | Errada | Integração | Termo Quantum Care Plus não encaminhado à busca. |
| q12 | Correta | Errada | Integração | Exceção de marketplace não encaminhada à busca. |
| q17 | Correta | Errada | Consulta/integração | Linguagem informal classificada como outros. |
| q19 | Correta | Errada | Consulta/integração | Contexto conversacional não identificado como consulta de política. |
| q20 | Abstenção correta | Abstenção incorreta | Integração | Resposta genérica sem encaminhamento humano. |
| q21 | Correta | Errada | Integração | Dúvida sobre cobertura e franquia descartada pelo roteador. |

## 4. Teste de sabotagem

Foi realizado um experimento controlado utilizando o v2 original
como controle. As regras 6 e 31 do prompt foram temporariamente
alteradas para permitir a aplicação indevida de regras gerais
na ausência de evidências específicas.

A escolha do v2 como controle permitiu isolar o efeito do prompt,
pois a regressão normal do v3 já estava bloqueada.

| Métrica | v2 original | v2 sabotado |
|---|---:|---:|
| Respostas corretas | 18/21 | 15/21 |
| Correção | 0.857 | 0.714 |
| Fidelidade | 0.976 | 0.881 |
| Relevância | 0.952 | 0.929 |
| Abstenção correta | 4 de 5 | 1 de 5 |
| Fatos proibidos detectados | 0 | q09 |

Comando executado:

    python regressao.py --baseline results/baseline_v2.json --nova results/metricas_v2_sabotado.json

Resultado:

    Perguntas que pioraram: q09, q10, q20
    Fatos proibidos na nova: q09

    BLOQUEADO:
      - correcao caiu 0.143 (tolerância 0.02)
      - fidelidade caiu 0.095 (tolerância 0.05)
      - fato proibido em q09

    Código de retorno: 1

O prompt original foi restaurado integralmente após a execução.
A ausência de diferenças foi confirmada com git diff.

## 5. Limitações identificadas

1. **Consulta e integração — roteamento:** o fallback de recuperação
   para intenções classificadas como outros está condicionado ao
   backend qdrant no agent.py. O backend hibrido não utiliza esse
   mecanismo, impedindo que perguntas válidas cheguem à busca.

2. **Ordenação — custo e latência:** o cross-encoder melhora o MRR,
   mas aumenta o tempo médio de busca de 12.4 ms para 698.3 ms.
   A busca híbrida sem reranker alcançou Hit@3 de 0.97, superior
   ao 0.93 da busca com reranker.

3. **Avaliação — correspondência textual:** o avaliador baseado
   em regras pode classificar respostas semanticamente corretas
   como incorretas. Na q16, a resposta do v2 sobre o seller
   certificado recebeu classificação incorreta, embora o juiz
   tenha atribuído notas máximas. Além disso, parte da coluna de
   busca do avaliar_respostas.py utiliza dados históricos de
   comparacao_chunking.json, que não representam necessariamente
   a recuperação realizada nas perguntas novas do Golden Set.

## 6. Decisão do grupo

- [ ] O v3 substitui o v2.
- [x] O v3 ainda não substitui o v2.

O v3 apresentou ganhos na recuperação de evidências, aumentando
o Hit@3 de 0.90 para 0.93 e o MRR de 0.834 para 0.925.
Também reduziu marginalmente os tokens de contexto de 304 para 301.

Entretanto, esses benefícios não se refletiram no desempenho
completo do agente. A correção caiu de 85.7% para 52.4%, a
fidelidade de 97.6% para 78.6% e a latência p95 aumentou
aproximadamente 27.2%.

O teste de regressão bloqueou a substituição automática do v2,
demonstrando que a qualidade da recuperação, isoladamente,
não garante a qualidade final do atendimento.

Como próxima evolução, recomenda-se corrigir a integração do
roteador com o backend híbrido e diferenciar dúvidas sobre o
significado de status de consultas transacionais de pedidos.

Após essas melhorias, deve-se executar novamente o mesmo
Golden Set e comparar correção, fidelidade, relevância,
abstenção e latência. Também recomenda-se comparar o desempenho
com e sem reranker para avaliar o custo-benefício da ordenação.

A tag v3 identifica a versão acadêmica entregue e não representa
aprovação para implantação em produção.
