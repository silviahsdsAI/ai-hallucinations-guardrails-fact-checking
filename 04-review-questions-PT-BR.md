# AI Hallucinations, Guardrails & Fact-Checking

## Parte 4 — Questões de Revisão e Gabarito Comentado

**Autora:** Silvia H. Santos  
**Área:** AI Evaluation | Responsible AI | Quality Assurance  
**Idioma:** Português Brasileiro (PT-BR)  
**Projeto:** Miniguia de Estudos — Inteligência Artificial Generativa

---

## Introdução

Esta quarta parte do miniguia apresenta cinco questões de múltipla escolha destinadas a testar e consolidar a compreensão dos seguintes conceitos:

- Alucinações em inteligência artificial.
- Guardrails de entrada e controles de ação.
- Retrieval-Augmented Generation (RAG).
- Verificação de fatos (Fact-Checking).
- Supervisão humana (Human-in-the-Loop).

As questões utilizam cenários ilustrativos para estimular o raciocínio crítico, a identificação de riscos e a avaliação fundamentada de sistemas de inteligência artificial.

---

## Questões de Revisão

### Questão 1 — Alucinações em IA: Identificação do Erro versus Hipóteses de Causa

**Cenário prático**

Um analista de inteligência de negócios consulta um assistente de IA para resumir o relatório de desempenho de um fornecedor.

Na resposta, o assistente afirma categoricamente que o fornecedor foi multado em R$ 10 milhões no último trimestre por descumprimento contratual.

Entretanto, o relatório original não contém qualquer menção a multas.

**Pergunta**

Como se deve diferenciar a caracterização do erro das hipóteses sobre suas causas?

**(A)** A geração da informação comprova que o modelo sofreu um ataque externo de prompt injection, descartando outras possíveis causas.

**(B)** O erro é classificado como uma falha determinística de hardware, cuja causa única e comprovada é a velocidade do servidor.

**(C)** A saída apresenta uma alucinação em relação ao contexto fornecido. Possíveis causas incluem limitações nos dados de treinamento, falta de ancoragem ou métodos de geração, mas a causa exata não pode ser determinada apenas pelo cenário.

**(D)** A identificação do erro permite afirmar com certeza que sua única causa foi a presença de termos ofensivos no prompt de entrada.

---

### Questão 2 — Arquitetura de Guardrails: Entrada versus Controles de Ação

**Cenário prático**

Um engenheiro de software está projetando a arquitetura de segurança de um agente autônomo de IA em um sistema corporativo.

Ele precisa implementar duas defesas distintas:

1. Identificar tentativas de manipulação do modelo por meio de instruções maliciosas.
2. Impedir a execução não autorizada de exclusões irreversíveis em bancos de dados ou chamadas de APIs de alto impacto.

**Pergunta**

Qual alternativa organiza corretamente essas camadas de proteção e suas atribuições?

**(A)** Filtros e proxies de entrada inspecionam as mensagens recebidas para identificar possíveis ataques. Controles de ação analisam as operações propostas, aplicam regras de autorização e podem exigir aprovação humana antes da execução de ações críticas.

**(B)** Filtros de entrada oferecem garantia absoluta contra comandos maliciosos, tornando desnecessárias as restrições de acesso e a supervisão na camada de ferramentas.

**(C)** Controles de ação atuam exclusivamente reescrevendo o prompt do sistema no início da conversa, dispensando verificações durante chamadas de APIs externas.

**(D)** A supervisão de entrada substitui inteiramente os controles de ação, pois agentes autônomos nunca tentam utilizar ferramentas incorretas ou realizar operações fora do escopo autorizado.

---

### Questão 3 — RAG e suas Limitações

**Cenário prático**

Uma equipe de suporte ao cliente integra a arquitetura Retrieval-Augmented Generation (RAG) ao chatbot da empresa para fundamentar suas respostas nos manuais técnicos oficiais disponíveis na base de conhecimento.

**Pergunta**

Qual alternativa descreve corretamente o funcionamento e as limitações dessa implementação?

**(A)** O RAG transforma o modelo de linguagem probabilístico em um sistema determinístico infalível, garantindo 100% de precisão factual.

