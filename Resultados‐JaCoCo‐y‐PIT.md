# Resultados de JaCoCo y PIT

## 1. JaCoCo

JaCoCo fue utilizado para medir la cobertura de las pruebas sobre el código del proyecto.

La ejecución se realizó mediante Maven.

El reporte generado se encuentra en:

```text
registraduria/target/site/jacoco/index.html
```
<img width="1482" height="442" alt="image" src="https://github.com/user-attachments/assets/4989ba33-bd54-4238-b2a6-4c86fa827d0a" />

---

## 2. Resultado de cobertura

El resultado obtenido fue aproximadamente:

**95% de cobertura de instrucciones.**

Además, el servicio principal `Registry` obtuvo cobertura completa en sus ramas.

Resultado relevante:

| Métrica                        | Resultado |
| ------------------------------ | --------: |
| Cobertura de instrucciones     |       95% |
| Cobertura de ramas de Registry |      100% |
| Cobertura requerida            |       80% |

Por lo tanto, el proyecto supera el porcentaje mínimo establecido.
<img width="777" height="336" alt="image" src="https://github.com/user-attachments/assets/2c7f2bc0-db35-4879-b233-e66c2e4f9e45" />

---

## 3. Código no cubierto

El pequeño porcentaje de código no cubierto corresponde principalmente a elementos del modelo que no son necesarios para las reglas principales del servicio.

La lógica crítica de `Registry` quedó cubierta por las pruebas.

Esto es importante porque el objetivo no es solamente alcanzar un porcentaje alto, sino garantizar que las reglas de negocio importantes sean evaluadas.

---

## 4. PIT

PIT fue utilizado para realizar **mutation testing**.

Esta técnica modifica temporalmente el código de diferentes maneras para comprobar si las pruebas son capaces de detectar esos cambios.

Una mutación eliminada significa que alguna prueba detectó correctamente el comportamiento incorrecto.

---

## 5. Resultado de PIT

El análisis produjo:

| Métrica                   | Resultado |
| ------------------------- | --------: |
| Mutaciones generadas      |        24 |
| Mutaciones eliminadas     |        22 |
| Mutaciones sobrevivientes |         0 |
| Mutation Score            |       92% |
| Test Strength             |      100% |

El porcentaje de mutation score supera el mínimo requerido del 60%.

---

## 6. Mutaciones eliminadas

Entre las mutaciones detectadas estuvieron cambios en:

* Condiciones.
* Valores booleanos.
* Retornos primitivos.
* Retornos `null`.
* Negación de condiciones.

Las pruebas fueron capaces de detectar estos cambios incorrectos.

---

## 7. Mutaciones sin cobertura

Se identificaron 2 mutaciones que no tenían cobertura directa.

Estas correspondieron a mutaciones relacionadas con retornos `null` y objetos vacíos en código que no forma parte de la lógica principal cubierta por las pruebas.

Es importante diferenciarlas de las mutaciones sobrevivientes.

Una mutación **sin cobertura** no significa que una prueba haya fallado en detectarla; significa que el código mutado no fue ejecutado por ninguna prueba.

En este análisis:

```text
Mutaciones sobrevivientes = 0
```

Por lo tanto, no existen mutaciones incorrectas que hayan sido ejecutadas y hayan pasado desapercibidas.

---

## 8. Comparación entre JaCoCo y PIT

JaCoCo y PIT miden aspectos diferentes.

### JaCoCo

Responde principalmente:

> ¿Qué porcentaje del código fue ejecutado por las pruebas?

En este proyecto:

```text
95%
```

### PIT

Responde:

> ¿Las pruebas son capaces de detectar cambios incorrectos en el código?

En este proyecto:

```text
92% mutation score
```

Por lo tanto, tener una cobertura alta no garantiza por sí sola que las pruebas sean buenas.

El resultado de PIT permite comprobar que las pruebas tienen una buena capacidad para detectar cambios incorrectos.

---

## 9. Conclusión

Los resultados obtenidos demuestran una buena calidad de las pruebas:

* JaCoCo supera el 80% requerido.
* PIT supera el 60% requerido.
* No existen mutaciones sobrevivientes.
* Las reglas principales del dominio están cubiertas.
* Las pruebas detectan modificaciones incorrectas en la lógica.

Estos resultados complementan las pruebas unitarias y las pruebas basadas en propiedades desarrolladas durante el proyecto.
