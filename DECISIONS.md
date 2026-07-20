# Decisões técnicas — PersonalRag

> Registro de decisões (ADR resumido). Decisões mais recentes no topo.
> Consulte este arquivo ANTES de propor mudanças de arquitetura, biblioteca ou padrão —
> a alternativa pode já ter sido avaliada e descartada.

---

## D-004 — Especialização ADVPL/TL++ em dois degraus: RAG-first, fine-tuning depois

- **Data**: 2026-07-20
- **Status**: aceita
- **Contexto**: o usuário quer um modelo que entenda ADVPL e TL++. Fine-tuning tem custo alto (dataset, GPU, avaliação) e pode nem ser necessário.
- **Decisão**: primeiro indexar os fontes + documentação e medir a qualidade do RAG puro (M5a); só partir para QLoRA sobre `qwen2.5-coder-7b` (M5b) se a avaliação mostrar lacuna real.
- **Alternativas descartadas**: fine-tuning direto (risco de piorar o modelo com dataset pequeno/ruidoso, custo antecipado sem baseline); treinar modelo do zero (custo/benefício absurdo para o objetivo).
- **Consequências**: precisamos de um conjunto de ~30 tarefas de avaliação em ADVPL/TL++ antes de decidir; o pipeline de serving (Ollama) já fica pronto para receber o modelo tunado via GGUF.

## D-003 — Modo externo sempre com confirmação não-desligável

- **Data**: 2026-07-20
- **Status**: aceita
- **Contexto**: o usuário quer poder usar modelo externo (mais capaz), mas o requisito central do projeto é privacidade.
- **Decisão**: toda chamada externa é precedida de preview do payload (chunks + origem + tokens), redaction opcional de padrões sensíveis e confirmação explícita com default "não"; tudo registrado em audit log local. Não existe flag para pular a confirmação.
- **Alternativas descartadas**: flag `--yes`/config para pular confirmação (um descuido exporia dados privados — contraria o requisito de design); enviar o índice inteiro para melhorar contexto (exposição desnecessária — só chunks recuperados são enviados).
- **Consequências**: uso externo é deliberadamente menos "fluido"; embeddings permanecem locais em qualquer modo.

## D-002 — ChromaDB como vector store inicial

- **Data**: 2026-07-20
- **Status**: aceita
- **Contexto**: precisamos de um índice vetorial persistente, local e sem infraestrutura para um usuário único.
- **Decisão**: ChromaDB em modo persistente local, atrás de uma abstração em `store/` para permitir troca futura.
- **Alternativas descartadas**: Qdrant (excelente, mas exige serviço rodando — complexidade desnecessária agora); FAISS puro (sem camada de metadados/persistência conveniente); pgvector (exigiria Postgres local).
- **Consequências**: se o corpus crescer muito (milhões de chunks) ou precisarmos de filtros complexos de metadados em escala, migrar para Qdrant — a abstração em `store/` limita o custo dessa troca.

## D-001 — LlamaIndex como framework de RAG, Ollama como runtime local

- **Data**: 2026-07-20
- **Status**: aceita
- **Contexto**: o projeto precisa de ingestão multi-formato, chunking, retrieval e integração com LLMs locais e externos sem reinventar a roda. O usuário sugeriu LlamaIndex.
- **Decisão**: LlamaIndex para o pipeline de RAG (readers, ingestion pipeline, retrievers) e Ollama para servir LLMs locais, com backends de LLM plugáveis em `llm/`.
- **Alternativas descartadas**: LangChain (mais genérico, RAG menos direto); pipeline artesanal (custo de manutenção dos parsers/retrievers); llama.cpp direto (Ollama entrega o mesmo com gestão de modelos muito mais simples).
- **Consequências**: dependência das abstrações do LlamaIndex — manter versões pinadas e a camada `llm/` própria para não acoplar o consentimento externo ao framework.
