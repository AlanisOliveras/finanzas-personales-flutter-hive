
# Bocetos e historias de usuario — Mis finanzas

## Información del estudiante

- **Autora:** Alanis K. Oliveras Pérez.
- **Curso:** COMP2850 – Mobile Computing.
- **Sección:** 202710.67609.
- **Proyecto:** Mis finanzas — Flutter y Hive.

## 1. Objetivo de los bocetos

Los bocetos de Mis finanzas representan la planificación visual de una aplicación móvil destinada a la administración de las finanzas personales.

Su propósito es establecer la distribución de los elementos de cada pantalla, identificar las funcionalidades principales y organizar la navegación de la aplicación.

El diseño busca proporcionar una interfaz sencilla, organizada e intuitiva que permita al usuario registrar ingresos y gastos, consultar su balance, establecer presupuestos y analizar sus movimientos financieros.

## 2. Diseño visual

Para el diseño de los bocetos se utilizaron diferentes colores, iconos y elementos gráficos con el propósito de facilitar la identificación de las funcionalidades de la aplicación.

### Colores utilizados

- **Verde:** utilizado en el nombre de la aplicación Mis finanzas.
- **Rosa:** utilizado en botones principales, selección de categorías y barras de progreso.
- **Amarillo:** utilizado en las opciones de ingresos y gastos y como fondo de las barras de progreso.
- **Turquesa:** utilizado en el botón para regresar a la pantalla anterior.
- **Gris:** utilizado en los campos de información, cantidades y textos.
- **Blanco:** utilizado como fondo principal de las pantallas.
- **Negro:** utilizado en los iconos de navegación y otros elementos gráficos.

### Iconos utilizados

| Icono | Función |
|---|---|
| Casa | Acceder a la pantalla de Inicio. |
| Reloj | Acceder al Historial de movimientos. |
| Bolsa de dinero | Acceder al Presupuesto mensual. |
| Documento | Acceder a los Reportes financieros. |
| Calendario | Seleccionar o representar una fecha o periodo. |
| Signo de suma | Añadir un nuevo movimiento. |
| Lápiz | Editar un movimiento existente. |
| Papelera | Eliminar un movimiento. |
| Lupa | Buscar movimientos financieros. |
| Flecha hacia atrás | Regresar a la pantalla anterior. |

## 3. Bocetos de las pantallas

### Boceto 1 — Inicio

![Boceto de la pantalla de Inicio](capturas/bocetos/Inicio.jpg)

**Objetivo:**

Presentar un resumen de la situación financiera del usuario durante el periodo seleccionado.

**Descripción del diseño:**

La pantalla de Inicio presenta el nombre de la aplicación en color verde, un icono de calendario, los totales financieros y una sección de movimientos recientes.

Las cantidades se presentan dentro de recuadros grises para facilitar su identificación.

En la parte inferior se encuentra la barra de navegación que permite acceder a las cuatro secciones principales de la aplicación.

**Elementos principales:**

- Nombre de la aplicación Mis finanzas.
- Icono de calendario.
- Total de ingresos.
- Total de gastos.
- Balance mensual.
- Sección de movimientos recientes.
- Botón para añadir un movimiento.
- Barra de navegación inferior.

**Datos ilustrativos del boceto:**

| Concepto | Cantidad |
|---|---:|
| Ingresos | $1500.00 |
| Gastos | $575.00 |
| Balance | $925.00 |

Como ejemplos de movimientos recientes se presentan un ingreso de Salario por $1500.00 y un gasto de Alimentación por $85.00.

**Funcionamiento esperado:**

El usuario puede consultar su situación financiera, visualizar los movimientos recientes y acceder al formulario para registrar un nuevo ingreso o gasto.

### Boceto 2 — Historial

![Boceto de la pantalla de Historial](capturas/bocetos/Historial.jpg)

**Objetivo:**

Permitir al usuario consultar, buscar y administrar sus movimientos financieros.

**Descripción del diseño:**

Según el diagrama general de flujo, la pantalla de Historial presenta un calendario en la parte superior, seguido de un campo de búsqueda y opciones para filtrar los movimientos por ingresos, gastos y categorías.

Los movimientos se representan mediante recuadros grises acompañados de iconos de edición y eliminación.

Los botones de ingresos y gastos se presentan en amarillo, mientras que el selector de categoría se presenta en rosa.

**Elementos principales:**

- Icono de calendario.
- Campo de búsqueda con icono de lupa.
- Filtro de ingresos.
- Filtro de gastos.
- Selector de categoría.
- Lista de movimientos.
- Icono de lápiz para editar.
- Icono de papelera para eliminar.
- Barra de navegación inferior.

