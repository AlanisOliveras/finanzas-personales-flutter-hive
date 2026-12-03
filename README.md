# Mis finanzas — Flutter y Hive

## 1. Información general

- **Autora:** Alanis K. Oliveras Pérez.
- **Curso:** COMP2850 – Mobile Computing.
- **Sección:** 202710.67609.
- **Versión:** 1.0.0+1.
- **Año:** 2026.

Mis finanzas es una aplicación de finanzas personales desarrollada con Flutter, Dart y Hive. Permite registrar ingresos y gastos, administrar presupuestos mensuales y consultar reportes financieros.

Los datos se almacenan localmente, sin necesidad de cuentas de usuario, servidores externos ni conexiones bancarias.

## 2. Funcionalidades y reglas de negocio

| Pantalla | Funcionalidades |
|---|---|
| Inicio | Ingresos, gastos, balance y últimos cinco movimientos. |
| Historial | Búsqueda, filtros, edición y eliminación de movimientos. |
| Nuevo y editar movimiento | Registro, validación de cantidades, categoría, fecha y descripción opcional. |
| Presupuesto | Presupuesto mensual, disponible, porcentaje utilizado y aviso de exceso. |
| Reportes | Gastos por categoría, gráficas y comparación mensual. |

### Reglas de negocio

- Moneda: dólar estadounidense (USD).
- Cantidades positivas con un máximo de dos decimales.
- Se acepta coma o punto decimal, sin separadores de miles.
- Los importes se almacenan como números enteros en centavos.
- El tipo de movimiento determina si es ingreso o gasto.
- El presupuesto considera únicamente los gastos.
- Superar el presupuesto genera una advertencia sin impedir el registro.
- El selector de mes y año afecta las cuatro secciones principales.
- Los filtros se aplican únicamente al historial.
- Se permiten categorías personalizadas sin duplicados.
- El nombre "Todas" está reservado para los filtros.
- No se permite renombrar ni eliminar categorías.
- La eliminación de movimientos requiere confirmación.
- La edición conserva el identificador original.
- Los movimientos y presupuestos se organizan por mes y año.
- Se muestran mensajes informativos cuando no existen datos.

### Cálculos financieros

| Concepto | Fórmula |
|---|---|
| Balance | Ingresos - Gastos |
| Disponible | Presupuesto - Gastos |
| Porcentaje utilizado | (Gastos / Presupuesto) × 100 |
| Porcentaje por categoría | (Gastos de la categoría / Total de gastos) × 100 |
| Diferencia mensual | Diferencia absoluta entre los gastos del mes actual y anterior |

Se evita la división entre cero.

### Bocetos de la aplicación

Los bocetos establecen el diseño preliminar, las funcionalidades y la navegación de las cinco pantallas.

| Inicio | Nuevo y editar movimiento |
|:---:|:---:|
| <img src="docs/capturas/bocetos/Inicio.jpg" width="230" alt="Boceto de Inicio"> | <img src="docs/capturas/bocetos/Nuevo%3AEditar%20movimiento.jpg" width="230" alt="Boceto del formulario"> |

| Presupuesto | Reportes |
|:---:|:---:|
| <img src="docs/capturas/bocetos/Presupuesto.jpg" width="230" alt="Boceto de Presupuesto"> | <img src="docs/capturas/bocetos/Reportes.jpg" width="230" alt="Boceto de Reportes"> |

El boceto de Historial aparece como la segunda pantalla del diagrama de flujo.

### Flujo de pantallas

![Diagrama de flujo](docs/capturas/bocetos/Flujo%20de%20pantalla.jpg)

Inicio → Historial → Nuevo movimiento → Presupuesto → Reportes.

La aplicación implementada permite acceder directamente a las cuatro secciones principales mediante la barra de navegación.

### Historias de usuario

| ID | Historia |
|---|---|
| HU01 | Como usuario, quiero consultar mis ingresos, gastos y balance para conocer mi situación financiera. |
| HU02 | Como usuario, quiero buscar, filtrar, editar y eliminar movimientos para organizar mis registros. |
| HU03 | Como usuario, quiero registrar ingresos y gastos para controlar mis movimientos financieros. |
| HU04 | Como usuario, quiero establecer un presupuesto mensual para controlar mis gastos. |
| HU05 | Como usuario, quiero visualizar reportes y comparar meses para conocer mis hábitos de consumo. |

