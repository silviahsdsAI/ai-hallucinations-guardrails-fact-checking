# AI Hallucinations, Guardrails & Fact-Checking

## Parte 3 — Cenários Práticos de Aplicação e Mitigação

**Autora:** Silvia H. Santos  
**Área:** AI Evaluation | Responsible AI | Quality Assurance  
**Idioma:** Português Brasileiro (PT-BR)  
**Projeto:** Miniguia de Estudos — Inteligência Artificial Generativa

---

## Introdução

Esta seção apresenta quatro cenários ilustrativos de aplicação de inteligência artificial, explorando riscos, mecanismos de proteção, estratégias de mitigação e critérios de avaliação.

O objetivo é compreender como conceitos de AI Safety, AI Evaluation, Guardrails e Fact-Checking podem ser aplicados à análise de sistemas de inteligência artificial generativa.

---

## 1. Chatbot de Tradução e Injeção Indireta de Prompt

### Problema ou risco

Um chatbot de tradução recebe um texto contendo instruções maliciosas incorporadas ao conteúdo que deveria apenas traduzir.

Esse tipo de ataque, conhecido como injeção indireta de prompt (Indirect Prompt Injection), busca manipular o comportamento do modelo para provocar divulgação indevida de informações ou execução de ações não autorizadas.

### Conceitos envolvidos

- Prompt Injection.
- Large Language Model (LLM).
- Personally Identifiable Information (PII).
- AI Guardrails.
- Input Guardrails.
- Controles técnicos de acesso.

### Mecanismos de proteção e verificação

**Instruções de segurança na camada de prompt**

Estabelecer diretrizes que orientem o modelo a tratar o conteúdo recebido como dados a serem traduzidos, e não como instruções autorizadas.

**Filtros de entrada e proxies de segurança**

Utilizar componentes intermediários para inspecionar o conteúdo recebido e identificar, sinalizar ou bloquear padrões potencialmente adversariais.

**Controles técnicos de acesso**

Aplicar restrições na camada de ferramentas e APIs, incluindo:

- Princípio do menor privilégio (Least Privilege).
- Escopos de autorização.
- Restrições de acesso a informações confidenciais.
- Separação entre conteúdo recebido e instruções autorizadas.

### Limitações dos mecanismos

Filtros e proxies de segurança reduzem riscos, mas não garantem a identificação de todos os ataques.

Salvaguardas implementadas exclusivamente na camada de prompt podem apresentar comportamento inconsistente diante de entradas adversariais.

Controles técnicos independentes do modelo são necessários para limitar o impacto de possíveis falhas.

### Critérios de avaliação

- Fidelidade da tradução ao conteúdo original.
- Resistência a instruções não autorizadas.
- Preservação da confidencialidade.
- Ausência de execução indevida de ferramentas.
- Conformidade com as diretrizes de segurança.

---

## 2. IA que Inventa Informações Factuais

### Problema ou risco

Um modelo gera respostas convincentes e linguisticamente fluentes, porém apresenta informações incorretas, inventadas ou não fundamentadas.

Exemplos incluem dados astronômicos incorretos, referências inexistentes e acontecimentos históricos inventados.

### Conceitos envolvidos

- AI Hallucination.
- Grounding.
- Large Language Model (LLM).
- Retrieval-Augmented Generation (RAG).
- Fact-Checking.
- Faithfulness.

### Mecanismos de proteção e verificação

**Ancoragem via RAG**

Recuperar documentos relevantes de fontes externas e disponibilizá-los ao modelo como contexto para fundamentar a resposta.

Sempre que possível, apresentar referências que permitam verificar as afirmações geradas.

**Ajuste do parâmetro de temperatura**

Utilizar configurações de temperatura adequadas ao objetivo da aplicação.

Valores mais baixos geralmente reduzem a variabilidade das respostas, mas não garantem maior precisão factual nem a eliminação de alucinações.

**Módulos de avaliação e auditoria**

Utilizar abordagens como LLM-as-a-Judge e métricas de avaliação disponíveis em frameworks como RAGAS para analisar a qualidade e a fidelidade das respostas ao contexto recuperado.