**Datos ilustrativos del boceto:**

- Vivienda.
- Transporte.
- Alimentación.

**Funcionamiento esperado:**

El usuario puede consultar los movimientos registrados, realizar búsquedas, aplicar filtros, editar información existente y eliminar movimientos.

La eliminación de un movimiento requiere confirmación para evitar que se borren registros accidentalmente.

### Boceto 3 — Nuevo movimiento y edición

![Boceto del formulario de movimientos](capturas/bocetos/Nuevo%3AEditar%20movimiento.jpg)

**Objetivo:**

Permitir al usuario registrar nuevos ingresos y gastos, así como modificar movimientos existentes.

**Descripción del diseño:**

La pantalla presenta un formulario titulado Nuevos movimientos.

En la parte superior se encuentra un botón turquesa con una flecha que permite regresar a la pantalla anterior.

Las opciones de ingresos y gastos se presentan en amarillo. Los campos de información se representan mediante recuadros grises.

En la parte inferior se encuentra el botón Guardar en color rosa.

**Elementos principales:**

- Botón para regresar.
- Título del formulario.
- Selector del tipo de movimiento.
- Campo de cantidad en dólares estadounidenses.
- Selector de categoría.
- Selector de fecha mediante un calendario.
- Campo de descripción.
- Botón Guardar.

**Datos ilustrativos del boceto:**

| Campo | Valor |
|---|---|
| Tipo de movimiento | Gasto |
| Cantidad | $80.00 |
| Categoría | Alimentación |
| Fecha | 14 de junio |
| Descripción | Supermercado |

**Funcionamiento esperado:**

El usuario selecciona el tipo de movimiento, introduce la cantidad, selecciona una categoría y establece la fecha correspondiente.

También puede añadir una descripción opcional para identificar el propósito del movimiento.

Antes de guardar, la aplicación valida los datos introducidos.

El mismo formulario se utiliza para editar movimientos existentes, conservando su identificador original para evitar duplicaciones.

### Boceto 4 — Presupuesto mensual

![Boceto de la pantalla de Presupuesto](capturas/bocetos/Presupuesto.jpg)

**Objetivo:**

Facilitar el establecimiento y seguimiento de un presupuesto mensual.

**Descripción del diseño:**

La pantalla presenta un calendario en la parte superior, seguido de la información correspondiente al presupuesto mensual.

Los campos de presupuesto, cantidad gastada y cantidad disponible se presentan mediante recuadros grises.

En la parte inferior se incluye una barra de progreso de color rosa y amarillo que representa visualmente el uso del presupuesto.

**Elementos principales:**

- Icono de calendario.
- Presupuesto mensual.
- Campo para definir el presupuesto.
- Cantidad gastada.
- Cantidad disponible.
- Porcentaje de progreso.
- Barra de progreso.
- Barra de navegación inferior.

**Datos ilustrativos del boceto:**

| Concepto | Cantidad |
|---|---:|
| Presupuesto mensual | $600.00 |
| Cantidad gastada | $575.00 |
| Cantidad disponible | $25.00 |

**Funcionamiento esperado:**

El usuario puede establecer un presupuesto mensual y consultar cuánto dinero ha gastado y cuánto tiene disponible.

La aplicación calcula automáticamente el porcentaje utilizado y muestra una advertencia cuando los gastos superan el presupuesto establecido.

**Observación del diseño:**

El boceto presenta un progreso ilustrativo del 70%. Sin embargo, el porcentaje correcto para las cantidades utilizadas es:

(575 / 600) × 100 = 95.83%

En la implementación de la aplicación, este porcentaje se calcula automáticamente utilizando los datos almacenados.

### Boceto 5 — Reportes financieros

![Boceto de la pantalla de Reportes](capturas/bocetos/Reportes.jpg)

**Objetivo:**

Representar visualmente la distribución de los gastos y facilitar la comparación financiera entre meses.

**Descripción del diseño:**

La pantalla presenta un calendario en la parte superior y una serie de barras horizontales de color rosa y amarillo que representan los gastos por categoría.

Cada categoría incluye una cantidad y un porcentaje ilustrativo.

En la parte inferior se presenta una tabla de comparación mensual con un encabezado de color rosa.

**Elementos principales:**

