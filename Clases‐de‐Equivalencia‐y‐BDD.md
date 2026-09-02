<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Clases de Equivalencia y BDD</h1><h2>1. Clases de equivalencia</h2><p>Las clases de equivalencia permiten dividir los posibles valores de entrada en grupos que deberían producir un comportamiento equivalente.</p><p>Para este proyecto se identificaron las siguientes clases.</p><hr><h2>2. Matriz de clases de equivalencia</h2>
Clase | Condición | Representante | Resultado
-- | -- | -- | --
CE1 | Persona nula | null | INVALID
CE2 | ID inválido | 0 | INVALID
CE3 | ID negativo | -1 | INVALID
CE4 | Persona fallecida | alive = false | DEAD
CE5 | Edad negativa | -1 | INVALID_AGE
CE6 | Menor de edad | 17 | UNDERAGE
CE7 | Adulto válido | 18 | VALID
CE8 | Adulto válido dentro del límite | 120 | VALID
CE9 | Edad superior al límite | 121 | INVALID_AGE
CE10 | ID duplicado | ID previamente registrado | DUPLICATED

<hr><h1>4. Reglas de negocio</h1><p>Las reglas principales son:</p><h3>R1 – Persona nula</h3><pre><code class="language-text">Person == null
</code></pre><p>Resultado:</p><pre><code class="language-text">INVALID
</code></pre><h3>R2 – ID inválido</h3><pre><code class="language-text">ID &lt;= 0
</code></pre><p>Resultado:</p><pre><code class="language-text">INVALID
</code></pre><h3>R3 – Persona fallecida</h3><pre><code class="language-text">alive == false
</code></pre><p>Resultado:</p><pre><code class="language-text">DEAD
</code></pre><h3>R4 – Edad inválida</h3><pre><code class="language-text">age &lt; 0 || age &gt; 120
</code></pre><p>Resultado:</p><pre><code class="language-text">INVALID_AGE
</code></pre><h3>R5 – Menor de edad</h3><pre><code class="language-text">0 &lt;= age &lt; 18
</code></pre><p>Resultado:</p><pre><code class="language-text">UNDERAGE
</code></pre><h3>R6 – ID duplicado</h3><p>Si el ID ya fue registrado:</p><pre><code class="language-text">DUPLICATED
</code></pre><h3>R7 – Registro válido</h3><p>Una persona puede ser registrada cuando:</p><pre><code class="language-text">ID &gt; 0
AND
alive == true
AND
18 &lt;= age &lt;= 120
AND
ID no registrado
</code></pre><p>Resultado:</p><pre><code class="language-text">VALID
</code></pre><hr><h1>5. Escenarios BDD</h1><p>Los escenarios se expresan mediante el formato:</p><p><strong>Given → When → Then</strong></p><hr><h2>Escenario 1: Registrar una persona válida</h2><p><strong>Given</strong> una persona viva, con ID válido y edad de 18 años o más.</p><p><strong>When</strong> se intenta registrar la persona.</p><p><strong>Then</strong> el sistema debe devolver <code inline="">VALID</code>.</p><hr><h2>Escenario 2: Registrar una persona fallecida</h2><p><strong>Given</strong> una persona con un ID válido pero cuyo estado es <code inline="">alive = false</code>.</p><p><strong>When</strong> se intenta registrar.</p><p><strong>Then</strong> el sistema debe devolver <code inline="">DEAD</code>.</p><hr><h2>Escenario 3: Registrar una persona menor de edad</h2><p><strong>Given</strong> una persona viva con una edad entre 0 y 17 años.</p><p><strong>When</strong> se intenta registrar.</p><p><strong>Then</strong> el sistema debe devolver <code inline="">UNDERAGE</code>.</p><hr><h2>Escenario 4: Registrar una persona con edad inválida</h2><p><strong>Given</strong> una persona cuya edad es menor que 0 o mayor que 120.</p><p><strong>When</strong> se intenta registrar.</p><p><strong>Then</strong> el sistema debe devolver <code inline="">INVALID_AGE</code>.</p><hr><h2>Escenario 5: Registrar una persona dos veces</h2><p><strong>Given</strong> una persona válida que ya fue registrada.</p><p><strong>When</strong> se intenta registrar nuevamente utilizando el mismo ID.</p><p><strong>Then</strong> el sistema debe devolver <code inline="">DUPLICATED</code>.</p><hr><h2>Escenario 6: Registrar una persona con ID inválido</h2><p><strong>Given</strong> una persona cuyo ID es menor o igual a cero.</p><p><strong>When</strong> se intenta registrar.</p><p><strong>Then</strong> el sistema debe devolver <code inline="">INVALID</code>.</p><hr><h2>6. Importancia del análisis</h2><p>Las clases de equivalencia permitieron reducir el número de casos necesarios sin perder cobertura de las reglas principales.</p><p>Los valores límite fueron especialmente importantes porque los errores suelen aparecer precisamente en las fronteras entre las clases.</p><p>El uso combinado de equivalencia, valores límite y BDD permitió diseñar las pruebas desde el comportamiento esperado del sistema.</p></body></html><!--EndFragment-->
</body>
</html>