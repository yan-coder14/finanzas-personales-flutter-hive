# Registro de pruebas manuales (M01–M14)

Ejecutadas en Android Emulator (`Medium_Phone_API_36.0`) sobre la compilación final de la aplicación.

| ID | Caso de prueba | Pasos ejecutados | Resultado esperado | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **M01** | Arranque inicial sin datos | Abrir aplicación limpia sin registros previos. | Muestra totales en `$0.00` y mensaje de estado vacío sin errores. | **Aprobado** |
| **M02** | Registro de ingreso | Pulsar `+`, elegir `Ingreso`, categoría `Salario`, cantidad `1500.00` y guardar. | Se registra el ingreso y actualiza el balance en `Inicio`. | **Aprobado** |
| **M03** | Registro de gastos | Registrar gastos en `Alimentación` (`85.00`), `Transporte` (`40.00`) y `Vivienda` (`450.00`). | Ingresos `$1500.00`, Gastos `$575.00`, Balance `$925.00`. | **Aprobado** |
| **M04** | Validación de importes inválidos | Intentar guardar cantidades `0`, `-10`, `12.345` o texto no numérico. | El formulario bloquea el guardado y muestra mensaje de validación. | **Aprobado** |
| **M05** | Selección de fecha en otro mes | Registrar gasto de `Transporte` por `30.00` en el mes anterior (`2026-11`). | No altera el balance de `2026-12` y aparece al navegar al mes anterior. | **Aprobado** |
| **M06** | Edición de movimiento existente | Tocar un movimiento en `Historial`, modificar su monto y guardar. | Actualiza el mismo registro sin duplicarlo y recalcula totales. | **Aprobado** |
| **M07** | Eliminación con confirmación | Pulsar el ícono de papelera en un movimiento y confirmar el diálogo. | Elimina el registro y actualiza inmediatamente los totales del mes. | **Aprobado** |
| **M08** | Filtros combinados en Historial | Filtrar por tipo (`gasto`), categoría y texto de búsqueda simultáneamente. | Muestra únicamente los registros que cumplen todos los criterios. | **Aprobado** |
| **M09** | Categorías personalizadas y validaciones | Añadir categoría nueva y probar nombres vacíos, duplicados o `"Todas"`. | Guarda la categoría válida y rechaza duplicados o nombres reservados. | **Aprobado** |
| **M10** | Persistencia tras cierre completo | Cerrar la app desde aplicaciones recientes del emulador y volver a abrirla. | Todos los movimientos, categorías y presupuestos permanecen intactos. | **Aprobado** |
| **M11** | Definición y seguimiento de presupuesto | Definir presupuesto de `600.00` con gastos de `575.00`. | Muestra Límite `$600.00`, Gastado `$575.00`, Disponible `$25.00` (`95.8%`). | **Aprobado** |
| **M12** | Alerta de exceso de presupuesto | Registrar un gasto adicional que supere el límite de `600.00`. | Cambia la etiqueta a `Exceso` y muestra el aviso de presupuesto superado. | **Aprobado** |
| **M13** | Eliminación de presupuesto | Pulsar `Quitar presupuesto` en la pestaña `Presupuesto`. | Restablece el estado sin límite definido para ese mes. | **Aprobado** |
| **M14** | Reportes y comparativa mensual | Revisar porcentajes por categoría y diferencia contra mes anterior. | Muestra Vivienda `78.3%`, Alimentación `14.8%`, Transporte `7.0%` y `+$545.00`. | **Aprobado** |