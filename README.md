¿Por qué es mala práctica usar SELECT * en producción? 
Utilizar SELECT * en la tabla producción puede ser una mala practica por varias razones:
- Rendimiento: al utilizar la consulta SELECT * nos arrojara todas las columnas de la tabla con sus respectivos datos. Probablemente esta tabla contenga muchas filas y datos que no son necesarios para nuestro analisis, esto genera consumo de memoria y tiempo haciendo que el sistema resulte mas lento.
- Seguridad: al recuperar todas las columnas, existe el riesgo de exponer información sensible como contraseñas, datos personales o información confidencial que no debería ser utilizada ni mostrada.

¿Por qué son importantes los alias para un stakeholder no técnico?
Los alias son importantes porque facilita la comprensión e interpretación de los datos. Una persona no tecnica ni familiarizada con un idioma que no es el habitual puede tener complicaciones a la hora de realizar consultas y en base a ello tomar malas decisiones
Por ejemplo, la columna llamada total_amount, ese nombre puede no ser evidente para una persona del área de finanzas. Utilizando un alias, por ejemploí: SELECT total_amount AS Monto_Total FROM Sales;
Se representa un nombre mucho más claro y fácil de interpretar para cualquier persona del área de finanzas, sin necesidad de conocer la estructura interna de la base de datos.
