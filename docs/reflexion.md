# Reflexión técnica del desarrollo

## Decisiones de arquitectura y modelo de datos
Para evitar errores de precisión propios de la aritmética de punto flotante (`double`) al sumar o restar dinero, todos los importes se convierten y almacenan como enteros en centavos (`int`). Separar el dominio (`lib/domain.dart`) de la capa de almacenamiento (`lib/store.dart`) permitió probar los cálculos financieros y el filtrado mensual de forma aislada antes de construir la interfaz gráfica.

## Persistencia local con Hive
El uso de Hive con dos cajas independientes (`movements_v1` para registros y `settings_v1` para categorías y presupuestos indexados por `YYYY-MM`) simplificó el acceso sin conexión y permitió que la interfaz reaccionara automáticamente a cualquier cambio mediante `ListenableBuilder`, evitando recargas manuales entre pestañas.

## Dificultades resueltas y aprendizajes
Durante la configuración inicial del entorno en Windows y Android Studio fue necesario completar las herramientas de línea de comandos (`cmdline-tools`), aceptar las licencias del SDK y sincronizar la versión requerida del NDK para compilar en el emulador. En las pruebas automatizadas de widgets (`widget_test.dart`), se ajustó la sincronización de escritura en disco mediante `flush()` dentro de `runAsync` para evitar bloqueos de espera en el stream de Hive. El flujo incremental con pruebas automatizadas y control de versiones en Git facilitó detectar errores temprano y validar cada módulo antes de pasar al siguiente.