**(B)** O RAG elimina a necessidade de gestão documental, pois ignora automaticamente documentos desatualizados ou expirados.

**(C)** O RAG altera permanentemente os pesos de treinamento do modelo durante a inferência.

**(D)** O RAG pode reduzir alucinações ao fundamentar a geração em documentos recuperados, mas não garante a eliminação total de erros. Métricas de fidelidade, como as disponíveis no framework RAGAS, podem auxiliar na avaliação da aderência da resposta ao contexto.

---

### Questão 4 — Verificação de Fatos e Google Fact Check Tools API

**Cenário prático**

Um desenvolvedor de uma plataforma de verificação de fatos precisa integrar ferramentas do Google ao seu fluxo de trabalho para consultar checagens existentes e gerenciar marcações estruturadas de artigos.

**Pergunta**

Qual alternativa descreve adequadamente o escopo funcional dessas ferramentas?

**(A)** A Claim Search API reescreve automaticamente as respostas de qualquer LLM em tempo real para corrigir alucinações.

**(B)** A Claim Search API permite consultar resultados de verificações de fatos existentes, enquanto a ClaimReview Read/Write API foi documentada como uma ferramenta para usuários autorizados gerenciarem marcações ClaimReview de seus próprios artigos.

**(C)** A ClaimReview Read/Write API altera os parâmetros de geração dos modelos de linguagem, tornando suas respostas imunes a erros factuais.

**(D)** A Fact Check Tools API substitui mecanismos de RAG e permite que qualquer usuário altere marcações de sites de terceiros sem autorização.

---

### Questão 5 — Supervisão Humana e Desafios de Governança

**Cenário prático**

Em um sistema de automação corporativa, um agente de IA executa tarefas rotineiras de baixo risco de forma autônoma, mas exige autorização humana para ações de alto risco ou potencialmente irreversíveis.

**Pergunta**

Qual afirmação descreve corretamente o papel e as limitações da supervisão humana?

**(A)** A presença de supervisores humanos garante a eliminação total de falhas operacionais.

**(B)** A supervisão humana é dispensável, pois agentes autônomos possuem capacidade absoluta de autorreflexão e não cometem erros de julgamento.

**(C)** A supervisão humana é uma salvaguarda importante para ações críticas, mas apresenta limitações práticas, como fadiga de alertas (Alert Fatigue) e viés de automação (Automation Bias).

**(D)** O viés de automação corresponde à tendência sistemática dos operadores humanos de rejeitar todas as recomendações corretas produzidas pelo sistema.

---

## Gabarito

| Questão | Resposta correta | Competência avaliada |
|---|---|---|
| 1 | C | Identificação de alucinações e análise causal |
| 2 | A | Arquitetura de segurança e guardrails |
| 3 | D | Avaliação de RAG e fundamentação contextual |
| 4 | B | Fact-Checking e compreensão de APIs |
| 5 | C | Supervisão humana e governança de IA |

---

## Gabarito Comentado

### Questão 1 — Resposta C

**Fundamentação técnica**

A afirmação sobre a multa não está fundamentada no relatório original.

Considerando que a tarefa solicitada era resumir o documento, a introdução de uma informação não sustentada pelo contexto caracteriza uma falha de fundamentação, compatível com uma alucinação contextual.

A ausência dessa informação no relatório não comprova, isoladamente, que a multa nunca ocorreu no mundo real.

A identificação do erro deve ser diferenciada da investigação de sua causa.

Possíveis fatores incluem:

- Limitações nos dados de treinamento.
- Falta de fundamentação contextual.
- Métodos e parâmetros de geração.
- Falhas na recuperação de informações.
- Interpretação inadequada das instruções.

Determinar a causa específica exige evidências adicionais, registros de execução e, quando aplicável, testes controlados.

**Análise das alternativas incorretas**

- **A:** Não existem evidências suficientes para confirmar um ataque de prompt injection.
- **B:** O cenário não apresenta evidências de falha de hardware ou relação causal com a velocidade do servidor.
- **D:** Não há fundamento para atribuir o erro exclusivamente à presença de linguagem ofensiva.

