# Funcionamento do Grid 3x3 e Verificação do Padrão no Android

## 1. Onde o grid 3x3 é definido

- **Classe:** `LockPatternView`  
- **Arquivo:** `frameworks/base/core/java/com/android/internal/widget/LockPatternView.java`  

O grid 3×3 é representado pela classe interna `LockPatternView.Cell`.  
Cada célula contém coordenadas (`row`, `column`) e há 9 células (3×3).  
Essa view é responsável por desenhar o padrão, registrar os toques e manter a lista de células selecionadas.

## 2. Onde o padrão desenhado é detectado

- **Callback:** `onPatternDetected(List<LockPatternView.Cell> pattern)`  
- **Classe típica:** `KeyguardPatternView`  

Esse método é chamado quando o usuário termina de desenhar o padrão.  
Ele envia a lista de células (`List<Cell>`) para ser validada pelo sistema.

## 3. Onde o padrão é comparado com o salvo

- **Classe:** `LockPatternUtils`  
- **Método principal:**

```java
return getLockSettings().checkPattern(patternToString(pattern), userId);