- [Bocetos y criterios de aceptación](docs/bocetos.md)

Los valores de los bocetos son ilustrativos. La aplicación calcula automáticamente los resultados financieros.

## 3. Tecnologías y entorno de desarrollo

| Componente | Información |
|---|---|
| Flutter | 3.50.1 |
| Dart | 3.14.0 |
| Hive | 2.2.3 |
| Hive Flutter | 1.1.0 |
| Equipo | MacBook Air Intel |
| Sistema operativo | macOS 15.8.3 |
| Editor | Visual Studio Code |
| Plataforma probada | Flutter Web |
| Navegador | Google Chrome |
| Modo | Debug |
| Emulación web | iPhone 16 (393 × 852) |
| Emulación web | iPhone SE (375 × 667) |
| Emulador Android | Small Phone, Android 14 (API 34), inicio no completado |

### Dependencias

| Dependencia | Versión |
|---|---|
| hive | 2.2.3 |
| hive_flutter | 1.1.0 |
| material_ui | ^1.11.1 |
| cupertino_icons | ^1.0.8 |
| flutter_lints | ^6.0.0 |

Las dependencias se encuentran en `pubspec.yaml` y `pubspec.lock`.

- [Configuración del entorno](docs/entorno.md)

## 4. Instalación y ejecución

### Requisitos

Flutter, Dart, Git y Google Chrome o un dispositivo móvil compatible. Para ejecución móvil se requiere Android SDK o Xcode, según la plataforma.

### Desde un clon limpio

```bash
git clone https://github.com/AlanisOliveras/finanzas-personales-flutter-hive.git
cd finanzas-personales-flutter-hive
flutter pub get
flutter devices
flutter run
```

### Ejecutar en Chrome

```bash
flutter run -d chrome
```

Para mantener un puerto fijo:

```bash
flutter run -d chrome --web-port=8080
```

Se recomienda conservar el mismo origen y perfil del navegador para recuperar los datos almacenados.

### Ejecutar en Android

Con un emulador previamente configurado e iniciado:

```bash
flutter devices
flutter run
```

Seleccionar el dispositivo Android correspondiente.

La aplicación no requiere servidores ni bases de datos externas.


## 5. Estructura y almacenamiento

```text
finanzas_personales/
├── lib/
│   ├── main.dart
│   ├── domain.dart
│   ├── store.dart
│   ├── home.dart
│   └── movement_form.dart
├── test/
│   ├── domain_test.dart
│   ├── store_test.dart
│   └── widget_test.dart
├── docs/
│   ├── entorno.md
│   ├── bocetos.md
│   ├── pruebas-manuales.md
│   ├── reflexion.md
│   └── capturas/
│       ├── bocetos/
│       └── pruebas-manuales-capturas de pantalla.png/
├── android/
├── ios/
├── web/
├── pubspec.yaml
├── pubspec.lock
├── .gitignore
└── README.md
```

### Archivos principales

| Archivo | Responsabilidad |
|---|---|
| main.dart | Inicialización de Flutter y Hive. |
| domain.dart | Modelos, validaciones y cálculos financieros. |
| store.dart | Gestión y persistencia mediante FinanceStore. |
| home.dart | Pantallas principales y navegación. |
| movement_form.dart | Creación y edición de movimientos. |
| test/ | Pruebas automatizadas. |
| docs/ | Documentación y evidencias. |

### Arquitectura

Interfaz → FinanceStore → Hive → Notificación de cambios → Actualización de la interfaz.

### Cajas de Hive

| Caja | Contenido |
|---|---|
| movements_v1 | Movimientos financieros almacenados como mapas con claves enteras autogeneradas. |
| settings_v1 | Categorías y presupuestos mensuales. |

Cada movimiento contiene identificador, tipo, cantidad en centavos, categoría, fecha y descripción opcional.

La caja `settings_v1` utiliza la clave `categories` para las categorías y `budget:AAAA-MM` para los presupuestos.

### Operaciones de almacenamiento

| Método | Función |
|---|---|
| add() | Crear movimientos. |
| get() | Recuperar información. |
| put() | Actualizar movimientos y configuraciones. |
| delete() | Eliminar movimientos. |

