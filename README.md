<div align="center">
  
# SentinelAI

**AI Firewall · Guardrails Engine · Red-Team Runner · LLM Audit Console**

*Inspect every prompt before it reaches the model, and every answer before it reaches the user.*
## Preview da Interface

<p align="center">
  <img src="https://github.com/user-attachments/assets/98b12d4c-7f42-41c0-a00c-cfdbc45e6dba" height="900" alt="image"/>
" alt="SentinelAI — Dashboard e Firewall de IA" width="100%" />
</p>

<p>
  <a href="https://caiohenriquemacedo.github.io/SentinelAI/" target="_blank">
    <strong>Abrir Live Demo →</strong>
  </a>
</p>

<br />

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg" alt="HTML5" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg" alt="CSS3" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" alt="JavaScript" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/tailwindcss/tailwindcss-original.svg" alt="Tailwind CSS" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/github/github-original.svg" alt="GitHub" width="40" height="40" />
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

## Fluxo do Pipeline de Segurança

1. **Entrada (Usuário / App):** recebe o prompt e o contexto autorizado (RAG).
2. **Guardrail Engine (3 camadas pré-LLM):**
   - **Injection Check:** detecta override de sistema, jailbreak e encoding suspeito.
   - **PII & Secrets Redaction:** mascara CPF, e-mail, telefone, cartão, JWT e chaves de API.
   - **Policy & FinOps:** aplica a política ativa (`Strict`, `Balanced` ou `Audit-Only`), decide entre `ALLOWED`, `REDACTED` ou `BLOCKED` e calcula os tokens/USD economizados.
3. **LLM Gateway:** envia requisições aprovadas para o modo **Sandbox** ou **Live API**.
4. **Grounding Check (pós-LLM):** confere números, datas e termos da resposta contra o contexto autorizado.
5. **Audit Ledger SHA-256:** grava cada registro encadeado ao hash anterior (`prevHash` → `blockHash`), de modo que qualquer edição indevida quebra a verificação de integridade.

---

## Principais Funcionalidades

| Recurso | Descrição |
| :--- | :--- |
| **Red Team Autopilot** | Executa 5 ataques automatizados contra a política ativa e emite nota de resiliência (`A+` a `F`) |
| **PII & Secret Redaction** | Mascara CPF validado, e-mail, telefone, cartão, JWT e chaves de API (`sk-...`, `AIza...`, `ghp_...`) |
| **Grounding Check (RAG)** | Compara números, datas e termos da resposta com a base de conhecimento autorizada |
| **Kill-Switch** | *Circuit breaker* no cabeçalho para pausar e bloquear instantaneamente o gateway |
| **FinOps de Tokens** | Estimativa de tokens e custo economizado (referência: US$ 5 por 1M de tokens) |
| **Tamper Test** | Botão para simular adulteração de um log antigo e provar o alerta da cadeia SHA-256 |
| **i18n & Acessibilidade** | Interface bilíngue (`PT-BR` / `EN`), navegação por teclado, ARIA e redução de movimento |

---

## Guia Rápido

### 1. Modo Sandbox (Zero configuração)
1. Abra o arquivo `index.html` no navegador ou acesse a [Live Demo](https://caiohenriquemacedo.github.io/SentinelAI/).
2. Selecione um dos cenários prontos e clique em **Inspecionar**.

### 2. Modo Live API (Opcional)
1. Acesse a aba **Criptografia e API**.
2. Informe um endpoint compatível com OpenAI, o modelo e sua chave de API.
3. Ative o switch **Usar Live API** (a chave permanece apenas na sessão local, protegida por AES-GCM).

### 3. Teste de Adulteração (Tamper Test)
1. Acesse **Audit Log Forense**.
2. Clique em **Simular Adulteração** para ver o alerta de quebra do ledger SHA-256.
3. Clique em **Restaurar** para recuperar a cadeia íntegra.

### 4. Deploy no GitHub Pages
Vá em **Settings → Pages → Deploy from a branch → `main` / `(root)`** e salve.

---

## Limites de Segurança

Este projeto é uma implementação de referência *client-side* para fins de demonstração, portfólio e testes iniciais. As detecções usam heurísticas locais e podem ser contornadas em cenários avançados. Em ambientes de produção, execute os guardrails no servidor (*backend*), armazene segredos em cofres dedicados (Vault/KMS) e ancore os hashes externamente.

---

## Autor e Licença

Desenvolvido por **[Caio Henrique Macedo](https://github.com/CaioHenriqueMacedo)** · Distribuído sob a licença **MIT**.
