# Pruebas basadas en propiedades con jqwik

## 1. Introducción

Además de las pruebas unitarias tradicionales con JUnit 5, el proyecto utiliza **jqwik** para realizar pruebas basadas en propiedades.

Mientras que una prueba unitaria tradicional utiliza casos concretos, una propiedad describe un comportamiento que debería mantenerse para una gran cantidad de entradas.

---

## 2. Propiedades implementadas

La clase `RegistryPropertiesTest` contiene **8 propiedades**.

Cada propiedad se ejecuta normalmente con **1000 casos generados automáticamente**.

---

## 3. Propiedad: una persona fallecida siempre es rechazada

Esta propiedad verifica la regla R3.

Para cualquier persona que tenga:

```text
alive = false
```

el resultado debe ser:

```text
DEAD
```

Esto permite comprobar la regla sobre diferentes nombres, IDs y edades generados automáticamente.

---

## 4. Propiedad estructural: independencia de instancias

Se verifica que dos instancias nuevas de `Registry` produzcan el mismo resultado cuando reciben los mismos datos.

Esta propiedad ayuda a comprobar que el comportamiento inicial del servicio no depende de información externa o de un estado compartido entre instancias.

---

## 5. Propiedad de totalidad

Se verifica que el método de registro no produzca resultados inesperados ante diferentes entradas.

La propiedad comprueba que el resultado:

* No sea `null`.
* No produzca excepciones inesperadas.

Esto ayuda a evaluar la robustez del servicio.

---

## 6. Propiedad: menores de edad

Para cualquier edad generada dentro del intervalo:

```text
0 <= age <= 17
```

el resultado debe ser:

```text
UNDERAGE
```

Esta propiedad verifica directamente la regla R5.

---

## 7. Propiedad: adultos válidos

Para cualquier edad:

```text
18 <= age <= 120
```

y una persona viva con ID válido, el resultado esperado es:

```text
VALID
```

Esta propiedad verifica una parte fundamental de la regla R7.

---

## 8. Propiedad: edades inválidas

Se generan edades fuera del intervalo permitido:

```text
age < 0
```

o:

```text
age > 120
```

Para cualquier edad perteneciente a estas clases, el resultado debe ser:

```text
INVALID_AGE
```

Esta propiedad comprueba la regla R4.

---

## 9. Propiedad: IDs duplicados

Se genera una persona válida y se registra dos veces.

El comportamiento esperado es:

```text
Primer registro → VALID
Segundo registro → DUPLICATED
```

Esta propiedad comprueba la regla R6 utilizando diferentes IDs generados.

---

## 10. Propiedad: una persona menor no reserva el ID

Esta propiedad verifica una condición importante del estado del sistema.

Si una persona menor de edad intenta registrarse, el resultado debe ser:

```text
UNDERAGE
```

Posteriormente, una persona adulta con el mismo ID debe poder registrarse correctamente.

Esto garantiza que un intento inválido no reserve el ID.

---

## 11. Resultados

Las 8 propiedades fueron ejecutadas correctamente.

Cada propiedad realizó aproximadamente 1000 comprobaciones, permitiendo evaluar el comportamiento del sistema con una gran cantidad de combinaciones de entrada.

---

## 12. Ventajas de jqwik

El uso de jqwik aporta varias ventajas:

* Generación automática de datos.
* Evaluación de muchas combinaciones.
* Detección de casos que podrían no haber sido considerados manualmente.
* Verificación de reglas generales.
* Complemento a las pruebas unitarias tradicionales.

---

## 13. Relación con las pruebas tradicionales

JUnit permite comprobar casos específicos como:

```text
age = 17
age = 18
age = 120
age = 121
```

jqwik permite comprobar la propiedad general:

```text
0 <= age < 18 → UNDERAGE
```

o:

```text
18 <= age <= 120 → VALID
```

Por lo tanto, ambas técnicas son complementarias.

---

## 14. Contraste con TDD

Las pruebas unitarias se utilizaron principalmente durante las iteraciones TDD para detectar fallos concretos y guiar la implementación.

Posteriormente, jqwik permitió comprobar que las reglas implementadas también se mantienen para muchos valores diferentes.

Esto incrementa la confianza en la implementación.