La edición utiliza `put()` para conservar el identificador y evitar duplicaciones.

## 6. Pruebas y resultados

### Comandos ejecutados

```bash
flutter pub get
dart format lib test
flutter analyze
flutter test
```

### Resultados automatizados

| Comando | Resultado |
|---|---|
| flutter pub get | Dependencias instaladas correctamente. |
| dart format lib test | 8 archivos formateados. |
| flutter analyze | No issues found! |
| flutter test | All tests passed! |

| Archivo | Pruebas aprobadas |
|---|---:|
| domain_test.dart | 3 |
| store_test.dart | 2 |
| widget_test.dart | 1 |
| **Total** | **6/6** |

### Pruebas manuales

| ID | Prueba | Estado |
|---|---|---|
| M01 | Instalación vacía | Aprobada |
| M02 | Registrar ingreso y gasto | Aprobada |
| M03 | Validación de cantidades | Aprobada |
| M04 | Editar gasto sin duplicar | Aprobada |
| M05 | Cancelar y confirmar eliminación | Aprobada |
| M06 | Filtros combinados | Aprobada |
| M07 | Categorías personalizadas | Aprobada |
| M08 | Definir y superar presupuesto | Aprobada |
| M09 | Cambiar mes y año | Aprobada |
| M10 | Persistencia al cerrar y reabrir | Aprobada en web |
| M11 | Funcionamiento sin conexión | Aprobada en simulación web |
| M12 | Reportes sin gastos | Aprobada |
| M13 | Teclado en teléfono pequeño | No completada |
| M14 | Crear y editar con otra fecha | Aprobada |

### Resumen

| Concepto | Resultado |
|---|---:|
| Pruebas manuales aprobadas | 13/14 |
| Pruebas no completadas | 1 |
| Porcentaje de aprobación | 92.86% |
| Pruebas automatizadas aprobadas | 6/6 |
| Problemas detectados por Flutter Analyze | 0 |

### Observaciones

- **M10:** la persistencia se verificó en el mismo entorno web. Cambiar el origen o perfil del navegador puede generar un almacenamiento diferente.
- **M11:** se utilizó el modo Offline de Chrome DevTools con la aplicación previamente abierta. No equivale a una prueba nativa en modo avión.
- **M13:** se configuró un emulador Small Phone con Android 14. Debido a la antigüedad de mi MacBook Air Intel y al espacio de almacenamiento disponible insuficiente, el emulador presentó dificultades de inicio y terminó inesperadamente. Después de ajustar su configuración, llegó a la pantalla de carga de Google, pero no completó el inicio. Por esta razón, no fue posible verificar el desplazamiento hasta Guardar con el teclado virtual abierto.

La prueba M13 no se considera un fallo funcional confirmado de la aplicación, sino una limitación del entorno de pruebas.

- [Registro de pruebas manuales](docs/pruebas-manuales.md)

## 7. Capturas de pantalla y evidencias

### Entorno y funcionamiento

| Evidencia | Enlace |
|---|---|
| Flutter y Dart | [Ver captura](docs/capturas/flutter-version.png) |
| Flutter Doctor | [Ver captura](docs/capturas/flutter-doctor.png) |
| Dispositivos | [Ver captura](docs/capturas/flutter-devices.png) |
| Dependencias | [Ver captura](docs/capturas/flutter%20pub%20get.png) |
| Ejecución en Chrome | [Ver captura](docs/capturas/Corre%20la%20aplicacion%20en%20chrome.png) |
| Inicio | [Ver capturas](docs/capturas/inicios.png/) |
| Edición | [Ver capturas](docs/capturas/edicion-movimiento.png/) |
| Eliminación | [Ver capturas](docs/capturas/eliminacion-movimiento.png/) |
| Presupuesto | [Ver capturas](docs/capturas/presupuesto.png/) |
| Reportes | [Ver capturas](docs/capturas/reportes.png/) |
| Flutter Analyze | [Ver captura](docs/capturas/flutter%20analyze.png) |
| Pruebas automatizadas | [Ver capturas](docs/capturas/test.png/) |
| Pruebas manuales | [Ver capturas](docs/capturas/pruebas-manuales-capturas%20de%20pantalla.png/) |