- Icono de calendario.
- Categorías de gastos.
- Cantidad gastada por categoría.
- Porcentaje correspondiente a cada categoría.
- Gráficas de barras horizontales.
- Tabla de comparación mensual.
- Total de gastos del mes actual.
- Total de gastos del mes anterior.
- Diferencia entre ambos meses.
- Barra de navegación inferior.

**Categorías representadas en el boceto:**

- Vivienda.
- Alimentación.
- Transporte.

**Datos ilustrativos de la comparación mensual:**

| Mes actual | Mes anterior | Diferencia |
|---:|---:|---:|
| $575.00 | $30.00 | $545.00 |

**Funcionamiento esperado:**

El usuario puede identificar las categorías en las que realiza mayores gastos y comparar sus gastos con los del mes anterior.

La aplicación calcula automáticamente los porcentajes de cada categoría utilizando los gastos registrados.

Cuando no existen gastos, se presenta un mensaje informativo y se evita realizar divisiones entre cero.

**Observación del diseño:**

Las cantidades y los porcentajes de las barras del boceto son ilustrativos y no representan una distribución financiera calculada. En la aplicación desarrollada, estos valores se obtienen mediante los cálculos correspondientes a los movimientos registrados.

## 4. Flujo de pantallas

![Diagrama general del flujo de pantallas](capturas/bocetos/Flujo de pantalla.jpg)

El diagrama representa la organización general de las cinco pantallas diseñadas para la aplicación Mis finanzas.

Las pantallas se presentan en el siguiente orden:

1. Inicio.
2. Historial.
3. Nuevo movimiento y edición.
4. Presupuesto.
5. Reportes.

Las flechas del diagrama representan la relación entre las pantallas durante la planificación del diseño.

La aplicación utiliza una barra de navegación inferior que permite acceder directamente a las cuatro secciones principales, sin necesidad de seguir obligatoriamente un orden lineal.

### Navegación esperada

- Desde Inicio, el usuario puede consultar su resumen financiero y acceder al formulario de nuevo movimiento.
- Desde Historial, puede buscar, filtrar, editar y eliminar movimientos.
- Desde el formulario, puede guardar un movimiento y regresar a la pantalla anterior.
- Desde Presupuesto, puede establecer y consultar su presupuesto mensual.
- Desde Reportes, puede visualizar la distribución de sus gastos y la comparación mensual.

El formulario de movimientos funciona como una pantalla adicional a la que se accede cuando se desea crear o editar un registro.

## 5. Historias de usuario

Las historias de usuario describen las necesidades que busca satisfacer la aplicación desde la perspectiva de la persona que la utiliza.

### HU01 — Consultar el resumen financiero

**Como** usuario de la aplicación,

**quiero** visualizar mis ingresos, gastos y balance mensual,

**para** conocer mi situación financiera de manera rápida y organizada.

**Criterios de aceptación:**

- Mostrar los ingresos del mes seleccionado.
- Mostrar los gastos del mes seleccionado.
- Calcular el balance restando los gastos de los ingresos.
- Mostrar los movimientos recientes.
- Actualizar los totales cuando se registra, edita o elimina un movimiento.
- Mostrar los totales en cero cuando no existen movimientos.

### HU02 — Consultar y administrar movimientos

**Como** usuario de la aplicación,

**quiero** consultar, buscar, filtrar, editar y eliminar mis movimientos financieros,

**para** mantener mis registros organizados y actualizados.

**Criterios de aceptación:**

- Mostrar los movimientos del mes y año seleccionados.
- Permitir búsquedas por texto.
- Permitir filtros por tipo y categoría.
- Permitir la edición de movimientos existentes.
- Evitar la creación de duplicados al editar.
- Solicitar confirmación antes de eliminar un movimiento.

### HU03 — Registrar ingresos y gastos

**Como** usuario de la aplicación,

**quiero** registrar mis ingresos y gastos indicando su cantidad, categoría y fecha,

**para** mantener un control de mis movimientos financieros.

**Criterios de aceptación:**

- Permitir seleccionar entre ingreso y gasto.
- Aceptar únicamente cantidades positivas con un máximo de dos decimales.
- Permitir seleccionar una categoría.
- Permitir añadir categorías personalizadas sin duplicados.
- Permitir seleccionar una fecha.
- Permitir añadir una descripción opcional.
- Validar los datos antes de guardar.
- Almacenar los movimientos localmente mediante Hive.

### HU04 — Establecer un presupuesto mensual

**Como** usuario de la aplicación,

**quiero** establecer un presupuesto mensual y visualizar cuánto dinero he utilizado,

**para** controlar mis gastos y evitar superar el límite establecido.

**Criterios de aceptación:**

