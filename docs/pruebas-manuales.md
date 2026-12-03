# Pruebas manuales — Mis finanzas

## 1. Información general

- **Autora:** Alanis K. Oliveras Pérez.
- **Curso:** COMP2850 – Mobile Computing.
- **Sección:** 202710.67609.
- **Periodo de pruebas:** noviembre y diciembre de 2026.
- **Objetivo:** verificar las funcionalidades, validaciones, cálculos financieros, persistencia e interfaz de la aplicación.

## 2. Entorno de pruebas

| Componente | Información |
|---|---|
| Equipo | MacBook Air Intel |
| Sistema operativo | macOS 15.8.3 |
| Editor | Visual Studio Code |
| Flutter | 3.50.1 |
| Dart | 3.14.0 |
| Hive | 2.2.3 |
| Hive Flutter | 1.1.0 |
| Plataforma probada | Flutter Web |
| Navegador | Google Chrome |
| Simulación web | Chrome DevTools |
| Pantallas emuladas | iPhone 16 (393 × 852) e iPhone SE (375 × 667) |
| Emulador Android | Small Phone, Android 14 (API 34) |
| Moneda | USD |

Todos los datos financieros utilizados son ficticios y tienen fines académicos.

## 3. Pruebas manuales

| ID | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| M01 | Abrir instalación vacía | Ceros y mensajes claros. | Totales en $0.00 y mensaje sin movimientos. | Aprobada |
| M02 | Registrar ingreso y gasto | Actualizar historial y resumen. | Movimientos y totales actualizados. | Aprobada |
| M03 | Introducir vacío, 0, -5, abc y 2.345 | Rechazar cantidades inválidas. | Valores incorrectos rechazados. | Aprobada |
| M04 | Editar un gasto | Actualizar importe sin duplicar. | Movimiento y totales actualizados. | Aprobada |
| M05 | Cancelar y confirmar eliminación | Conservar o eliminar según la acción. | Ambas operaciones correctas. | Aprobada |
| M06 | Filtrar por tipo, categoría y texto | Mostrar coincidencias del mes. | Filtros aplicados correctamente. | Aprobada |
| M07 | Añadir y duplicar categoría | Guardar la primera y rechazar duplicados. | Categoría creada y duplicado rechazado. | Aprobada |
| M08 | Definir y superar presupuesto | Calcular disponible, exceso y advertencia. | Cálculos y aviso correctos. | Aprobada |
| M09 | Cambiar mes y año | Mantener los periodos independientes. | Movimientos y presupuestos separados. | Aprobada |
| M10 | Cerrar proceso y volver a abrir | Conservar movimientos, categorías y presupuestos. | Datos recuperados en el mismo entorno web. | Aprobada en web |
| M11 | Activar modo avión y utilizar la aplicación | Consultar, crear, editar y eliminar. | Operaciones realizadas en modo Offline de Chrome. | Aprobada en simulación web |
| M12 | Ver reportes sin gastos | Mostrar estado vacío sin dividir entre cero. | Valores en cero y mensaje informativo. | Aprobada |
| M13 | Abrir teclado en teléfono pequeño | Permitir desplazarse hasta Guardar. | El emulador Android no completó su inicio por limitaciones del equipo. | No completada |
| M14 | Crear y editar con otra fecha | Mostrar el registro en el mes correspondiente. | Movimiento trasladado sin duplicados. | Aprobada |

## 4. Observaciones de las pruebas

### M09 — Presupuesto por mes y año

| Mes | Presupuesto | Gastos | Disponible | Utilizado |
|---|---:|---:|---:|---:|
| Noviembre 2026 | $600.00 | $150.00 | $450.00 | 25% |
| Diciembre 2026 | $300.00 | $30.00 | $270.00 | 10% |

Se comprobó que los presupuestos no se mezclan entre meses ni años.

### M10 — Persistencia local

Los movimientos, categorías y presupuestos se conservaron al cerrar y volver a ejecutar la aplicación en el mismo entorno web.

El almacenamiento puede variar cuando cambia el puerto de localhost o el perfil del navegador.

### M11 — Funcionamiento sin conexión

**Fecha:** 28 de noviembre de 2026.

Se utilizó el modo Offline de Chrome DevTools con la aplicación previamente abierta.

| Operación | Ingresos | Gastos | Balance |
|---|---:|---:|---:|
| Datos iniciales | $1500.00 | $100.00 | $1400.00 |
| Crear gasto | $1500.00 | $120.00 | $1380.00 |
| Editar gasto | $1500.00 | $135.00 | $1365.00 |
| Eliminar gasto | $1500.00 | $100.00 | $1400.00 |

Las operaciones se realizaron correctamente. No se verificó el modo avión ni el inicio sin conexión en un dispositivo móvil nativo.

### M13 — Teclado en teléfono pequeño

**Fecha:** 1 de diciembre de 2026.

