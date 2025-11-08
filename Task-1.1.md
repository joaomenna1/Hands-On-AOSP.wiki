# 🧩 Relatório – Atividade 1.1

## Encontrar o código-fonte da tela de desbloqueio

---

### 🔍 Etapa 1: Localização da string original

**Texto pesquisado:** `"Enter your pattern"`

**Arquivo encontrado:**
`frameworks/base/packages/SystemUI/res-keyguard/values/strings.xml`

**Conteúdo identificado:**

```xml
<string name="keyguard_enter_your_pattern">Enter your pattern</string>
```

**Nome da string (atributo `name`):**
`keyguard_enter_your_pattern`

---

### 🇧🇷 Etapa 2: Tradução da string para português

**Texto correspondente em português:**
`Desenhe o padrão`

---

### 🧠 Explicação – Como o arquivo foi encontrado

**R:** Foi realizada uma pesquisa pela expressão `"Enter your pattern"` no código-fonte do **AOSP (Android Open Source Project)**.
O resultado apontou que a string estava definida no arquivo:
`frameworks/base/packages/SystemUI/res-keyguard/values/strings.xml`.

---

### 🧩 Explicação – Como a tag `name` foi usada para achar a tradução

**R:** Após identificar o nome da string (`keyguard_enter_your_pattern`), realizou-se uma nova busca por esse identificador nos diretórios de tradução, geralmente dentro de pastas como:
`frameworks/base/packages/SystemUI/res-keyguard/values-pt/`

Nessa pasta, encontrou-se o arquivo `strings.xml` correspondente, onde a tradução associada ao mesmo `name` é:

```xml
<string name="keyguard_enter_your_pattern">Desenhe o padrão</string>
```

---

✅ **Resumo:**

* String original: `"Enter your pattern"`
* Nome da tag: `keyguard_enter_your_pattern`
* Tradução: `"Desenhe o padrão"`
* Caminho original: `frameworks/base/packages/SystemUI/res-keyguard/values/strings.xml`
* Caminho traduzido: `frameworks/base/packages/SystemUI/res-keyguard/values-pt/strings.xml`

---