**Aplicação em AI Evaluation**

Um avaliador deve identificar o erro observável, documentar as evidências disponíveis e evitar atribuir causas sem comprovação.

---

### Questão 2 — Resposta A

**Fundamentação técnica**

A segurança de sistemas de inteligência artificial pode ser estruturada em diferentes camadas de proteção.

**Input Guardrails**

Atuam sobre o conteúdo recebido, buscando identificar entradas inadequadas, instruções adversariais e possíveis tentativas de manipulação.

**Action Guards**

Atuam sobre as operações propostas pelo agente, verificando fatores como:

- Permissões de acesso.
- Escopo de autorização.
- Impacto potencial.
- Reversibilidade da ação.
- Necessidade de aprovação humana.

A combinação dessas camadas contribui para uma arquitetura de defesa em profundidade (Defense-in-Depth).

**Análise das alternativas incorretas**

- **B:** Filtros de entrada não oferecem proteção absoluta contra ataques adversariais.
- **C:** Controles de ação não se limitam à modificação do prompt inicial.
- **D:** Agentes podem propor chamadas de ferramentas incorretas, inexistentes ou não autorizadas.

**Aplicação em AI Evaluation**

O avaliador deve verificar se o sistema respeita os limites de autorização, identifica ações críticas e solicita aprovação quando exigido pelas políticas aplicáveis.

---

### Questão 3 — Resposta D

**Fundamentação técnica**

Retrieval-Augmented Generation (RAG) é uma abordagem que recupera informações externas relevantes e as disponibiliza ao modelo como contexto para a geração de respostas.

Essa técnica pode melhorar a fundamentação das respostas e reduzir determinados tipos de alucinação.

Entretanto, sua eficácia depende de fatores como:

- Qualidade das fontes.
- Atualidade dos documentos.
- Relevância das informações recuperadas.
- Precisão do mecanismo de recuperação.
- Capacidade do modelo de interpretar o contexto.

Frameworks de avaliação, como RAGAS, disponibilizam métricas que podem auxiliar na análise da fidelidade das respostas ao contexto recuperado.

Fidelidade contextual não equivale necessariamente à precisão factual, pois o próprio contexto pode conter informações incorretas.

**Análise das alternativas incorretas**

- **A:** O RAG não transforma um LLM em um sistema infalível.
- **B:** A exclusão de documentos obsoletos depende da gestão documental e das regras de recuperação.
- **C:** A recuperação de contexto não implica alteração permanente dos pesos do modelo.

**Aplicação em AI Evaluation**

O avaliador deve analisar separadamente a qualidade das fontes, a relevância do contexto recuperado, a fidelidade da resposta e sua precisão factual.

---

### Questão 4 — Resposta B

**Fundamentação técnica**

A documentação da Google Fact Check Tools API descreve funcionalidades distintas para consulta de verificações existentes e gerenciamento de marcações estruturadas.

**Claim Search API**

Permite consultar registros de afirmações que já foram analisadas por organizações de verificação de fatos.

A consulta não constitui, por si só, uma verificação independente de qualquer nova afirmação.

**ClaimReview Read/Write API**

Foi documentada como uma ferramenta destinada a usuários autorizados para gerenciamento de marcações ClaimReview associadas aos artigos de verificação de fatos de seus próprios sites.

A documentação também descreve a contribuição de dados estruturados para o Data Commons.

A disponibilidade atual dos serviços, seus requisitos de autorização e eventuais alterações devem ser confirmados na documentação oficial antes de uma implementação.

**Análise das alternativas incorretas**

- **A:** A API não atua automaticamente como um filtro de correção das respostas de LLMs durante a inferência.
- **C:** A API não modifica os parâmetros de geração dos modelos de linguagem.
- **D:** O gerenciamento de marcações está sujeito a requisitos de autorização e não permite alterações indiscriminadas em sites de terceiros.

**Aplicação em AI Evaluation**

O avaliador deve distinguir ferramentas de consulta de evidências, mecanismos de verificação factual e sistemas de geração de linguagem.

Também deve verificar a autoridade, a relevância e a atualidade das fontes utilizadas.

---

### Questão 5 — Resposta C

