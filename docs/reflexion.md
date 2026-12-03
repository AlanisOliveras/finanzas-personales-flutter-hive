
# Reflexión individual — Mis finanzas

## Información del estudiante

- **Autora:** Alanis K. Oliveras Pérez.
- **Curso:** COMP2850 – Mobile Computing.
- **Sección:** 202710.67609.
- **Proyecto:** Mis finanzas — Flutter y Hive.

## 1. ¿Qué diferencia hay entre estado de interfaz y datos persistentes en tu solución?

Durante el desarrollo de mi aplicación aprendí a diferenciar el estado de la interfaz de los datos persistentes. El estado de la interfaz corresponde a la información temporal que cambia mientras el usuario utiliza la aplicación, como la pantalla seleccionada, los filtros del historial y el mes que desea consultar. Por otro lado, los datos persistentes son aquellos que deben conservarse después de cerrar la aplicación. Para esto utilicé Hive, mediante las cajas `movements_v1` y `settings_v1`, donde se almacenan los movimientos financieros, las categorías personalizadas y los presupuestos mensuales. Esta separación me permitió comprender cómo actualizar la interfaz sin afectar innecesariamente la información almacenada.

## 2. ¿Cómo preveniste errores en importes y duplicaciones al editar?

Para prevenir errores en los importes, utilicé validaciones que solamente permiten cantidades positivas con un máximo de dos decimales. La aplicación rechaza campos vacíos, cantidades negativas, cero, letras y números con más de dos decimales. Además, las cantidades se almacenan como números enteros en centavos, evitando problemas de precisión relacionados con los números decimales. Para evitar duplicaciones al editar un movimiento, utilicé el método `put()` de Hive, conservando el identificador original del registro, en lugar de utilizar `add()`, que genera un nuevo identificador. Comprobé este comportamiento mediante las pruebas automatizadas y manuales, verificando que los movimientos y los totales se actualizaran correctamente.

## 3. ¿Qué error encontraste, cómo lo reprodujiste y cómo comprobaste la corrección?

Uno de los problemas que encontré durante las pruebas fue que, al cerrar y volver a ejecutar la aplicación en Google Chrome, en algunas ocasiones no aparecían los datos registrados anteriormente. Observé este comportamiento al iniciar nuevamente la aplicación y comprobar que se estaba utilizando un puerto diferente de localhost. Esto me permitió comprender que el almacenamiento local en la plataforma web depende del origen y del perfil del navegador. Mediante la prueba M10 comprobé que los movimientos, las categorías y los presupuestos podían recuperarse al utilizar el mismo entorno webTambién obtuve resultados satisfactorios en las pruebas automatizadas de persistencia de Hive.Como medida preventiva, utilizaría un puerto fijo y el mismo perfil del navegador. Todavía queda pendiente verificar completamente esta medida.

## 4. ¿Qué cambiarías para permitir respaldo o sincronización entre dispositivos?

Para mejorar la aplicación, incorporaría una opción para exportar e importar los movimientos, las categorías y los presupuestos, permitiendo crear copias de respaldo.También consideraría implementar un servicio de almacenamiento en la nube, acompañado de autenticación de usuarios y cifrado de datos, para permitir la sincronización segura entre diferentes dispositivos.Mantendría Hive como almacenamiento local para que la aplicación pudiera continuar funcionando sin conexión.