**Objetivo:** comprobar que el formulario permita desplazarse hasta el botón Guardar con el teclado virtual abierto.

**Procedimiento realizado:**

1. Configurar Android Studio y crear un dispositivo virtual Small Phone.
2. Instalar Android 14 (API 34).
3. Intentar iniciar el emulador.
4. Ajustar su configuración de almacenamiento e intentar nuevamente.

**Dificultad encontrada:**

Debido a la antigüedad de mi MacBook Air Intel y al espacio de almacenamiento disponible insuficiente, tuve dificultades para ejecutar el emulador Android. Inicialmente, la pantalla permanecía sin mostrar la interfaz del sistema y el proceso terminó inesperadamente.

Después de ajustar la configuración, el emulador llegó a mostrar la pantalla de carga de Google, pero no completó su inicio durante el intento realizado.

**Resultado:** no fue posible ejecutar la aplicación dentro del emulador ni verificar el desplazamiento hasta Guardar con el teclado virtual abierto.

Se realizaron comprobaciones preliminares mediante la emulación de iPhone SE en Chrome DevTools, pero esta alternativa no permitió validar completamente el teclado virtual móvil.

**Estado:** no completada por limitaciones del entorno de pruebas. No se confirmó un fallo funcional de la aplicación.

**Evidencias:**

| Configuración del dispositivo | Error del emulador |
|:---:|:---:|
| <img src="capturas/pruebas-manuales-capturas%20de%20pantalla.png/M13-%20Android%20studio.png" width="350" alt="Configuración de Small Phone"> | <img src="capturas/pruebas-manuales-capturas%20de%20pantalla.png/M13-Emulador%20.png" width="350" alt="Error del emulador"> |

**Intento de inicio de Android:**

<img src="capturas/pruebas-manuales-capturas%20de%20pantalla.png/M13-Abrir%20teclado%20en%20telefono%20pequeno.png" width="500" alt="Pantalla de carga del emulador Android">

### M14 — Creación y edición con otra fecha

**Fecha:** 27 de noviembre de 2026.

Se registró un gasto de Mascotas por $50.00 con fecha del 5 de diciembre de 2026 y posteriormente se modificó al 15 de enero de 2027.

| Etapa | Mes | Gastos |
|---|---|---:|
| Antes de editar | Diciembre 2026 | $80.00 |
| Después de editar | Diciembre 2026 | $30.00 |
| Después de editar | Enero 2027 | $50.00 |

El movimiento apareció en el periodo correspondiente sin duplicarse.

## 5. Pruebas automatizadas

| Comando | Resultado |
|---|---|
| flutter pub get | Dependencias instaladas |
| dart format lib test | 8 archivos formateados |
| flutter analyze | No issues found! |
| flutter test | 6 pruebas aprobadas |
| flutter test test/domain_test.dart | 3 aprobadas |
| flutter test test/store_test.dart | 2 aprobadas |
| flutter test test/widget_test.dart | 1 aprobada |

## 6. Evidencias

- [Capturas de las pruebas manuales](capturas/pruebas-manuales-capturas%20de%20pantalla.png/)
- [Inicio](capturas/inicios.png/)
- [Edición de movimientos](capturas/edicion-movimiento.png/)
- [Eliminación de movimientos](capturas/eliminacion-movimiento.png/)
- [Presupuesto](capturas/presupuesto.png/)
- [Reportes](capturas/reportes.png/)
- [Flutter Analyze](capturas/flutter%20analyze.png)
- [Pruebas automatizadas](capturas/test.png/)

## 7. Resumen de resultados

| Concepto | Resultado |
|---|---:|
| Pruebas manuales planificadas | 14 |
| Pruebas manuales aprobadas | 13 |
| Pruebas no completadas | 1 |
| Fallos funcionales confirmados en la tabla | 0 |
| Porcentaje de aprobación | 92.86% |
| Pruebas automatizadas aprobadas | 6/6 |
| Problemas detectados por Flutter Analyze | 0 |

## 8. Limitaciones

- Las pruebas funcionales se realizaron en Flutter Web.
- No se completó la ejecución en Android por limitaciones del equipo.
- La prueba M13 requiere validación con un teclado virtual móvil.
- El funcionamiento sin conexión se verificó mediante simulación web.
- La persistencia web depende del origen y perfil del navegador.
- Se observó un desbordamiento RenderFlex durante el desarrollo, el cual fue objeto de revisión.

## 9. Conclusión

Las pruebas permitieron verificar las funcionalidades principales, las validaciones, los cálculos financieros y la persistencia local mediante Hive.

Se aprobaron 13 de las 14 pruebas manuales y las seis pruebas automatizadas. La prueba M13 no pudo completarse debido a las limitaciones del equipo utilizado para ejecutar el emulador Android.

## 10. Referencia

Tutorial de finanzas personales con Flutter y Hive, proporcionado por el profesor del curso COMP2850 – Mobile Computing. Lección 7: pruebas, depuración y verificación de la aplicación.

