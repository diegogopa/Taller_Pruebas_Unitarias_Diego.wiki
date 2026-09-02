<html>
<body>
<!--StartFragment--><html><head></head><body><h1>AAA y Pruebas Unitarias</h1><h2>1. Patrón AAA</h2><p>Las pruebas unitarias del proyecto utilizan el patrón <strong>AAA</strong>:</p><p><strong>Arrange → Act → Assert</strong></p><p>Este patrón permite organizar cada prueba en tres etapas claramente diferenciadas.</p><h3>Arrange</h3><p>Se preparan los objetos y datos necesarios para ejecutar la prueba.</p><h3>Act</h3><p>Se ejecuta el método que se desea probar.</p><h3>Assert</h3><p>Se verifica que el resultado obtenido sea igual al resultado esperado.</p><hr><h2>2. Ejemplo utilizado</h2><p>Una de las pruebas verifica que una persona viva, adulta y con un ID válido pueda ser registrada.</p><p>La estructura conceptual es:</p><pre><code class="language-text">Arrange
Crear una persona válida.

Act
Registrar la persona.

Assert
Verificar que el resultado sea VALID.
</code></pre><hr><h2>3. Aplicación en el proyecto</h2><p>Las pruebas utilizan <code inline="">@BeforeEach</code> para crear una instancia nueva de <code inline="">Registry</code> antes de cada prueba.</p><p>Esto evita que el estado de una prueba afecte a otra.</p><p>La estructura general utilizada es:</p><pre><code class="language-java">@BeforeEach
void setUp() {
    registry = new Registry();
}
</code></pre><p>Cada prueba trabaja entonces con una instancia independiente.</p><hr><h2>4. Pruebas implementadas</h2><p>La clase <code inline="">RegistryTest</code> contiene pruebas para las principales reglas del sistema.</p><p>Se cubren casos como:</p>
Caso | Resultado esperado
-- | --
Persona válida | VALID
Persona fallecida | DEAD
Persona null | INVALID
ID inválido | INVALID
Edad 121 | INVALID_AGE
Edad 17 | UNDERAGE
ID duplicado | DUPLICATED
Edad -1 | INVALID_AGE
Edad 0 | UNDERAGE
Edad 18 | VALID
Edad 120 | VALID

<p>En total se tienen <strong>13 pruebas JUnit</strong> en <code inline="">RegistryTest</code>.</p><hr><h2>5. Valores límite</h2><p>Los valores límite son especialmente importantes en este proyecto porque la edad tiene un rango definido.</p><p>Se probaron explícitamente:</p><pre><code class="language-text">-1
0
17
18
120
121
</code></pre><p>Estos valores permiten verificar las fronteras de las reglas de edad.</p><hr><h2>6. Ventajas del patrón AAA</h2><p>El uso de AAA permite:</p><ul><li><p>Facilitar la lectura de las pruebas.</p></li><li><p>Separar la preparación de los datos de la ejecución.</p></li><li><p>Identificar fácilmente qué comportamiento está siendo comprobado.</p></li><li><p>Facilitar el mantenimiento de las pruebas.</p></li><li><p>Evitar pruebas excesivamente complejas.</p></li></ul><hr><h2>7. Criterios utilizados</h2><p>Las pruebas fueron diseñadas buscando que:</p><ol><li><p>Cada prueba valide un comportamiento específico.</p></li><li><p>Los datos de entrada sean claros.</p></li><li><p>El resultado esperado sea explícito.</p></li><li><p>Se cubran las clases de equivalencia.</p></li><li><p>Se cubran los valores límite.</p></li><li><p>Las pruebas sean independientes.</p></li><li><p>El nombre de la prueba describa el comportamiento evaluado.</p></li></ol><hr><h2>8. Resultado</h2><p>Las pruebas JUnit fueron ejecutadas mediante Maven utilizando:</p><pre><code class="language-text">mvn clean test
</code></pre><p>Resultado final:</p><pre><code class="language-text">Tests run: 21
Failures: 0
Errors: 0
</code></pre><p>Por lo tanto, todas las pruebas definidas para el proyecto pasan correctamente.</p></body></html><!--EndFragment-->
</body>
</html>