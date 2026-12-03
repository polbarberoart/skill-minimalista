---
name: minimalista
description: Úsala al diseñar, planificar, implementar o revisar código o arquitectura, sobre todo escrito por agentes, cuando una propuesta añade capas, opciones, abstracciones, casos límite o tests "por si acaso", cuando se justifica complejidad razonando sobre detalles internos sin demostrarlo, o cuando el código funciona pero cuesta entenderlo y mantenerlo. Sobreingeniería, overengineering, YAGNI, gold-plating, scope creep.
---

# Minimalista

## Principio

**Lo mínimo viable y correcto. Crecer cuando aparezca la necesidad, no antes.**

Si puedo ir de A a B andando, no construyo una moto. Si el camino cruza una
autopista, uso el paso de peatones: eso no es un extra, es llegar vivo. Si mañana
hay que ir a C, que está lejos, me compro una bici. Mañana.

Un agente tiende a escribir código "maduro" desde el primer día: todos los casos,
todas las capas, todos los tests. Cada pieza se defiende sola; el conjunto no cabe
en la cabeza de quien lo mantiene, y se salta la evolución natural en la que cada
ampliación llega con su motivo.

## Las cinco preguntas

Para cada pieza (módulo, capa, opción, caso límite, test, dependencia, comentario):

1. **Amplitud.** ¿Alguien la necesita hoy, o la pidió?
2. **Profundidad.** ¿Qué consecuencia concreta evita? Nómbrala: fuga de datos,
   salto de permisos, caída, dato corrupto, trabajo o dinero perdido, un fallo que
   el usuario verá en la práctica. Si no se puede nombrar, fuera.
3. **Premisa.** ¿Está demostrada o solo razonada? Intenta tumbarla: quita la pieza
   y ejecuta los tests o reproduce el caso. Que pasen los tests solo prueba que
   sobra si existe un test que ejercite el fallo de la pregunta 2. En concurrencia,
   tiempos límite, fugas, errores de E/S o seguridad, si la consecuencia es real y
   no hay test, la salida por defecto es **probar**, no recortar.
4. **Mantenedor.** ¿La indirección o complejidad que añade compensa el problema que
   evita?
5. **Lo estándar.** ¿Lo da ya el lenguaje, su biblioteca estándar o la plataforma?

## Lo que no se recorta

Si la pregunta 2 nombra una consecuencia de seguridad, integridad de datos, datos
personales o dinero, se construye, y bien: la solución estándar, con su test.
Mínimo no es atajo: validar lo que llega de fuera y tratar los errores reales es
parte de lo mínimo correcto.

## Cómo aplicarla

- **Al diseñar o planificar**: pasa las preguntas por cada pieza antes de escribir
  código. Lo que no pasa va a una lista "Más adelante", con lo que lo traería
  (p. ej. "cuando una segunda app lo necesite").
- **Al implementar**: antes de añadir algo que nadie pidió, responde la 2 y la 3.
  Si cubrir un caso exige maquinaria propia (envoltorios, herramientas, tests que
  dependen de detalles internos de una biblioteca) o multiplica el tamaño de la
  tarea, para y pregunta a la persona.
- **Al revisar** (un diff, un design, un módulo), una fila por hallazgo (sin cuota
  de recortes: `mantener` es un resultado válido; si no hay nada que recortar ni
  descartar, dilo sin rellenar la tabla):

  | Pieza | Qué evita | Evidencia | Propuesta |
  |---|---|---|---|
  | … | consecuencia nombrada o "ninguna" | demostrada / supuesta | mantener / recortar / probar |

## Señales de alarma

- "Por si acaso", "ya que estamos", "más robusto", "en producción se haría así".
- Una justificación que cita el código interno de una biblioteca sin un test que
  la reproduzca.
- Tests de casos que nadie ha visto ocurrir ni sabe nombrar.
- Un comentario largo para explicar por qué existe algo.
- Opciones o configuración con un único valor en uso; interfaces con una sola
  implementación (fuera de los dobles de test).
- La tarea ya es varias veces lo previsto.

## Ejemplos

**Recortar.** Propuesta: reordenar dos middleware HTTP porque el lector que limita
el cuerpo avisa al servidor mediante una interfaz no exportada, un envoltorio la
esconde y, "sin el aviso, el servidor no cierra la conexión". Razonado leyendo el
código fuente; sonaba sólido.

Pregunta 3: se aplica el orden antiguo y se ejecutan los tests. Todos pasan.
Leyendo más, el servidor ya cierra por su cuenta cuando quedan ≥256 KiB sin leer;
con menos, los descarta. Consecuencia real: descartar como mucho 256 KiB.
Decisión: orden original, sin código, sin comentario y sin test nuevos.

**Mantener y probar.** Al revisar un servidor HTTP se duda de un límite de tamaño
de cuerpo que ningún test ejercita: al quitarlo, todos los tests pasan.
Pregunta 2: sin límite, una petición maliciosa o errónea agota la memoria (caída
del proceso).
Decisión: mantener el límite y añadir el test que lo demuestra.