- Permitir establecer un presupuesto por mes y año.
- Considerar únicamente los gastos en el cálculo del presupuesto.
- Mostrar la cantidad gastada.
- Mostrar la cantidad disponible o el exceso.
- Calcular el porcentaje utilizado.
- Representar el progreso mediante una barra.
- Mostrar una advertencia cuando los gastos superen el presupuesto.
- Almacenar los presupuestos de manera independiente para cada mes y año.

### HU05 — Visualizar reportes financieros

**Como** usuario de la aplicación,

**quiero** visualizar mis gastos por categoría y compararlos con los del mes anterior,

**para** identificar mis hábitos de consumo y mejorar la administración de mis finanzas personales.

**Criterios de aceptación:**

- Mostrar los gastos agrupados por categoría.
- Calcular el porcentaje correspondiente a cada categoría.
- Representar los gastos mediante gráficas de barras.
- Mostrar los gastos del mes seleccionado.
- Mostrar los gastos del mes anterior.
- Calcular la diferencia entre ambos meses.
- Mostrar un mensaje informativo cuando no existen gastos.
- Evitar divisiones entre cero.

## 6. Relación entre bocetos e historias de usuario

| Boceto | Pantalla | Historia de usuario |
|---|---|---|
| 1 | Inicio | HU01 — Consultar el resumen financiero |
| 2 | Historial | HU02 — Consultar y administrar movimientos |
| 3 | Nuevo movimiento y edición | HU03 — Registrar ingresos y gastos |
| 4 | Presupuesto mensual | HU04 — Establecer un presupuesto mensual |
| 5 | Reportes financieros | HU05 — Visualizar reportes financieros |

## 7. Consideraciones de diseño

Durante la planificación de la aplicación se consideraron los siguientes aspectos:

- Mantener una interfaz sencilla y organizada.
- Utilizar colores que permitan distinguir los elementos interactivos.
- Utilizar iconos que faciliten la identificación de las funcionalidades.
- Mantener una navegación consistente entre las pantallas.
- Presentar la información financiera de manera clara.
- Facilitar el registro y la edición de movimientos.
- Mostrar mensajes de validación cuando los datos sean incorrectos.
- Solicitar confirmación antes de eliminar información.
- Facilitar la consulta de presupuestos y reportes financieros.
- Permitir el uso de la aplicación en diferentes tamaños de pantalla.
- Almacenar los datos localmente mediante Hive.

Los bocetos representan una propuesta visual preliminar. La apariencia de la aplicación implementada puede presentar diferencias debido a los componentes utilizados en Flutter y a los ajustes realizados durante el desarrollo.

## 8. Ubicación de las evidencias

Las imágenes de los bocetos se encuentran almacenadas dentro de la carpeta `docs/capturas/bocetos/`.

| Archivo | Descripción |
|---|---|
| [Inicio.jpg](capturas/bocetos/Inicio.jpg) | Boceto de la pantalla principal. |
| [Historial.jpg](capturas/bocetos/Historial.jpg) | Archivo correspondiente al boceto de Historial, pendiente de comprobar su contenido. |
| [Nuevo:Editar movimiento.jpg](capturas/bocetos/Nuevo%3AEditar%20movimiento.jpg) | Boceto del formulario de movimientos. |
| [Presupuesto.jpg](capturas/bocetos/Presupuesto.jpg) | Boceto del presupuesto mensual. |
| [Reportes.jpg](capturas/bocetos/Reportes.jpg) | Boceto de los reportes financieros. |
| [Flujo de Pantalla.jpg](capturas/bocetos/Flujo de pantalla.jpg) | Diagrama general del flujo de pantallas. |

## 9. Conclusión

La elaboración de los bocetos permitió organizar las ideas principales de la aplicación Mis finanzas y establecer una guía visual para el desarrollo de sus funcionalidades.

Mediante el diseño de las cinco pantallas y el diagrama de flujo, se definió la distribución de la información, los elementos interactivos y la navegación de la aplicación.

Las historias de usuario permitieron identificar las necesidades principales relacionadas con el registro de movimientos, la consulta del historial, el control del presupuesto y el análisis de los gastos.

Esta planificación sirvió como referencia para la implementación de la aplicación utilizando Flutter, Dart y Hive.

Todas las cantidades financieras representadas en los bocetos son ficticias y tienen fines exclusivamente académicos.

## 10. Referencia

Tutorial de finanzas personales con Flutter y Hive, material proporcionado por el profesor del curso COMP2850 – Mobile Computing.