### Evidencias de M13

| Configuración de Small Phone | Error de inicio |
|:---:|:---:|
| <img src="docs/capturas/pruebas-manuales-capturas%20de%20pantalla.png/M13-%20Android%20studio.png" width="350" alt="Configuración de Small Phone"> | <img src="docs/capturas/pruebas-manuales-capturas%20de%20pantalla.png/M13-Emulador%20.png" width="350" alt="Error del emulador"> |

**Intento de inicio del emulador:**

<img src="docs/capturas/pruebas-manuales-capturas%20de%20pantalla.png/M13-Abrir%20teclado%20en%20telefono%20pequeno.png" width="500" alt="Pantalla de carga de Android">

Las capturas documentan el intento de ejecución y las dificultades del emulador, no la aprobación de M13.

Todos los datos financieros utilizados son ficticios.

## 8. Limitaciones y mejoras futuras

### Limitaciones

- Solo admite USD.
- Almacenamiento exclusivamente local.
- Sin autenticación, sincronización, respaldo automático ni cifrado configurado.
- No permite renombrar ni eliminar categorías.
- Sin integración bancaria.
- Pruebas funcionales realizadas en Flutter Web.
- Persistencia web dependiente del origen y perfil del navegador.
- M13 no completada por limitaciones del equipo.
- Funcionamiento nativo en Android e iOS sin validar.

### Mejoras futuras

- Exportación, importación y respaldo de movimientos.
- Autenticación, cifrado y sincronización.
- Compatibilidad con múltiples monedas y cuentas.
- Movimientos recurrentes.
- Administración avanzada de categorías.
- Mejoras de accesibilidad y diseño adaptable.
- Ampliación de pruebas en dispositivos móviles.

### Privacidad y control de versiones

El repositorio conserva el código fuente, plataformas, pruebas, documentación, `pubspec.yaml`, `pubspec.lock` y `.gitignore`.

No se deben publicar credenciales, información financiera real, bases de datos locales, archivos temporales ni las carpetas `.dart_tool/` y `build/`.

## 9. Documentación, créditos y fuentes

### Documentación académica

- [Entorno de desarrollo](docs/entorno.md)
- [Bocetos e historias de usuario](docs/bocetos.md)
- [Pruebas manuales](docs/pruebas-manuales.md)
- [Reflexión individual](docs/reflexion.md)

### Créditos

Proyecto desarrollado por Alanis K. Oliveras Pérez para el curso COMP2850 – Mobile Computing.

Se utilizó el tutorial de finanzas personales con Flutter y Hive proporcionado por el profesor, incluyendo el código de referencia de sus anexos.

ChatGPT se utilizó como herramienta de apoyo para comprender instrucciones, aclarar conceptos, orientar la depuración y organizar la documentación.

### Fuentes consultadas

- [Flutter](https://docs.flutter.dev/)
- [Dart](https://dart.dev/)
- [Hive](https://pub.dev/packages/hive)
- [Hive Flutter](https://pub.dev/packages/hive_flutter)
- [Git](https://git-scm.com/doc)
- [GitHub](https://docs.github.com/)
- [Chrome DevTools](https://developer.chrome.com/docs/devtools/)



## 10. Video demostrativo y entrega

El video presenta el funcionamiento de la aplicación, sus principales funcionalidades, el almacenamiento local con Hive, las pruebas realizadas y las limitaciones del proyecto.

| Elemento | Información |
|---|---|
| Repositorio | [GitHub](https://github.com/AlanisOliveras/finanzas-personales-flutter-hive) |
| Video demostrativo | [Ver video del proyecto en blacboard ya que no se pudo subir en youtube] |
| Duración | COLOCAR_DURACION_REAL |
| Plataforma demostrada | Flutter Web — Google Chrome |


## Conclusión

Mis finanzas integra los conocimientos adquiridos durante el curso mediante una aplicación de administración financiera con Flutter, Dart y Hive.

El proyecto incorpora validaciones, cálculos financieros, almacenamiento local, separación de responsabilidades y pruebas de software.

---

**Mis finanzas — Flutter y Hive**

Alanis K. Oliveras Pérez

COMP2850 – Mobile Computing | Sección 202710.67609 | 2026

