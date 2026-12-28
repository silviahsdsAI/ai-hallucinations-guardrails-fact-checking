
# AI Hallucinations, Guardrails & Fact-Checking

## Parte 2 — Glossário Técnico

**Autora:** Silvia H. Santos  
**Área:** AI Evaluation | Responsible AI | Quality Assurance  
**Idioma:** Português Brasileiro (PT-BR)  
**Projeto:** Miniguia de Estudos — Inteligência Artificial Generativa

---

## Introdução

Este glossário apresenta dez conceitos fundamentais para a compreensão de sistemas de inteligência artificial generativa, avaliação de respostas, segurança, governança e verificação de fatos.

Cada conceito inclui sua terminologia em inglês, tradução em português, definição técnica e exemplo prático de aplicação.

---

## 1. API

**Nome em inglês:** Application Programming Interface

**Tradução:** Interface de Programação de Aplicações

### Definição

Conjunto de regras e interfaces que permite a comunicação estruturada entre aplicações, sistemas e serviços de software.

### Exemplo prático

Um chatbot consulta a Fact Check Claim Search API do Google para identificar se determinada alegação já foi analisada por organizações de verificação de fatos.

---

## 2. AI Hallucination

**Nome em inglês:** AI Hallucination

**Tradução:** Alucinação em Inteligência Artificial

### Definição

Geração de informações incorretas, inventadas ou não fundamentadas por modelos de inteligência artificial, que podem apresentar essas informações de maneira aparentemente convincente.

### Possíveis fatores

- Limitações e inconsistências nos dados de treinamento.
- Falta de fundamentação factual.
- Limitações na recuperação de informações.
- Métodos e parâmetros de geração.
- Instruções ambíguas ou incompletas.

### Exemplo prático

Um chatbot afirma incorretamente que a distância entre a Terra e a Lua é de 54 milhões de quilômetros ou inventa referências bibliográficas inexistentes.

---

## 3. AI Guardrails

**Nome em inglês:** AI Guardrails

**Tradução:** Barreiras de Proteção em IA

### Definição

Conjunto de políticas, controles técnicos e mecanismos de monitoramento destinados a manter os sistemas de IA dentro de limites operacionais, éticos e de segurança definidos.

Os guardrails contribuem para a mitigação de riscos, mas não garantem segurança absoluta.

### Tipos de guardrails

#### Input Guardrails

Atuam na entrada do sistema, analisando instruções e conteúdos antes de seu processamento pelo modelo.

Podem ajudar a identificar:

- Prompt injection.
- Tentativas de jailbreak.
- Conteúdos incompatíveis com políticas de segurança.

#### Output Guardrails

Atuam sobre as respostas geradas pelo modelo.

Podem ajudar a identificar:

- Conteúdos inadequados.
- Exposição de informações pessoais.
- Respostas incompatíveis com políticas estabelecidas.

#### Action Guardrails

Controlam ações propostas por agentes de IA, especialmente aquelas que envolvem ferramentas, sistemas externos ou operações de alto impacto.

Podem incluir:

- Restrições de permissões.
- Validação de parâmetros.
- Bloqueio de operações não autorizadas.
- Aprovação humana antes de ações críticas.

### Exemplo prático

Um filtro de entrada identifica uma tentativa de manipular as instruções do chatbot, enquanto um controle de ação exige autorização humana antes de realizar uma compra ou excluir um arquivo.

---

## 4. Grounding

**Nome em inglês:** Grounding

**Tradução:** Ancoragem ou Fundamentação

### Definição

Processo de fundamentar as respostas de um modelo de IA em informações, documentos, dados ou evidências externas relevantes.

O grounding pode reduzir respostas especulativas, mas não garante que as fontes utilizadas sejam corretas ou que o modelo as interprete adequadamente.

### Exemplo prático

Um assistente de pesquisa utiliza documentos externos para fundamentar suas respostas e apresenta citações que permitem ao usuário consultar as fontes originais.

---

## 5. RAG

**Nome em inglês:** Retrieval-Augmented Generation

**Tradução:** Geração Aumentada por Recuperação

### Definição

Abordagem que combina a recuperação de informações externas com a geração de respostas por modelos de linguagem.

### Fluxo simplificado

1. O usuário apresenta uma pergunta.
2. O sistema recupera documentos ou trechos relevantes.
3. O contexto recuperado é fornecido ao modelo.
4. O modelo gera uma resposta com base nas informações disponíveis.
5. A resposta pode ser submetida a mecanismos de avaliação.

### Limitações

- Recuperação de documentos irrelevantes.
- Fontes desatualizadas ou incorretas.
- Interpretação inadequada do contexto.
- Geração de afirmações não sustentadas pelas evidências.

Ferramentas como RAGAS podem auxiliar na avaliação de sistemas RAG por meio de métricas relacionadas à recuperação e à qualidade das respostas.

### Exemplo prático

Um chatbot de suporte técnico consulta manuais internos de uma empresa e apresenta uma orientação fundamentada nos documentos recuperados.

---

## 6. Fact-Checking

**Nome em inglês:** Fact-Checking

**Tradução:** Checagem de Fatos ou Verificação Factual

### Definição

Processo sistemático de verificar afirmações por meio da análise de evidências, fontes confiáveis e informações verificáveis.

### Métodos de apoio

- Consulta a fontes primárias.
- Comparação entre fontes independentes.
- Consulta a bases de verificações publicadas.
- Análise da correspondência entre afirmações e evidências.
- Avaliação humana.
- Avaliação automatizada com LLM-as-a-Judge.

