<html><head></head><body><p>Claro — aqui está o mesmo resumo, <strong>sem emojis</strong> e em Markdown puro:</p>
<hr>
<h2>Resumo — Funcionamento do Grid 3×3 e Verificação do Padrão no Android</h2>
<h3>1. Onde o grid 3×3 é definido</h3>
<ul>
<li>
<p><strong>Classe:</strong> <code inline="">LockPatternView</code></p>
</li>
<li>
<p><strong>Arquivo:</strong> <code inline="">frameworks/base/core/java/com/android/internal/widget/LockPatternView.java</code></p>
</li>
<li>
<p>O grid 3×3 é representado pela classe interna <code inline="">LockPatternView.Cell</code>.</p>
</li>
<li>
<p>Cada célula tem coordenadas (<code inline="">row</code>, <code inline="">column</code>) e há 9 células (3×3).</p>
</li>
<li>
<p>Essa view gerencia o desenho, os toques e a lista de células selecionadas.</p>
</li>
</ul>
<hr>
<h3>2. Onde o padrão desenhado é detectado</h3>
<ul>
<li>
<p><strong>Callback:</strong> <code inline="">onPatternDetected(List&lt;LockPatternView.Cell&gt; pattern)</code></p>
</li>
<li>
<p><strong>Classe típica:</strong> <code inline="">KeyguardPatternView</code></p>
</li>
<li>
<p>Esse método é chamado quando o usuário termina de desenhar o padrão.</p>
</li>
<li>
<p>Ele envia a lista de células (<code inline="">List&lt;Cell&gt;</code>) para verificação.</p>
</li>
</ul>
<hr>
<h3>3. Onde o padrão é comparado com o salvo</h3>
<ul>
<li>
<p><strong>Classe:</strong> <code inline="">LockPatternUtils</code></p>
</li>
<li>
<p><strong>Método principal:</strong></p>
<pre><code class="language-java">return getLockSettings().checkPattern(patternToString(pattern), userId);
</code></pre>
</li>
<li>
<p>O método converte o padrão desenhado em uma string/hash.</p>
</li>
<li>
<p>Em seguida, envia essa representação para o serviço do sistema (<code inline="">LockSettingsService</code>), que faz a verificação com o padrão salvo.</p>
</li>
</ul>
<hr>
<h3>4. Onde a verificação real acontece</h3>
<ul>
<li>
<p><strong>Classe:</strong> <code inline="">LockSettingsService</code></p>
</li>
<li>
<p><strong>Arquivo:</strong> <code inline="">services/core/java/com/android/server/locksettings/LockSettingsService.java</code></p>
</li>
<li>
<p>Essa classe acessa os dados armazenados (por exemplo, <code inline="">gesture.key</code> ou credenciais protegidas via Gatekeeper).</p>
</li>
<li>
<p>Ela realiza a comparação criptográfica entre o padrão digitado e o armazenado.</p>
</li>
</ul>
<hr>
<h3>5. Fluxo completo (resumo passo a passo)</h3>

Etapa | Classe / Método | Descrição
-- | -- | --
1 | LockPatternView | Cria o grid 3×3 e coleta a sequência de células.
2 | onPatternDetected() | Chamado ao terminar o desenho.
3 | LockPatternChecker.checkPattern() | Inicia a verificação em background.
4 | LockPatternUtils.checkPattern() | Converte e envia o padrão.
5 | getLockSettings().checkPattern() | Compara com o padrão salvo.
6 | LockSettingsService | Retorna o resultado (correto ou incorreto).


<hr>
<h3>6. Conclusão</h3>
<p>O grid 3×3 é desenhado pela <code inline="">LockPatternView</code>.<br>
Quando o usuário finaliza o desenho, o padrão é convertido e enviado por meio de <code inline="">LockPatternUtils.checkPattern()</code>, que delega a verificação ao <code inline="">LockSettingsService</code>.<br>
É nesse serviço que ocorre a comparação real entre o padrão desenhado e o padrão armazenado, determinando se o desbloqueio é válido.</p>
<hr>
</body></html>