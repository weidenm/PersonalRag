# Plano — PersonalRag

> Plano de desenvolvimento do RAG local privado. Atualizado: 2026-07-20

## Visão geral

**PersonalRag** é um sistema de RAG (Retrieval-Augmented Generation) que roda **100% localmente por padrão**, indexando arquivos de diversos formatos em pastas definidas pelo usuário e respondendo perguntas sobre esse conteúdo com citação das fontes. Nada sai da máquina sem consentimento explícito: o uso de modelo externo (API) é opt-in, com alerta prévio mostrando exatamente quais trechos seriam enviados. O projeto também prevê a especialização de um modelo local em **ADVPL e TL++** (linguagens do TOTVS Protheus) via fine-tuning.

### Princípios

1. **Privado por padrão** — embeddings, índice e LLM rodam localmente; o modo externo nunca é o default.
2. **Transparência de exposição** — antes de qualquer chamada externa, o usuário vê os trechos que serão enviados e confirma.
3. **Incremental** — cada fase entrega algo utilizável; o fine-tuning só começa depois que o RAG sobre código já funciona (pode até torná-lo desnecessário).

## Arquitetura proposta

```mermaid
flowchart LR
    subgraph Ingestão
        A[Pastas configuradas<br/>config.yaml] --> B[Watcher / Scanner<br/>watchdog]
        B --> C[Parsers por formato<br/>PDF, DOCX, XLSX, PPTX,<br/>MD, TXT, HTML, código]
        C --> D[Chunking + metadados<br/>LlamaIndex]
        D --> E[Embeddings locais<br/>bge-m3 / nomic-embed-text]
        E --> F[(Vector store local<br/>ChromaDB persistente)]
    end
    subgraph Consulta
        Q[Pergunta do usuário] --> R[Retriever + Reranker]
        F --> R
        R --> G{Modo}
        G -->|local - default| H[LLM local via Ollama<br/>ex.: qwen2.5-coder, llama3.x]
        G -->|externo - opt-in| I[Alerta de exposição<br/>+ confirmação]
        I --> J[API externa<br/>ex.: Claude API]
        H --> S[Resposta com citações<br/>arquivo + trecho]
        J --> S
    end
```

### Stack

| Camada | Escolha | Observação |
|---|---|---|
| Linguagem | Python 3.11+ | ecossistema de RAG maduro |
| Orquestração RAG | **LlamaIndex** | readers multi-formato, ingestion pipeline, retrievers prontos |
| LLM local | **Ollama** (`qwen2.5-coder`, `llama3.x`) | troca de modelo por config; qwen2.5-coder ajuda com código |
| Embeddings locais | `BAAI/bge-m3` ou `nomic-embed-text` | multilíngue (PT-BR), roda em CPU |
| Vector store | **ChromaDB** (persistente, local) | zero infraestrutura; migração p/ Qdrant se escalar |
| Parsers | PyMuPDF, python-docx, openpyxl, python-pptx, BeautifulSoup, readers nativos do LlamaIndex | OCR opcional via Tesseract p/ PDF escaneado |
| Watcher de pastas | `watchdog` | reindexação incremental por hash/mtime |
| Interface | CLI (Typer) → Web local (FastAPI + UI simples) | web escuta só em `127.0.0.1` |
| Modelo externo (opt-in) | Claude API (`claude-sonnet-5`) | camada de consentimento obrigatória |
| Fine-tuning | QLoRA (Unsloth/Axolotl) sobre `qwen2.5-coder-7b` | ADVPL/TL++; ver Fase 5 |

### Configuração (exemplo)

```yaml
# config.yaml
folders:
  - path: ~/Documentos/projetos
    recursive: true
    include: ["*.pdf", "*.docx", "*.xlsx", "*.md", "*.txt"]
  - path: ~/fontes/protheus
    recursive: true
    include: ["*.prw", "*.prx", "*.tlpp", "*.ch"]
    exclude: ["**/backup/**"]

index:
  chunk_size: 1024
  chunk_overlap: 128
  embed_model: "BAAI/bge-m3"
  store_path: ~/.personalrag/chroma

llm:
  mode: local            # local | external (external SEMPRE exige confirmação)
  local:
    provider: ollama
    model: qwen2.5-coder:7b
  external:
    provider: anthropic
    model: claude-sonnet-5
    require_confirmation: true   # não desligável por design
    show_payload_preview: true   # mostra trechos que serão enviados
    redact_patterns: ["cpf", "cnpj", "email", "senha"]  # mascaramento opcional
```

## Fases e marcos

### Fase 0 — Fundação (alvo: semana 1)
- [ ] M0 — Scaffolding do projeto: `pyproject.toml`, estrutura `src/personalrag/`, lint (ruff), pytest, pre-commit.
- Estrutura inicial:
  ```
  src/personalrag/
    config.py        # leitura/validação do config.yaml (pydantic)
    ingest/          # scanner, parsers, chunking, embeddings
    store/           # abstração do vector store
    query/           # retriever, reranker, montagem de prompt
    llm/             # backends: ollama_local.py, anthropic_external.py
    privacy/         # preview de payload, redaction, consentimento
    cli.py           # comandos: index, ask, watch, status
  ```

### Fase 1 — Ingestão multi-formato (alvo: semanas 2–3)
- [ ] M1 — `personalrag index` varre as pastas do config, extrai texto de PDF, DOCX, XLSX, PPTX, MD, TXT, HTML e arquivos de código (incluindo `.prw`/`.tlpp`), gera chunks com metadados (caminho, página/linha, mtime, hash) e persiste no ChromaDB.
- Indexação **incremental**: reindexa só arquivos novos/alterados (hash + mtime); remove do índice arquivos deletados.
- `personalrag watch`: monitora as pastas e atualiza o índice em tempo real.
- Chunking sensível ao tipo: texto corrido por sentenças/parágrafos; código por função/classe (para ADVPL/TL++, split por `Function`/`Method`/`Class` via regex até existir parser dedicado).

