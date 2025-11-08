
## 👩‍💻 Atividade – Estrutura e Análise do Sistema de Desbloqueio (AOSP)

---

### **Desenvolvedor 4 – Matheus Tenazor Arce**

#### 🧱 Tarefa:

**Encontrar a estrutura que guarda as opções de desbloqueio disponíveis.**

#### 📸 Print:

<img width="1131" height="774" alt="print_2_1" src="https://github.com/user-attachments/assets/77d5af1d-1808-4ad8-9367-1a2b1e0e9b85" />

#### 🧩 Explicação:

* O atributo **`quality`** representa o **nível de segurança** do tipo de bloqueio selecionado.
* O campo **`lock.defaultQuality`** define um **padrão de qualidade mínima exigida** para o método de bloqueio (ex: PIN, senha, padrão etc.).
* Essa configuração influencia diretamente a **robustez da autenticação** e o comportamento das telas de configuração do lockscreen.

**Responsável:** Matheus Tenazor Arce

