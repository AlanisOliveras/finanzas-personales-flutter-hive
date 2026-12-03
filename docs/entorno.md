# Entorno de desarrollo

## 1. Información general

El proyecto Mis finanzas fue desarrollado utilizando Flutter y Dart, con Hive como sistema de almacenamiento local. Se utilizó Visual Studio Code como editor de código y Google Chrome como plataforma principal de ejecución y pruebas.

## 2. Equipo y herramientas utilizadas

| Componente | Versión o descripción |
|---|---|
| Equipo | MacBook Air |
| Arquitectura | Intel (x64) |
| Sistema operativo | macOS 15.8.3 |
| Editor de código | Visual Studio Code |
| Flutter | 3.50.1 |
| Canal de Flutter | Stable |
| Dart | 3.14.0 |
| DevTools | 2.61.0 |
| Hive | 2.2.3 |
| Hive Flutter | 1.1.0 |
| Android SDK | 36.0.0 |
| Xcode | 26.3 |
| Google Chrome | 158.0.8127.37 |
| Control de versiones | Git y GitHub |

## 3. Verificación de la versión de Flutter

Se ejecutó el comando:

```bash
flutter --version
```

Resultado obtenido:

```text
Flutter 3.50.1 • channel stable •
https://github.com/flutter/flutter.git
Framework • revision ae9b586f34 (10 days ago) • 2026-11-18
17:01:07 -0800
Engine • hash 51379e6df48ea8ee7205623b90fe66491cad8df3
(revision 4d35714800) (10 days ago) • 2026-11-18
01:50:07.000Z
Tools • Dart 3.14.0 • DevTools 2.61.0
```

Evidencia:

![Versión de Flutter y Dart](capturas/flutter-version.png)

## 4. Verificación del entorno

Se ejecutó el comando:

```bash
flutter doctor
```

### Resultados obtenidos

| Componente | Resultado |
|---|---|
| Flutter | Instalado, con advertencia sobre el futuro soporte para procesadores Intel. |
| Android toolchain | Configurado correctamente. |
| Xcode | Instalado, con advertencias relacionadas con los simuladores y CocoaPods. |
| Chrome | Configurado correctamente. |
| Dispositivos conectados | 2 disponibles. |
| Recursos de red | Disponibles. |

Flutter Doctor identificó problemas en dos categorías:

- Flutter advierte que en futuras versiones será necesario utilizar un equipo Mac con Apple Silicon.
- Xcode no pudo obtener la lista de entornos de ejecución de los simuladores y CocoaPods no está instalado.

Estas advertencias no impidieron el desarrollo ni la ejecución de la aplicación mediante Flutter Web en Google Chrome.

Evidencia:

![Verificación de Flutter Doctor](capturas/flutter-doctor.png)

## 5. Dispositivos disponibles

Se ejecutó el comando:

```bash
flutter devices
```

Se identificaron dos dispositivos disponibles:

- macOS (desktop), arquitectura darwin-x64.
- Chrome (web), plataforma web-javascript.

No se detectaron dispositivos inalámbricos ni simuladores móviles activos durante esta verificación.

Evidencia:

![Dispositivos disponibles](capturas/flutter-devices.png)

## 6. Instalación de dependencias

Se ejecutó el comando:

```bash
flutter pub get
```

Las dependencias del proyecto se instalaron correctamente.

La terminal mostró el mensaje:

```text
Got dependencies!
```

También informó que cuatro paquetes tienen versiones más recientes incompatibles con las restricciones actuales de dependencias. Esto no impidió la instalación ni la ejecución del proyecto.

Evidencia:

![Instalación de dependencias](capturas/flutter%20pub%20get.png)

## 7. Ejecución de la aplicación

Para ejecutar la aplicación en Google Chrome se utilizó el comando:

```bash
flutter run -d chrome
```

La aplicación se ejecutó correctamente mediante Flutter Web.

Durante las pruebas se utilizaron las herramientas de desarrollo de Google Chrome para simular los siguientes tamaños de pantalla:

- iPhone 16: 393 × 852 píxeles.
- iPhone SE: 375 × 667 píxeles.

Las pruebas se realizaron mediante simulación de pantalla en el navegador, no en dispositivos móviles físicos.

Evidencia:

![Aplicación ejecutándose en Chrome](capturas/Corre%20la%20aplicacion%20en%20chrome.png)

## 8. Conectividad y funcionamiento sin internet

Durante la preparación del entorno se necesita conexión a internet para descargar Flutter, instalar las dependencias y obtener los recursos necesarios para el desarrollo.

Una vez que la aplicación está instalada y en ejecución, el almacenamiento local mediante Hive permite consultar, registrar, editar y eliminar movimientos financieros sin depender de una conexión a internet.

En Flutter Web se comprobó este funcionamiento mediante la simulación de desconexión de red en Google Chrome con la aplicación abierta.

## 9. Conclusión

El entorno de desarrollo permitió implementar y ejecutar la aplicación Mis finanzas, instalar sus dependencias y realizar las pruebas correspondientes.

Aunque existen advertencias relacionadas con la arquitectura Intel y la configuración de iOS, estas no afectaron el funcionamiento de la aplicación en la plataforma web utilizada para el proyecto.