<div align="center">

# 📚 PDF-RAG-Chat

### Converse com seus PDFs usando Retrieval-Augmented Generation

Faça upload de documentos PDF e obtenha respostas precisas, com citação da fonte e do número da página, geradas por um LLM que consulta uma base vetorial construída a partir do seu conteúdo.

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangChain](https://img.shields.io/badge/LangChain-0.2-1C3C3C)](https://www.langchain.com/)
[![ChromaDB](https://img.shields.io/badge/Vector%20DB-ChromaDB-6E56CF)](https://www.trychroma.com/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Demo](#-demo) · [Arquitetura](#-arquitetura) · [Instalação](#-instalação) · [API](#-api) · [Roadmap](#-roadmap)

</div>

---

## 🧭 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Demo](#-demo)
- [Como funciona o RAG](#-como-funciona-o-rag)
- [Arquitetura](#-arquitetura)
- [Stack tecnológica](#-stack-tecnológica)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Configuração](#-configuração)
- [Uso](#-uso)
- [API](#-api)
- [Estrutura de pastas](#-estrutura-de-pastas)
- [Testes](#-testes)
- [Roadmap](#-roadmap)
- [Contribuindo](#-contribuindo)
- [Licença](#-licença)

---

## 💡 Sobre o projeto

**PDF-RAG-Chat** é uma aplicação full-stack que permite fazer perguntas em linguagem natural sobre o conteúdo de um ou mais arquivos PDF. Em vez de depender apenas do conhecimento pré-treinado de um LLM (que pode "alucinar" ou desconhecer o documento), o sistema usa **RAG (Retrieval-Augmented Generation)**: os documentos são divididos em trechos, transformados em vetores (embeddings) e armazenados em um banco vetorial. Quando o usuário pergunta algo, os trechos mais relevantes são recuperados e enviados como contexto para o LLM, que gera a resposta **citando a fonte e a página**.

Este projeto foi desenhado como uma vitrine de habilidades em:

- Engenharia de **IA aplicada** (pipelines de RAG, chunking, embeddings, prompt engineering)
- **Backend** assíncrono e escalável (FastAPI, filas, streaming de respostas)
- **Bancos vetoriais** e busca por similaridade semântica
- Boas práticas de arquitetura de software (camadas, testes, containerização)

---

## 🎬 Demo

> Substitua os placeholders abaixo por um GIF/screenshot real assim que a interface estiver pronta.

| Upload do PDF | Conversa com o documento |
|---|---|
| ![upload](docs/assets/demo-upload.gif) | ![chat](docs/assets/demo-chat.gif) |

Uma demo pública (quando disponível) fica em: `https://pdf-rag-chat.exemplo.dev`

---

## ⚙️ Como funciona o RAG

```
 1. Upload         2. Parsing          3. Chunking          4. Embeddings
 ┌─────────┐      ┌───────────┐      ┌──────────────┐      ┌──────────────┐
 │  PDF(s) │ ───▶ │  Extração │ ───▶ │  Divisão em  │ ───▶ │  Vetorização │
 │         │      │  de texto │      │    trechos   │      │ (embeddings) │
 └─────────┘      └───────────┘      └──────────────┘      └──────┬───────┘
                                                                    │
                                                                    ▼
 7. Resposta       6. Geração          5. Indexação        ┌──────────────┐
 ┌─────────┐      ┌───────────┐      ┌──────────────┐      │  Vector DB   │
 │ + fontes│ ◀─── │    LLM    │ ◀─── │   Retrieval  │ ◀─── │  (Chroma)    │
 │ e páginas│      │ (contexto)│      │  (top-k sim.)│      └──────────────┘
 └─────────┘      └───────────┘      └──────────────┘
```

1. **Upload** — o usuário envia um ou mais PDFs pela UI ou pela API.
2. **Parsing** — o texto é extraído preservando metadados (nome do arquivo, número da página).
3. **Chunking** — o texto é dividido em trechos sobrepostos (ex.: 800 tokens, overlap de 150) para preservar contexto entre pedaços.
4. **Embeddings** — cada trecho é convertido em um vetor numérico que representa seu significado semântico.
5. **Indexação** — os vetores são armazenados no banco vetorial junto dos metadados de origem.
6. **Retrieval** — na pergunta do usuário, o texto da pergunta também é vetorizado e os *k* trechos mais similares (cosine similarity) são recuperados.
7. **Geração** — os trechos recuperados são injetados no prompt do LLM, que responde citando `arquivo.pdf, página X`.

---

## 🏗️ Arquitetura

```
┌────────────────────┐        ┌──────────────────────────────────────────┐
│      Frontend       │        │                  Backend                  │
│  React + Vite + TS   │  HTTP  │                 FastAPI                   │
│  Chat UI (streaming) │◀──────▶│  ┌──────────┐  ┌───────────┐  ┌────────┐  │
└────────────────────┘        │  │  Upload   │  │   RAG     │  │  Chat  │  │
                                │  │  Router   │  │  Pipeline │  │ Router │  │
                                │  └────┬─────┘  └─────┬─────┘  └───┬────┘  │
                                └───────┼──────────────┼────────────┼───────┘
                                        ▼              ▼            ▼
                                ┌──────────────┐ ┌────────────┐ ┌─────────┐
                                │  PDF Parser   │ │ Embeddings │ │   LLM   │
                                │ (pypdf /      │ │  Model     │ │ (OpenAI/│
                                │  unstructured)│ │ (OpenAI /  │ │ Claude/ │
                                └──────────────┘ │  local ST) │ │ Ollama) │
                                                  └─────┬──────┘ └─────────┘
                                                        ▼
                                                ┌──────────────┐
                                                │   ChromaDB    │
                                                │ (Vector Store)│
                                                └──────────────┘
```

O backend é dividido em camadas: **routers** (API), **services** (regra de negócio / pipeline RAG), **repositories** (acesso ao vector store e a metadados persistidos em SQLite/Postgres).

---

## 🧰 Stack tecnológica

| Camada | Tecnologia | Motivo da escolha |
|---|---|---|
| Backend | **FastAPI** + Uvicorn | Assíncrono, tipagem forte, docs OpenAPI automáticas |
| Orquestração RAG | **LangChain** (ou LlamaIndex) | Abstrações prontas para chunking, chains e retrievers |
| Banco vetorial | **ChromaDB** (local) — pluggable para **Qdrant** ou **Pinecone** em produção | Zero custo para desenvolver, fácil de trocar depois |
| Embeddings | `text-embedding-3-small` (OpenAI) ou `sentence-transformers/all-MiniLM-L6-v2` (local, grátis) | Flexibilidade entre custo/qualidade e uso 100% local |
| LLM | GPT-4o-mini / Claude / Llama 3 via **Ollama** | Suporte a múltiplos provedores via variável de ambiente |
| Extração de PDF | `pypdf`, `pdfplumber` ou `unstructured` | Cobrir PDFs simples e PDFs com layout complexo/tabelas |
| Persistência | SQLite (dev) / PostgreSQL (prod) | Metadados de documentos, histórico de conversas |
| Frontend | React + Vite + TypeScript + Tailwind | UI reativa com streaming de tokens (SSE/WebSocket) |
| Infra | Docker + docker-compose | Ambiente reprodutível, fácil deploy |
| Testes | Pytest + httpx | Testes de unidade e integração da API |

---

## ✅ Pré-requisitos

- Python **3.11+**
- Node.js **18+** (para o frontend)
- Docker e Docker Compose (opcional, mas recomendado)
- Uma chave de API de LLM (OpenAI, Anthropic, etc.) **ou** [Ollama](https://ollama.com/) instalado para rodar 100% local

---

## 🚀 Instalação

### Opção 1 — Docker (recomendado)

```bash
git clone https://github.com/seu-usuario/pdf-rag-chat.git
cd pdf-rag-chat
cp .env.example .env        # preencha suas chaves de API
docker compose up --build
```

A API sobe em `http://localhost:8000` e o frontend em `http://localhost:5173`.

### Opção 2 — Manual

```bash
# Backend
git clone https://github.com/seu-usuario/pdf-rag-chat.git
cd pdf-rag-chat/backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload

# Frontend (em outro terminal)
cd ../frontend
npm install
npm run dev
```

---

## 🔧 Configuração

Variáveis de ambiente (arquivo `.env`):

```env
# Provedor de LLM: openai | anthropic | ollama
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=

# Modelo usado para geração das respostas
LLM_MODEL=gpt-4o-mini

# Provedor de embeddings: openai | local
EMBEDDINGS_PROVIDER=openai
EMBEDDINGS_MODEL=text-embedding-3-small

# Banco vetorial
VECTOR_STORE=chroma
CHROMA_PERSIST_DIR=./data/chroma

# Chunking
CHUNK_SIZE=800
CHUNK_OVERLAP=150
TOP_K=4

# Banco de metadados
DATABASE_URL=sqlite:///./data/app.db
```

---

## 🖥️ Uso

1. Acesse `http://localhost:5173`.
2. Envie um ou mais arquivos PDF pelo botão de upload.
3. Aguarde a indexação (barra de progresso indica o status).
4. Faça perguntas em linguagem natural sobre o conteúdo enviado.
5. Cada resposta traz um bloco **"Fontes"** com o nome do arquivo e a página de onde a informação foi extraída.

Também é possível interagir apenas via API, sem UI (veja abaixo).

---

## 🔌 API

Documentação interativa (Swagger) disponível em `/docs` após subir o backend.

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/api/documents/upload` | Envia um ou mais PDFs para indexação |
| `GET`  | `/api/documents` | Lista documentos indexados |
| `DELETE` | `/api/documents/{id}` | Remove um documento e seus vetores |
| `POST` | `/api/chat` | Envia uma pergunta; retorna resposta + fontes (streaming via SSE) |
| `GET`  | `/api/chat/{session_id}/history` | Recupera o histórico de uma conversa |
| `GET`  | `/health` | Healthcheck do serviço |

**Exemplo — `POST /api/chat`**

```jsonc
// Request
{
  "session_id": "abc-123",
  "question": "Qual foi o crescimento de receita mencionado no relatório?"
}

// Response
{
  "answer": "O relatório indica crescimento de 18% no último trimestre.",
  "sources": [
    { "file": "relatorio-anual.pdf", "page": 12 },
    { "file": "relatorio-anual.pdf", "page": 13 }
  ]
}
```

---

## 📁 Estrutura de pastas

```
pdf-rag-chat/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── routers/          # upload.py, chat.py, documents.py
│   │   ├── services/         # rag_pipeline.py, embeddings.py, chunking.py
│   │   ├── repositories/     # vector_store.py, metadata_repo.py
│   │   ├── models/           # schemas Pydantic
│   │   └── core/             # config.py, logging.py
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/       # ChatWindow, UploadDropzone, SourceCard
│   │   ├── pages/
│   │   └── hooks/
│   ├── package.json
│   └── Dockerfile
├── docs/
│   └── assets/
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 🧪 Testes

```bash
cd backend
pytest -v --cov=app
```

Cobre: parsing de PDF, chunking, chamadas mockadas ao vector store e ao LLM, e testes de integração dos endpoints com `httpx.AsyncClient`.

---

## 🗺️ Roadmap

- [x] Upload e indexação de PDFs
- [x] Pipeline RAG com citação de fonte/página
- [x] Streaming de respostas (SSE)
- [ ] Suporte a múltiplos formatos (DOCX, TXT, HTML)
- [ ] Busca híbrida (vetorial + BM25/keyword)
- [ ] Reranking dos trechos recuperados (cross-encoder)
- [ ] Autenticação de usuários e múltiplos workspaces
- [ ] Deploy de referência (Fly.io / Render / AWS)
- [ ] Avaliação automática de qualidade (RAGAS)

---

## 🤝 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch: `git checkout -b feat/minha-feature`
3. Commit: `git commit -m 'feat: adiciona minha feature'`
4. Push: `git push origin feat/minha-feature`
5. Abra um Pull Request

Sugestões de issues estão marcadas com `good first issue`.

---

## 📄 Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE) para mais detalhes.

---

<div align="center">

Feito por **[Seu Nome]** — [LinkedIn](#) · [Portfólio](#) · [seu@email.com](#)

</div>
