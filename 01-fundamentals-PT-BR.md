# AI Hallucinations, Guardrails & Fact-Checking

## Parte 1 — Fundamentos e Relação entre os Conceitos

**Autora:** Silvia H. Santos  
**Área:** AI Evaluation | Responsible AI | Quality Assurance  
**Idioma:** Português Brasileiro (PT-BR)  
**Projeto:** Miniguia de Estudos — Inteligência Artificial Generativa

---

## 1. Alucinações em IA

As **alucinações em IA** consistem na geração de conteúdos não fundamentados, incorretos ou que se desviam dos fatos reais e da lógica contextual.

### Principais causas

- **Dados de treinamento imperfeitos:** presença de ruídos, erros, vieses ou lacunas nos dados utilizados no treinamento do modelo.
- **Falta de ancoragem (grounding):** dificuldade em conectar as respostas geradas a informações factuais e evidências verificáveis.
- **Métodos e parâmetros de geração:** estratégias como amostragem (sampling) e busca em feixe (beam search) podem influenciar a diversidade, a consistência e a precisão das respostas.
- **Prompts confusos ou ambíguos:** instruções do usuário pouco claras, incompletas ou contraditórias.

### Exemplos práticos

1. Um modelo afirmar incorretamente que a distância da Terra à Lua é de 54 milhões de quilômetros, apresentando uma informação factual incorreta.

2. Um sistema preditivo de exames médicos classificar incorretamente um tecido saudável como canceroso devido a limitações nos dados de treinamento.

O segundo exemplo representa um erro de classificação em aprendizado de máquina, e não necessariamente uma alucinação de IA generativa. Ambos demonstram a importância da avaliação e da validação dos resultados.

---

## 2. Guardrails em IA

Os **guardrails** (barreiras de proteção) são salvaguardas técnicas, políticas e mecanismos de monitoramento destinados a manter os sistemas de IA operando de forma segura, responsável e dentro de limites definidos.

Funcionam de forma análoga às barreiras de proteção de uma rodovia: ajudam a evitar que a aplicação saia dos limites estabelecidos sem interromper desnecessariamente seu funcionamento.

### Implementação na entrada (Input Guardrails)

- Proxies e motores de política interceptam comandos antes que atinjam o modelo, ajudando a mitigar ataques de prompt injection e jailbreak.
- Filtros analisam as mensagens dos usuários para identificar instruções maliciosas ou incompatíveis com as diretrizes de segurança.

### Implementação na saída (Output Guardrails)

- Filtros de conteúdo, como a filtragem HAP (Hate, Abuse and Profanity), ajudam a identificar e bloquear conteúdos inadequados.
- Sistemas de segurança podem mascarar informações pessoalmente identificáveis (PII) antes de entregar uma resposta.

### Controle de ações (Action Guardrails)

- Mecanismos de Action Guard podem exigir aprovação humana explícita (human-in-the-loop) antes da execução de ações irreversíveis ou críticas.

---

## 3. Verificação de Fatos (Fact-Checking)

A **verificação de fatos** é o conjunto de métodos aplicados para checar e validar a veracidade de afirmações processadas ou geradas pela inteligência artificial.

### Métodos utilizáveis

#### Retrieval-Augmented Generation (RAG)

Conecta o modelo de linguagem (LLM) a fontes externas de informação, como bases de dados e mecanismos de busca, permitindo recuperar documentos relevantes, fundamentar respostas e apresentar citações auditáveis.

O uso de RAG não garante que as fontes recuperadas sejam corretas nem que a resposta gerada seja factual.

#### APIs de verificação de fatos

Ferramentas como a Fact Check Claim Search API do Google permitem consultar registros de afirmações previamente verificadas por organizações de fact-checking.

#### LLM-as-a-Judge e RAGAS

Métodos de avaliação automatizada podem analisar a qualidade das respostas geradas, incluindo sua fidelidade (faithfulness) ao contexto recuperado.

A fidelidade ao contexto não equivale necessariamente à veracidade factual. A qualidade das fontes e a confiabilidade do avaliador também precisam ser consideradas.

---

## 4. Relação entre os Três Conceitos

A integração desses pilares contribui para uma estrutura de defesa em camadas em aplicações de IA generativa.

| Conceito | Função |
|---|---|
| AI Hallucinations | Risco de geração de informações incorretas ou não fundamentadas. |
| AI Guardrails | Mecanismos de contenção, proteção e controle do comportamento do sistema. |
| Fact-Checking | Verificação de afirmações e validação de evidências. |

Embora o RAG e os guardrails possam reduzir a probabilidade de falhas, eles **não garantem a eliminação total de erros**.

A supervisão humana, a avaliação sistemática e o monitoramento contínuo permanecem fundamentais para o desenvolvimento de sistemas de IA confiáveis e responsáveis.

---

## Metodologia e Transparência

Este miniguia integra um projeto educacional desenvolvido durante meus estudos em Inteligência Artificial Generativa, no contexto do Bootcamp Bradesco na plataforma DIO.

O NotebookLM foi utilizado como ferramenta de apoio à organização, síntese e análise dos materiais de estudo. O conteúdo foi posteriormente revisado com auxílio de IA para identificar imprecisões conceituais e melhorar a clareza técnica.

O material possui finalidade educacional e não representa resultados de experimentos ou testes de desempenho de modelos.

## Referências

As referências bibliográficas originais serão organizadas em um arquivo específico do repositório. A correspondência entre as afirmações e as fontes originais ainda está em revisão.

---

**Silvia H. Santos**  
AI Evaluation | AI Safety | Responsible AI

*Part 1 of 5 — AI Hallucinations, Guardrails & Fact-Checking Study Guide*
