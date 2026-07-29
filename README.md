# SQL SELECT Fundamentals

## Descripción

Este proyecto contiene consultas básicas SQL realizadas sobre la tabla `sales` de TechStore. 
El objetivo es practicar el uso de `SELECT`, la selección de columnas específicas y la utilización de alias (`AS`) para generar consultas más claras y comprensibles.

## ¿Por qué es mala práctica usar SELECT * en producción?

Utilizar `SELECT *` puede afectar el rendimiento porque recupera todas las columnas de la tabla, incluso aquellas que no son necesarias. 
Además, dificulta el mantenimiento del código, ya que si la estructura de la tabla cambia, la consulta devolverá nuevas columnas sin que el desarrollador lo haya previsto. 
Por último, puede exponer información sensible que no debería mostrarse a determinados usuarios.

## ¿Por qué son importantes los alias para un stakeholder no técnico?

Los alias permiten reemplazar nombres técnicos de la base de datos por nombres más claros y fáciles de interpretar para quienes utilizan los reportes, como el equipo de finanzas.

Por ejemplo:

```sql
SELECT total_amount AS monto_total
FROM sales;
```

En lugar de visualizar **total_amount**, el equipo de finanzas verá **monto_total**, un nombre mucho más intuitivo que facilita la lectura e interpretación del reporte sin necesidad de conocer la estructura de la base de datos.