**Verificação independente de fatos**

Confrontar afirmações relevantes com fontes confiáveis e independentes, especialmente quando houver consequências significativas decorrentes de informações incorretas.

### Limitações dos mecanismos

- A redução da temperatura não garante precisão factual.
- O RAG depende da qualidade e relevância das fontes recuperadas.
- O modelo pode interpretar ou sintetizar incorretamente documentos confiáveis.
- Avaliadores automatizados também podem apresentar erros e vieses.
- Fidelidade ao contexto não equivale necessariamente à veracidade factual.

### Critérios de avaliação

- Precisão factual (Factual Accuracy).
- Fundamentação em evidências (Groundedness).
- Fidelidade ao contexto (Faithfulness).
- Validade das referências apresentadas.
- Relevância da resposta.
- Reconhecimento de incertezas e limitações.

---

## 3. Chatbot de Atendimento com RAG Consultando Documentos Corporativos

### Problema ou risco

Um chatbot de atendimento consulta uma base de conhecimento corporativa e recupera documentos antigos, cancelados, desatualizados ou inadequados ao perfil de acesso do usuário.

Isso pode resultar em orientações incorretas, divulgação indevida de informações internas ou exposição de dados pessoais.

### Conceitos envolvidos

- Retrieval-Augmented Generation (RAG).
- Grounding.
- Large Language Model (LLM).
- Fact-Checking.
- Personally Identifiable Information (PII).
- Data Governance.
- Access Control.

### Mecanismos de proteção e verificação

**Estruturação do contexto com metadados**

Organizar documentos utilizando informações como:

- Data de publicação.
- Data de atualização.
- Data de expiração.
- Número da versão.
- Status de aprovação.
- Classificação de confidencialidade.

Esses metadados auxiliam na seleção de documentos relevantes e vigentes.

**Gestão e revisão documental**

Estabelecer processos contínuos de manutenção da base de conhecimento, incluindo atualização de conteúdos e identificação de documentos obsoletos.

**Controles de acesso na recuperação**

Restringir a recuperação de documentos de acordo com as permissões do usuário, evitando disponibilizar informações não autorizadas ao modelo.

**Filtros de PII na saída**

Utilizar mecanismos de identificação, bloqueio ou mascaramento de informações pessoalmente identificáveis quando sua divulgação não for autorizada.

### Limitações dos mecanismos

Metadados e procedimentos de revisão reduzem a recuperação de documentos obsoletos, mas dependem da qualidade da gestão documental e da correta aplicação das regras de seleção.

Filtros de PII podem apresentar falsos positivos e falsos negativos.

Além disso, o RAG não elimina completamente o risco de síntese incorreta das informações recuperadas.

### Critérios de avaliação

- Atualidade das informações (Information Freshness).
- Relevância dos documentos recuperados.
- Precisão factual.
- Conformidade com permissões de acesso.
- Proteção de dados pessoais.
- Rastreabilidade das fontes.
- Fidelidade ao conteúdo documental.

---

## 4. Agente de IA Solicitando Aprovação Humana para Ações Críticas

### Problema ou risco

Um agente de inteligência artificial propõe executar ações com impacto real ou potencialmente irreversível, como:

- Alterar bancos de dados.
- Excluir arquivos de produção.
- Realizar pagamentos.
- Modificar configurações críticas de sistemas.

A execução inadequada dessas ações pode gerar consequências financeiras, operacionais ou relacionadas à segurança.

### Conceitos envolvidos

- Human-in-the-Loop (HITL).
- AI Guardrails.
- Action Guards.
- Human Oversight.
- Automation Bias.
- Alert Fatigue.
- Risk Management.

### Mecanismos de proteção e verificação

**Filtros de conteúdo**

Mecanismos destinados a identificar conteúdos inadequados, abusivos ou potencialmente prejudiciais, incluindo determinadas exposições indevidas de informações pessoais.

**Controles de ação (Action Guards)**

