# OSINT-Toolkit (Bash)

Ferramenta simples em **Bash** para coleta de informações OSINT diretamente pelo terminal.  
Inclui funções para extrair IP, CNPJ, links externos e e-mails de um alvo.

---

## 📌 Funcionalidades

### 🔍 1. Descobrir IP
- Consulta DNS usando `host`
- Extrai IPv4 com regex

### 🧾 2. Descobrir CNPJ
- Usa `whois` para obter:
  - CNPJ
  - Nome do responsável (owner)

### 🔗 3. Listar Links Externos
- Baixa a página com `wget`
- Extrai todos os `https://` e `http://` com regex
- Remove duplicados automaticamente

### 📧 4. Listar E-mails
- Varre o HTML por padrões válidos de email
- Usa regex padrão de captura

---

## 🚀 Como usar

Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/osint-toolkit
cd osint-toolkit
