# Mis finanzas (`finanzas_personales`)

Aplicación móvil multiplataforma desarrollada en Flutter y Dart para el registro y control de finanzas personales sin conexión a internet, con persistencia local mediante Hive.

## Requisitos y ejecución

1. **Requisitos previos:**
   - Flutter SDK 3.50.1 (Dart 3.14.0).
   - Android SDK / Emulador Android o dispositivo físico configurado.

2. **Clonar e instalar dependencias:**
   ```bash
   git clone https://github.com/yan-coder14/finanzas_personales.git 
   cd finanzas_personales
   flutter pub get
   ```

3. **Ejecutar pruebas automatizadas:**
   ```bash
   flutter test
   ```

4. **Ejecutar la aplicación:**
   ```bash
   flutter run
   ```

## Estructura del código

- `lib/domain.dart`: Entidad `Movement`, conversión exacta de moneda en centavos (`parseCents`, `money`), filtros mensuales y agrupación de gastos por categoría.
- `lib/store.dart`: Repositorio `FinanceStore` sobre las cajas de Hive (`movements_v1` y `settings_v1`) para operaciones CRUD, categorías personalizadas y presupuestos mensuales.
- `lib/movement_form.dart`: Formulario de creación y edición de movimientos con validación de importes y selección de fecha.
- `lib/home.dart`: Navegación principal con cuatro vistas (**Inicio**, **Historial**, **Presupuesto** y **Reportes**) reactivas mediante `ListenableBuilder`.
- `lib/main.dart`: Punto de entrada, inicialización de Hive y manejo de errores de apertura.
- `test/`: Suite de pruebas unitarias (`domain_test.dart`), de persistencia (`store_test.dart`) y de interfaz (`widget_test.dart`).

## Evidencia visual

| Vista | Captura |
| :--- | :--- |
| Inicio y balance mensual | ![Inicio](docs/capturas/inicio.png) |
| Formulario de movimiento | ![Formulario](docs/capturas/formulario.png) |
| Historial y filtros | ![Historial](docs/capturas/historial.png) |
| Control de presupuesto | ![Presupuesto](docs/capturas/presupuesto.png) |
| Reportes y comparativa mensual | ![Reportes](docs/capturas/reportes.png) |

## Documentación adicional

- [Entorno de desarrollo](docs/entorno.md)
- [Pruebas manuales (M01–M14)](docs/pruebas-manuales.md)
- [Reflexión técnica](docs/reflexion.md)

## Video de demostración

[Ver video demostrativo en YouTube](https://youtu.be/RBccDQ1GDF4)