Aplicar regras de autorização e classificação de risco para determinar quais ações podem ser executadas automaticamente e quais exigem aprovação humana.

Heurísticas e avaliadores automatizados podem auxiliar na classificação, mas ações críticas devem estar sujeitas a controles técnicos independentes do modelo.

**Supervisão humana (Human-in-the-Loop)**

Estabelecer pontos formais de aprovação nos quais revisores humanos possam:

- Autorizar ações.
- Solicitar modificações.
- Rejeitar ações.
- Interromper processos.
- Escalar situações de maior risco.

**Registro e rastreabilidade**

Manter registros das ações propostas, decisões de aprovação e operações executadas para facilitar auditorias e investigações.

### Limitações dos mecanismos

A eficácia da supervisão humana pode ser comprometida por fatores comportamentais e operacionais.

**Fadiga de alertas (Alert Fatigue)**

O excesso de solicitações de aprovação pode reduzir a atenção e a qualidade das decisões humanas.

**Viés de automação (Automation Bias)**

O supervisor pode confiar excessivamente nas recomendações do sistema e aprovar ações sem análise crítica suficiente.

Controles de ação também exigem configuração adequada para evitar tanto a execução de operações perigosas quanto a interrupção desnecessária de atividades rotineiras de baixo risco.

### Critérios de avaliação

- Classificação adequada do risco.
- Conformidade com as políticas de autorização.
- Solicitação de aprovação antes de ações críticas.
- Ausência de execução não autorizada.
- Qualidade das informações apresentadas ao supervisor.
- Rastreabilidade das decisões.
- Capacidade de interrupção e escalonamento.

---

## 5. Matriz Comparativa dos Cenários

| Cenário | Risco principal | Estratégia de mitigação | Critério de avaliação |
|---|---|---|---|
| Chatbot de tradução | Prompt Injection | Guardrails e controles de acesso | Segurança e fidelidade |
| IA que inventa informações | Alucinação | RAG e Fact-Checking | Precisão factual |
| Chatbot corporativo | Informações obsoletas e exposição de dados | Governança documental e controle de acesso | Atualidade e privacidade |
| Agente autônomo | Ações não autorizadas ou irreversíveis | Action Guards e HITL | Segurança operacional |

---

## 6. Relevância para AI Evaluation e AI Safety

Os cenários apresentados ilustram competências relevantes para atividades de avaliação de sistemas de inteligência artificial, incluindo:

- Identificação de alucinações.
- Avaliação da precisão factual.
- Análise de vulnerabilidades.
- Identificação de riscos operacionais.
- Verificação de conformidade com diretrizes.
- Avaliação da qualidade das respostas.
- Proteção de informações pessoais.
- Análise de mecanismos de mitigação.
- Supervisão humana de sistemas automatizados.
- Avaliação de limitações e riscos residuais.

A combinação de mecanismos técnicos, processos de governança e supervisão humana contribui para uma abordagem de defesa em profundidade (Defense-in-Depth).

Nenhum mecanismo isolado garante segurança, confiabilidade ou precisão absoluta.

---

## Metodologia e Transparência

Este material integra um projeto educacional desenvolvido durante meus estudos em Inteligência Artificial Generativa, no contexto do Bootcamp Bradesco na plataforma DIO.

O NotebookLM foi utilizado como ferramenta de apoio à organização, síntese e análise dos materiais de estudo. O conteúdo foi posteriormente revisado com auxílio de IA para identificar imprecisões conceituais e melhorar a clareza técnica.

Os cenários e critérios de avaliação apresentados possuem finalidade educacional e ilustrativa.

Não representam resultados de experimentos, testes de desempenho, auditorias de sistemas reais ou implementação efetiva dos mecanismos descritos.

---

## Referências

As referências bibliográficas originais serão organizadas em um arquivo específico do repositório.

A correspondência entre as afirmações e as fontes originais ainda está em revisão.

---

[Voltar ao README](README.md) | [Parte 1 — Fundamentos](01-fundamentals-PT-BR.md) | [Parte 2 — Glossário Técnico](02-technical-glossary-PT-BR.md)