### Fase 2 — Consulta RAG local (alvo: semanas 4–5)
- [ ] M2 — `personalrag ask "pergunta"` responde usando só recursos locais: retrieval top-k → rerank → prompt com contexto → LLM via Ollama → resposta **com citações** (arquivo, página/linha, trecho).
- Filtros de busca: por pasta, por tipo de arquivo, por data (`--folder`, `--type`, `--since`).
- Modo chat com histórico na sessão (`personalrag chat`).
- Métrica mínima de qualidade: conjunto de ~20 perguntas/respostas de referência sobre um corpus de teste, avaliadas a cada mudança de chunking/embedding.

### Fase 3 — Modo externo com alerta de exposição (alvo: semana 6)
- [ ] M3 — Flag `--external` (ou `mode: external`) roteia a geração para a API externa, **sempre** precedida de:
  1. **Preview do payload**: lista dos chunks recuperados que serão enviados, com origem de cada um (arquivo/trecho) e contagem de tokens;
  2. **Redaction opcional**: mascaramento de padrões sensíveis (CPF, CNPJ, e-mail, chaves/senhas detectadas) antes do envio, com diff do que foi mascarado;
  3. **Confirmação explícita** (`y/N`, default = não enviar) — não existe configuração para pular a confirmação;
  4. **Log de auditoria local** (`~/.personalrag/audit.log`): o que foi enviado, quando e para qual provedor.
- Embeddings continuam 100% locais mesmo em modo externo — só os chunks recuperados + pergunta são enviados, nunca o índice.

### Fase 4 — Interface web local (alvo: semanas 7–8)
- [ ] M4 — FastAPI servindo UI em `127.0.0.1` (sem exposição de rede): campo de busca, resposta com citações clicáveis, seletor local/externo com o mesmo fluxo de consentimento (modal mostrando payload), tela de status do índice (nº de docs, pendências, últimas indexações).

### Fase 5 — Especialização em ADVPL / TL++ (alvo: semanas 9–12)
Estratégia em dois degraus — o degrau 1 pode se provar suficiente:

- [ ] M5a — **RAG-first (sem treino)**: indexar os fontes ADVPL/TL++ e a documentação TDN/tlpp disponível localmente; prompt de sistema com convenções da linguagem; avaliar com um conjunto de ~30 tarefas reais (explicar função, gerar código, achar onde algo é feito).
- [ ] M5b — **Fine-tuning local (QLoRA)**, se M5a não bastar:
  1. **Dataset**: extrair pares instrução→código dos repositórios do usuário (docstrings/comentários → implementação; cabeçalhos de função → corpo), mais Q&A sintético gerado pelo próprio pipeline RAG e revisado por amostragem. Alvo inicial: 3–10k exemplos limpos.
  2. **Base**: `qwen2.5-coder-7b` (bom em código, viável em GPU de consumo com QLoRA 4-bit; sem GPU, avaliar 1.5B/3B).
  3. **Treino**: Unsloth ou Axolotl, LoRA rank 16–32, avaliação hold-out por perplexidade + as mesmas ~30 tarefas de M5a comparando base vs. fine-tuned.
  4. **Serving**: exportar adaptador/merge para GGUF e servir via Ollama (`personalrag` só troca o nome do modelo no config).
  - Requisito de hardware: GPU ≥ 12 GB VRAM para QLoRA no 7B (ou cloud privado pontual, com o mesmo alerta de exposição aplicado ao dataset).

### Fase 6 — Qualidade e empacotamento (alvo: semanas 13–14)
- [ ] M6 — Suíte de avaliação automatizada (retrieval hit-rate + qualidade de resposta), testes de regressão de parsers, instalação em um comando (`pipx install` ou script), documentação de uso e de privacidade no README.

## Fora de escopo (por enquanto)

- Sincronização multi-máquina / índice compartilhado — foco é privacidade em máquina única.
- Suporte a e-mail (PST/MBOX) e áudio/vídeo (transcrição) — avaliar após a Fase 4.
- App desktop empacotado (Electron/Tauri) — a UI web local resolve primeiro.
- Treinar modelo do zero — custo/benefício não justifica; fine-tuning já cobre o objetivo.

## Riscos e mitigação

| Risco | Impacto | Mitigação |
|---|---|---|
| Qualidade de embedding fraca em PT-BR | respostas irrelevantes | usar `bge-m3` (multilíngue); benchmark na Fase 2 antes de fixar |
| PDFs escaneados sem texto | lacunas no índice | OCR opcional (Tesseract) sinalizado no status do índice |
| Hardware insuficiente p/ LLM 7B local | latência alta / inviável | fallback para modelos 1.5B–3B; quantização Q4; documentar requisitos |
| Dataset ADVPL/TL++ pequeno ou ruidoso | fine-tuning piora o modelo | degrau M5a primeiro; curadoria por amostragem; comparação base vs. tuned antes de adotar |
| Vazamento acidental em modo externo | exposição de dado privado | confirmação obrigatória não-desligável + redaction + audit log (Fase 3) |
| Índice desatualizado | respostas obsoletas | watcher (Fase 1) + indicador de frescor na resposta |

## Próximos passos imediatos

1. Executar Fase 0: scaffolding do projeto e CI mínima.
2. Definir corpus de teste (pasta de exemplo com PDF/DOCX/XLSX/código) para validar a ingestão.
3. Implementar M1 (ingestão + índice persistente) e medir tempo/qualidade de indexação.
