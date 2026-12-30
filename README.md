<div align="center">
🛡️ SentinelAI
AI Firewall · Guardrails Engine · Red-Team Runner · LLM Audit Console
Inspect every prompt before it reaches the model, and every answer before it reaches the user.
![JS](https://img.shields.io/badge/JavaScript-ES2022-B5F542?style=for-the-badge&labelColor=0B0C0B)
![Crypto](https://img.shields.io/badge/Web_Crypto-SHA--256_%2B_AES--GCM-B5F542?style=for-the-badge&labelColor=0B0C0B)
![License](https://img.shields.io/badge/License-MIT-B5F542?style=for-the-badge&labelColor=0B0C0B)
▶ Live Demo
</div>
> **EN:** SentinelAI is a single-file, browser-only reference implementation of an LLM firewall: prompt-injection detection, PII and secret redaction, grounding checks, policy decisions, automated red teaming and a hash-chained audit log.
Problema de negócio vs. solução
Risco ao levar LLMs para produção	Resposta do SentinelAI
Usuário sobrescreve as instruções do sistema	Bloqueio de injection e jailbreak antes da LLM
CPF, cartão ou chave vazam para o provedor	Redação antes do envio
IA inventa preço ou SLA	Grounding Score contra o contexto autorizado
Auditoria sem evidência	Ledger encadeado por SHA-256
Custo com requisições maliciosas	Estimativa de tokens e USD poupados
Arquitetura
```mermaid
flowchart LR
  U[Usuário] --> G
  subgraph G[Guardrail Engine]
    I[Injection] --> P[PII e segredos] --> D[Política e FinOps]
  end
  D -->|ALLOWED / REDACTED| L[LLM Gateway<br/>Sandbox ou Live API]
  L --> H[Grounding Check]
  H --> A[Audit Ledger SHA-256]
  D -->|BLOCKED| A
  A --> B[Dashboard]
```
Cadeia criptográfica
```mermaid
graph LR
  G[genesis 000…] -->|prevHash| B0[bloco 0<br/>blockHash A]
  B0 -->|prevHash = A| B1[bloco 1<br/>blockHash B]
  B1 -->|prevHash = B| B2[bloco 2<br/>blockHash C]
  X[1 caractere alterado no bloco 0] -.->|hash diverge| B0
```
No código, `blockHash` é o campo `hash`.
Funcionalidades
Recurso	O que faz
Red Team Autopilot	5 ataques e nota de A+ a F
PII & Secret Redaction	CPF validado, e-mail, telefone, cartão, JWT, API keys
Grounding Check	Confere números e termos da resposta com o contexto
Kill-Switch	Circuit breaker que bloqueia tudo
FinOps	Economia estimada (referência: US$ 5 por 1M de tokens)
i18n	PT-BR e EN
Acessibilidade	Teclado, ARIA, alto contraste, redução de movimento (meta: WCAG 2.1 AA)
Guia rápido
Sandbox: abra `index.html` e clique em Inspecionar em um cenário. Não precisa de chave (as bibliotecas vêm de CDN, então é preciso internet).
Live API: em Criptografia e API, informe endpoint compatível com OpenAI, modelo e chave. Depois marque Usar Live API.
Adulteração: em Auditoria forense, use Simular adulteração e depois Restaurar.
GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
Limites de segurança
Este projeto é uma demonstração. As detecções usam heurísticas e podem ser contornadas. Um ledger no navegador evidencia edições simples, mas quem controla o dispositivo pode recalcular a cadeia. A chave AES fica na sessão, acessível a scripts da página. Em produção, execute os guardrails no servidor, guarde segredos em um cofre e ancore os hashes externamente.
Autor e licença
Criado por Caio Henrique Macedo. Licença MIT.