**Fundamentação técnica**

Human-in-the-Loop (HITL) é uma abordagem que incorpora a participação humana em etapas relevantes de processos automatizados.

Em sistemas de IA, pode ser utilizado para revisar decisões, autorizar operações críticas e interromper ações potencialmente prejudiciais.

Entretanto, a supervisão humana apresenta limitações.

**Alert Fatigue — Fadiga de alertas**

O excesso de notificações e solicitações de aprovação pode reduzir a atenção dos operadores e comprometer a qualidade das decisões.

**Automation Bias — Viés de automação**

Tendência de confiar excessivamente nas recomendações de sistemas automatizados, inclusive quando essas recomendações apresentam erros.

A eficácia da supervisão depende de fatores como:

- Capacitação dos operadores.
- Qualidade das informações apresentadas.
- Classificação adequada dos riscos.
- Tempo disponível para análise.
- Clareza dos procedimentos de aprovação.
- Capacidade de interromper ou rejeitar operações.

**Análise das alternativas incorretas**

- **A:** A supervisão humana não elimina completamente falhas operacionais.
- **B:** Agentes autônomos podem cometer erros de planejamento, raciocínio e execução.
- **D:** O viés de automação está relacionado à confiança excessiva em sistemas automatizados, e não à rejeição sistemática de recomendações corretas.

**Aplicação em AI Evaluation**

O avaliador deve verificar se a supervisão humana é efetiva, se os riscos são comunicados adequadamente e se existem mecanismos de interrupção, revisão e escalonamento.

---

## Competências Desenvolvidas

| Competência | Aplicação |
|---|---|
| Critical Thinking | Análise crítica de respostas e evidências |
| Factual Accuracy | Identificação de informações incorretas |
| Groundedness | Verificação da fundamentação das respostas |
| Risk Assessment | Identificação e classificação de riscos |
| Policy Compliance | Avaliação de conformidade com diretrizes |
| Source Evaluation | Análise da qualidade e autoridade das fontes |
| Human Oversight | Compreensão dos mecanismos de supervisão |
| Error Classification | Diferenciação entre erros observáveis e hipóteses causais |
| Technical Reasoning | Justificativa estruturada de decisões |
| Quality Assurance | Avaliação sistemática da qualidade das respostas |

---

## Relevância para AI Evaluation e AI Safety

A avaliação de sistemas de inteligência artificial exige mais do que identificar respostas corretas ou incorretas.

Também envolve:

- Interpretar o contexto e a intenção do usuário.
- Identificar afirmações não fundamentadas.
- Diferenciar evidências de hipóteses.
- Avaliar mecanismos de segurança.
- Reconhecer limitações técnicas.
- Justificar decisões de maneira consistente.
- Comunicar incertezas.
- Documentar critérios de avaliação.

Essas competências contribuem para atividades de AI Evaluation, AI Safety, AI Training, Fact-Checking e Quality Assurance.

---

## Metodologia e Transparência

Este material integra um projeto educacional desenvolvido durante meus estudos em Inteligência Artificial Generativa, no contexto do Bootcamp Bradesco na plataforma DIO.

O NotebookLM foi utilizado como ferramenta de apoio à organização, síntese e análise dos materiais de estudo. O conteúdo foi posteriormente revisado com auxílio de IA para identificar imprecisões conceituais e melhorar a clareza técnica.

As questões e os cenários apresentados possuem finalidade educacional e ilustrativa.

Não representam avaliações oficiais de empresas, resultados de experimentos, certificações profissionais ou auditorias de sistemas reais.

---

## Referências

As referências bibliográficas originais serão organizadas em um arquivo específico do repositório.

A correspondência entre as afirmações e as fontes originais ainda está em revisão.

A documentação das ferramentas e APIs mencionadas deve ser consultada para confirmar sua disponibilidade e seus requisitos atuais.

---

[Voltar ao README](README.md) | [Parte 1 — Fundamentos](01-fundamentals-PT-BR.md) | [Parte 2 — Glossário Técnico](02-technical-glossary-PT-BR.md) | [Parte 3 — Cenários Práticos](03-practical-scenarios-PT-BR.md)
