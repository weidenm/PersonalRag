# Backlog — PersonalRag

> Atualizado: 2026-07-20 · Próximo ID: T-013
> Formato do cartão: `- [ ] **[T-NNN]** (P1|P2|P3) Título — contexto em uma linha #area`
> Limite de "Em progresso": 3 cartões. Concluídos há +30 dias → BACKLOG_ARCHIVE.md

## 📋 Backlog

- [ ] **[T-002]** (P1) Scaffolding do projeto — pyproject, estrutura src/, ruff, pytest, pre-commit (Fase 0) `#infra`
- [ ] **[T-003]** (P1) Config `config.yaml` com pydantic — pastas, include/exclude, índice, llm local/externo `#core`
- [ ] **[T-004]** (P1) Pipeline de ingestão multi-formato — PDF, DOCX, XLSX, PPTX, MD, TXT, HTML, código; chunks com metadados no ChromaDB (M1) `#ingest`
- [ ] **[T-005]** (P2) Indexação incremental + `personalrag watch` — hash/mtime, remoção de deletados, watchdog `#ingest`
- [ ] **[T-006]** (P1) Consulta RAG local — retrieval, rerank, Ollama, resposta com citações (M2) `#query`
- [ ] **[T-007]** (P2) Filtros de busca e modo chat — --folder/--type/--since, histórico de sessão `#query`
- [ ] **[T-008]** (P1) Modo externo com consentimento — preview de payload, redaction, confirmação obrigatória, audit log (M3) `#privacy`
- [ ] **[T-009]** (P2) UI web local em 127.0.0.1 — busca, citações clicáveis, status do índice, modal de consentimento (M4) `#ui`
- [ ] **[T-010]** (P2) RAG-first para ADVPL/TL++ — chunking por função, prompt de sistema, avaliação com ~30 tarefas (M5a) `#advpl`
- [ ] **[T-011]** (P3) Fine-tuning QLoRA ADVPL/TL++ — dataset dos repositórios, treino, export GGUF p/ Ollama (M5b, condicionado a T-010) `#advpl`
- [ ] **[T-012]** (P3) Suíte de avaliação + empacotamento — hit-rate, regressão de parsers, instalação em um comando (M6) `#quality`

## 🔨 Em progresso

## 👀 Em revisão

## ✅ Concluído

- [x] **[T-001]** Plano de desenvolvimento e memória do projeto — PLAN.md, CLAUDE.md, BACKLOG.md, DECISIONS.md, CHANGELOG.md — concluído 2026-07-20 `#docs`