A avaliação automatizada pode auxiliar na identificação de inconsistências, mas não constitui, isoladamente, uma garantia de veracidade factual.

### Exemplo prático

Um avaliador identifica uma afirmação em uma resposta de IA, consulta fontes confiáveis e determina se a informação está sustentada pelas evidências disponíveis.

---

## 7. Prompt Injection

**Nome em inglês:** Prompt Injection

**Tradução:** Injeção de Prompt

### Definição

Ataque no qual instruções inseridas em entradas ou conteúdos externos tentam manipular o comportamento de um modelo de linguagem, desviando-o das instruções e dos limites estabelecidos.

### Tipos

#### Direct Prompt Injection

A tentativa de manipulação ocorre diretamente na mensagem enviada ao modelo.

#### Indirect Prompt Injection

A tentativa de manipulação está presente em conteúdos externos processados pelo sistema, como documentos, páginas web ou mensagens.

### Relação com Jailbreak

Jailbreak refere-se a tentativas de contornar restrições comportamentais ou políticas de segurança de um modelo.

Embora relacionados, prompt injection e jailbreak não são necessariamente equivalentes.

### Exemplo prático

Um documento externo contém instruções não autorizadas que tentam induzir um agente de IA a divulgar informações confidenciais.

---

## 8. Human-in-the-Loop

**Nome em inglês:** Human-in-the-Loop (HITL)

**Tradução:** Supervisão Humana no Processo

### Definição

Abordagem na qual seres humanos participam ativamente do fluxo de trabalho de sistemas de IA, revisando, corrigindo, validando ou aprovando resultados e decisões.

### Aplicações

- Avaliação de respostas geradas por IA.
- Revisão de anotações e classificações.
- Validação de informações.
- Aprovação de ações críticas.
- Identificação de falhas e riscos.

### Exemplo prático

Um agente de IA solicita aprovação humana antes de concluir uma operação financeira ou compartilhar informações pessoais.

---

## 9. LLM

**Nome em inglês:** Large Language Model

**Tradução:** Grande Modelo de Linguagem

### Definição

Modelo de inteligência artificial treinado com grandes volumes de dados para identificar padrões linguísticos e realizar tarefas relacionadas à compreensão e à geração de linguagem.

### Aplicações

- Geração de textos.
- Tradução.
- Resumos.
- Classificação de conteúdos.
- Assistência à programação.
- Respostas a perguntas.

### Exemplo prático

Um modelo de linguagem interpreta uma solicitação do usuário e gera uma resposta textual com base no contexto disponível.

---

## 10. PII

**Nome em inglês:** Personally Identifiable Information

**Tradução:** Informações Pessoais Identificáveis

### Definição

Informações que permitem identificar uma pessoa direta ou indiretamente, dependendo do contexto em que são utilizadas.

### Exemplos

- Nome completo.
- CPF.
- Endereço residencial.
- Número de telefone.
- Endereço de e-mail.

### Dados pessoais sensíveis

No contexto da Lei Geral de Proteção de Dados brasileira (LGPD), dados pessoais sensíveis incluem informações relacionadas a:

- Origem racial ou étnica.
- Convicção religiosa.
- Opinião política.
- Filiação sindical ou a organizações de caráter religioso, filosófico ou político.
- Saúde ou vida sexual.
- Dados genéticos ou biométricos vinculados a uma pessoa natural.

Informações financeiras, credenciais e senhas também exigem medidas rigorosas de proteção, embora não sejam automaticamente classificadas como dados pessoais sensíveis pela LGPD.

### Exemplo prático

Um filtro de privacidade identifica números de telefone e endereços de e-mail em uma conversa e mascara essas informações antes do armazenamento dos registros.

---

## Resumo do Glossário

| Termo | Função ou conceito principal |
| --- | --- |
| API | Comunicação entre sistemas |
| AI Hallucination | Geração de informações incorretas ou não fundamentadas |
| AI Guardrails | Controles de segurança e comportamento |
| Grounding | Fundamentação em informações externas |
| RAG | Recuperação de informações e geração de respostas |
| Fact-Checking | Verificação de afirmações e evidências |
| Prompt Injection | Manipulação de instruções de sistemas de IA |
| Human-in-the-Loop | Participação e supervisão humana |
| LLM | Processamento e geração de linguagem |
| PII | Identificação e proteção de informações pessoais |

---

## Relevância para AI Evaluation e AI Safety

O conhecimento desses conceitos contribui para atividades de avaliação de sistemas de inteligência artificial, incluindo:

- Identificação de alucinações.
- Avaliação da precisão factual.
- Análise da qualidade das respostas.
- Identificação de riscos de segurança.
- Verificação de conformidade com diretrizes.
- Proteção de informações pessoais.
- Supervisão humana de sistemas automatizados.

---

## Metodologia e Transparência

Este glossário integra um projeto educacional desenvolvido durante meus estudos em Inteligência Artificial Generativa, no contexto do Bootcamp Bradesco na plataforma DIO.

O NotebookLM foi utilizado como ferramenta de apoio à organização, síntese e análise dos materiais de estudo. O conteúdo foi posteriormente revisado com auxílio de IA para identificar imprecisões conceituais e melhorar a clareza técnica.

Os exemplos apresentados possuem finalidade educacional e ilustrativa, não representando resultados de experimentos ou testes de desempenho de modelos.

---

## Referências

As referências bibliográficas originais serão organizadas em um arquivo específico do repositório.

A correspondência entre as afirmações e as fontes originais ainda está em revisão.

---

[Voltar ao README](README.md) | [Parte 1 — Fundamentos](01-fundamentals-PT-BR.md)
