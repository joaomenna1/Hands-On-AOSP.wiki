# 🧩 Hands-On-AOSP Wiki

## ⚔️ Relatório das Atividades

Nesta seção ficam alocadas as informações das tarefas realizadas pela equipe.

---

### 🧠 Atividade 1.1 – Encontrar o código fonte da tela de desbloqueio

---

### 🔐 Atividade 1.2 – Encontre o código fonte da tela de configurações de desbloqueio

#### **A) Descreva como vocês encontraram o arquivo que guarda a string "Choose a new screen lock"**

**a.1** – O método utilizado foi a pesquisa no **Android Code Search** ([https://cs.android.com/](https://cs.android.com)).
No campo de busca, foi feita a pesquisa conforme o exemplo da atividade:

```
"Choose a new screen lock"
```

**a.2** – O mecanismo de busca retornou o arquivo:

```
packages/apps/Settings/res/values-en-rGB/strings.xml
```

**a.3** – Dentro desse arquivo, foi encontrada a linha:

```
Choose a new screen lock
```

Portanto, a string que armazena o texto **“Choose a new screen lock”** possui o atributo `name`:

```
lock_settings_picker_update_lock_title
```

Esse é o identificador usado pelo código Java do Android para referenciar essa string no aplicativo **Settings**.

---

#### **B) Explique como usou a tag name dessa string para encontrar o código fonte que define a tela de configurações de desbloqueio**

Após identificar o nome da string (`lock_settings_picker_update_lock_title`), o próximo passo foi procurar onde ela é utilizada no código-fonte Java do app **Settings**.

**b.1** – Foi feita uma busca no diretório do código-fonte do Settings (no AOSP):

```bash
grep -R "R.string.lock_settings_picker_update_lock_title" packages/apps/Settings/src/
```

**b.2** – A busca revelou que a string é usada no arquivo:

```
packages/apps/Settings/src/com/android/settings/password/ChooseLockGeneric.java
```

**b.3** – Dentro desse arquivo, no método `updateActivityTitle()`, encontramos:

```java
if (updateExistingLock) {
    getActivity().setTitle(R.string.lock_settings_picker_update_lock_title);
} else {
    getActivity().setTitle(R.string.lock_settings_picker_new_lock_title);
}
```

Esse trecho define o título da tela de seleção de bloqueio de tela (“Choose a new screen lock” ou “Choose screen lock”), dependendo do contexto — se o usuário está criando um novo bloqueio ou atualizando um existente.

Logo, o código que usa essa string pertence à classe **`ChooseLockGeneric.ChooseLockGenericFragment`**, responsável pela **tela principal de configuração de bloqueio do dispositivo Android**.

---

#### **C) Alunos responsáveis pela task e principais contribuições**

| Aluno                               | Contribuição principal                                                                                                                                                               |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Poliana Tomé**                    | Realizou a busca no Android Code Search e identificou o arquivo `strings.xml` com a definição da string “Choose a new screen lock”.                                                  |
| **João Menna**                      | Orientou a análise do código Java, utilizando o identificador `lock_settings_picker_update_lock_title` para localizar onde ele era usado no código-fonte (`ChooseLockGeneric.java`). |
| **Poliana Tomé** e **Matheus Arce** | Documentaram o processo e descreveram a relação entre o recurso de string XML e o título exibido na tela de configurações de desbloqueio. Também revisaram a explicação final.       |

---

### ⚙️ Atividade 2.0 – Encontre o código fonte que controla a tela de configurações do desbloqueio por padrão

---

### 🧩 Atividade 2.1 – Encontre a estrutura que guarda as opções de desbloqueio disponíveis

---

### 🪞 Atividade 3.0 – Múltiplas telas de configuração

---

Quer que eu também monte um **template padronizado** (modelo de estrutura) para as próximas atividades, para manter a wiki consistente?