# PersonalRag

> Memória estável do projeto. Leia este arquivo antes de qualquer tarefa.
> Atualize apenas quando algo estrutural mudar. Última revisão: 2026-07-20

## O que é

RAG (Retrieval-Augmented Generation) **local e privado**: indexa arquivos de diversos formatos (PDF, DOCX, XLSX, PPTX, MD, TXT, HTML, código ADVPL/TL++) em pastas definidas pelo usuário e responde perguntas com citação das fontes. Por padrão tudo roda na máquina (embeddings, índice e LLM); o uso de modelo externo é opt-in e sempre exige confirmação com preview do que será enviado. Inclui trilha de especialização de modelo local em ADVPL/TL++ (RAG-first, fine-tuning QLoRA se necessário).

## Stack

- Linguagem/runtime: Python 3.11+
- Orquestração RAG: LlamaIndex
- LLM local: Ollama (qwen2.5-coder / llama3.x)
- Embeddings: BAAI/bge-m3 (local, multilíngue)
- Vector store: ChromaDB (persistente, local)
- Interface: CLI (Typer) → web local (FastAPI, apenas 127.0.0.1)
- Modelo externo opt-in: Claude API (claude-sonnet-5)

## Arquitetura

Pipeline de ingestão (scanner/watcher → parsers → chunking → embeddings → ChromaDB) e pipeline de consulta (retriever → reranker → LLM local ou externo-com-consentimento → resposta com citações). Detalhes e diagrama em `PLAN.md`.

```
src/personalrag/
├── config.py     # config.yaml validado com pydantic
├── ingest/       # scanner, parsers por formato, chunking, embeddings
├── store/        # abstração do vector store (ChromaDB)
├── query/        # retriever, reranker, montagem de prompt
├── llm/          # backends: ollama_local, anthropic_external
├── privacy/      # preview de payload, redaction, consentimento, audit log
└── cli.py        # comandos: index, ask, chat, watch, status
```

## Convenções

- Idioma: conteúdo/documentação em português; código, commits e identificadores em inglês.
- Estilo de código: ruff (lint + format), type hints obrigatórios em APIs públicas.
- Branch/commit: trabalho em branches `claude/*` ou `feature/*`; commits descritivos em inglês.
- Testes: pytest; parsers e chunking cobertos por testes de regressão com arquivos de exemplo.

## Comandos essenciais

```bash
# install (após Fase 0)
pip install -e ".[dev]"

# uso previsto
personalrag index          # indexa as pastas do config.yaml
personalrag ask "..."      # pergunta (local por padrão; --external exige confirmação)
personalrag watch          # monitora pastas e reindexa
personalrag status         # estado do índice

# dev
pytest
ruff check .
```

## Arquivos de memória do projeto

| Arquivo | Conteúdo |
|---|---|
| `PLAN.md` | Plano do ciclo atual (fases, marcos, riscos) |
| `BACKLOG.md` | Kanban de tarefas |
| `DECISIONS.md` | Decisões técnicas (consultar antes de propor mudanças de arquitetura) |
| `CHANGELOG.md` | Histórico de entregas |

## Restrições e cuidados

- **Privacidade é requisito de design**: nenhum dado sai da máquina sem confirmação explícita do usuário; a confirmação do modo externo não pode ser desligada por configuração.
- Embeddings e índice são sempre locais, mesmo em modo externo — só chunks recuperados + pergunta podem ser enviados.
- Sem telemetria de qualquer tipo.
- UI web escuta somente em `127.0.0.1`.
