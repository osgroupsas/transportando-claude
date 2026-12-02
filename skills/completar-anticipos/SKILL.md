---
name: completar-anticipos
description: Úsala cuando el usuario pida completar, aprobar o pasar a Completado uno o varios anticipos de proveedor en Transportando (por ejemplo AP-145 y AP-144). Muestra proveedor, valor y manifiesto de cada uno, explica los que no se pueden completar y siempre pide confirmación.
---

# Completar anticipos de proveedor

Usa las herramientas del MCP Transportando conectado.

1. Reúne los números visibles de los anticipos (por ejemplo AP-145). Pueden ser
   hasta 20 en una sola preparación. Si el usuario no da números, pregúntalos;
   no los inventes ni los busques por valor.
2. Llama `preparar_completar_anticipos` con la lista. Solo se completan
   anticipos de proveedor en borrador o en proceso.
3. Muestra en una tabla los anticipos listos con fecha, proveedor, valor en
   pesos (con símbolo y separadores de miles) y manifiesto, y el total. Debajo,
   los omitidos con su motivo (ya completado, anulado, no encontrado o número
   repetido). Explica los efectos: el anticipo queda Completado con su saldo
   disponible para la liquidación, el TMS crea sus asientos si la empresa usa
   contabilidad, y no se hace ninguna transferencia bancaria.
4. Pide una confirmación explícita. Después llama `completar_anticipos` con el
   `operacion_id`, la `version` y la `huella_documento` de la preparación.
5. Informa el resultado de cada anticipo: completado, rechazado por el TMS (con
   su motivo, por ejemplo un período cerrado o un límite de anticipo) u omitido
   porque cambió después de preparar. Para los omitidos o rechazados, prepara de
   nuevo cuando el usuario corrija la causa.
6. Si la respuesta queda incierta o la llamada se interrumpe, no la repitas:
   consulta `consultar_completar_anticipos` con el mismo `operacion_id`.

Requiere los permisos `ANTICIPO/CONSULTAR` y `ANTICIPO/ACTUALIZAR` y una
conexión con escritura. Muestra números de anticipo y nombres, nunca IDs ni
huellas.
