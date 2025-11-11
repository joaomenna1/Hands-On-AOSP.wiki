<html><head></head><body><pre><code class="language-markdown"># Funcionamento do Grid 3x3 e Verificação do Padrão no Android

## 1. Onde o grid 3x3 é definido

- **Classe:** `LockPatternView`  
- **Arquivo:** `frameworks/base/core/java/com/android/internal/widget/LockPatternView.java`  

O grid 3×3 é representado pela classe interna `LockPatternView.Cell`.  
Cada célula contém coordenadas (`row`, `column`) e há 9 células (3×3).  
Essa view é responsável por desenhar o padrão, registrar os toques e manter a lista de células selecionadas.

## 2. Onde o padrão desenhado é detectado

- **Callback:** `onPatternDetected(List&lt;LockPatternView.Cell&gt; pattern)`  
- **Classe típica:** `KeyguardPatternView`  

Esse método é chamado quando o usuário termina de desenhar o padrão.  
Ele envia a lista de células (`List&lt;Cell&gt;`) para ser validada pelo sistema.

## 3. Onde o padrão é comparado com o salvo

- **Classe:** `LockPatternUtils`  
- **Método principal:**

```java
return getLockSettings().checkPattern(patternToString(pattern), userId);
</code></pre>
<p>O método converte o padrão desenhado em uma string (ou hash) e envia essa representação ao serviço do sistema <code inline="">LockSettingsService</code>, responsável por verificar se o padrão coincide com o armazenado.</p>
<h2>4. Onde a verificação real acontece</h2>
<ul>
<li>
<p><strong>Classe:</strong> <code inline="">LockSettingsService</code></p>
</li>
<li>
<p><strong>Arquivo:</strong> <code inline="">services/core/java/com/android/server/locksettings/LockSettingsService.java</code></p>
</li>
</ul>
<p>Essa classe acessa os dados de credenciais armazenados (por exemplo, o arquivo <code inline="">gesture.key</code> ou dados protegidos via Gatekeeper).<br>
Ela realiza a comparação criptográfica entre o padrão desenhado e o padrão salvo para determinar se o desbloqueio é válido.</p>
<h2>5. Fluxo completo (passo a passo)</h2>

Etapa | Classe / Método | Descrição
-- | -- | --
1 | LockPatternView | Cria o grid 3×3 e registra as células desenhadas.
2 | onPatternDetected() | É chamado quando o usuário finaliza o desenho.
3 | LockPatternChecker.checkPattern() | Inicia a verificação em segundo plano.
4 | LockPatternUtils.checkPattern() | Converte o padrão e envia para o serviço do sistema.
5 | getLockSettings().checkPattern() | Faz a comunicação com o LockSettingsService.
6 | LockSettingsService | Compara o padrão inserido com o armazenado e retorna o resultado.


<h2>6. Conclusão</h2>
<p>O grid 3×3 é desenhado e manipulado pela classe <code inline="">LockPatternView</code>.<br>
Quando o usuário termina o desenho, a sequência de células é enviada para <code inline="">LockPatternUtils</code>, que converte o padrão e o transmite ao <code inline="">LockSettingsService</code>.<br>
Nesse serviço, ocorre a comparação real entre o padrão informado e o padrão armazenado, determinando se o desbloqueio será aceito ou rejeitado.</p>
<pre><code></code></pre></body></html>