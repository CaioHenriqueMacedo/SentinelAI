<div align="center">

# SentinelAI

**AI Firewall · Guardrails Engine · Red-Team Runner · LLM Audit Console**

*Inspect every prompt before it reaches the model, and every answer before it reaches the user.*

<p>
  <a href="https://caiohenriquemacedo.github.io/SentinelAI/" target="_blank">
    <strong>Abrir Live Demo →</strong>
  </a>
</p>

<br />

<p>
  <img src="https://skillicons.dev/icons?i=html,css,js,tailwind,github&theme=dark" alt="Tech Stack" height="44" />
</p>

</div>

---

> **EN:** SentinelAI is a single-file, browser-only reference implementation of an LLM firewall featuring prompt-injection detection, PII and secret redaction, RAG grounding checks, policy decisions, automated red teaming, and a SHA-256 hash-chained audit log.

---

## Problema de Negócio vs. Solução

| Risco ao levar LLMs para produção | Como o SentinelAI resolve |
| :--- | :--- |
| **Prompt Injection / Jailbreak** | Bloqueia tentativas de override e extração de instruções antes de chegar à LLM |
| **Vazamento de Dados (PII / Segredos)** | Detecta e mascara CPF, e-mail, telefone, cartão, JWT e chaves de API antes do envio |
| **Alucinações de Preço / SLA** | Calcula o *Grounding Score* comparando a resposta com o contexto autorizado (RAG) |
| **Auditoria sem Evidência** | Gera um *Audit Ledger* imutável encadeado por hash **SHA-256** |
| **Desperdício de Tokens** | Estima a economia financeira (USD) ao barrar requisições maliciosas na borda |

---

## Arquitetura do Pipeline

```mermaid
flowchart LR
    U[Usuário / App] --> G[Guardrail Engine]

    subgraph G[Guardrail Engine - 4 Camadas]
        I[1. Injection Check] --> P[2. PII & Secrets] --> D[3. Policy & FinOps]
    end

    D -->|ALLOWED / REDACTED| L[LLM Gateway<br/>Sandbox ou Live API]
    L --> H[4. Grounding Check]
    H --> A[Audit Ledger SHA-256]
    D -->|BLOCKED| A
    A --> B[Dashboard & Drawer Forense]
