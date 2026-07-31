# Remote App Installer — Diseño inicial

## 1. Problema

La instalación remota de aplicaciones requiere actualmente varios pasos
manuales, diferentes herramientas y validaciones posteriores.

Esto consume tiempo y puede producir resultados inconsistentes.

## 2. Objetivo

Crear un módulo del IT Assistant que permita instalar aplicaciones
autorizadas en equipos Windows remotos de manera controlada, silenciosa,
auditable y repetible.

## 3. Usuario principal

Personal autorizado de soporte y administración de IT.

## 4. Flujo esperado

1. El técnico indica el nombre del equipo.
2. La herramienta valida conectividad.
3. El técnico selecciona una aplicación del catálogo.
4. La herramienta verifica si la aplicación ya está instalada.
5. Se ejecuta la instalación mediante el motor disponible.
6. Se valida el código de salida.
7. Se verifica nuevamente la aplicación.
8. Se registra el resultado.
9. Se presenta un resumen al técnico.

## 5. Funciones de la versión 0.1

- Solicitar el nombre del equipo.
- Verificar disponibilidad básica.
- Mostrar un catálogo limitado de aplicaciones.
- Seleccionar una aplicación.
- Ejecutar una instalación silenciosa.
- Capturar el código de salida.
- Validar si la aplicación quedó instalada.
- Guardar un log local.

## 6. Fuera del alcance de la versión 0.1

- Instalación masiva.
- Desinstalación de aplicaciones.
- Interfaz gráfica.
- Credenciales almacenadas.
- Instalación desde Internet.
- Selección arbitraria de ejecutables.
- Integración con inteligencia artificial.
- Integración completa con SCCM.

## 7. Motores contemplados

- SCCM.
- PowerShell Remoting.
- PsExec.
- Tareas programadas remotas.

La primera implementación utilizará un solo motor y posteriormente se
agregarán adaptadores para los demás.

## 8. Catálogo de aplicaciones

Cada aplicación deberá tener:

- Identificador.
- Nombre.
- Versión.
- Ruta del instalador.
- Tipo de instalador.
- Argumentos silenciosos.
- Comando de validación.
- Código de salida esperado.
- Indicador de reinicio.
- Hash o firma, cuando corresponda.

## 9. Seguridad

- Solo aplicaciones autorizadas.
- Ejecución por personal autorizado.
- Sin contraseñas dentro del código.
- Registro de cada operación.
- Validación del origen del instalador.
- Manejo explícito de errores.
- Restricción a equipos corporativos administrados.

## 10. Criterios de éxito de la versión 0.1

La versión será aceptada cuando pueda:

- instalar una aplicación de prueba,
- hacerlo silenciosamente,
- validar que quedó instalada,
- registrar el resultado,
- informar claramente si tuvo éxito o falló.

## 11. Primer escenario de prueba

Aplicación:

**7-Zip**

Equipo objetivo:

**Un equipo de laboratorio autorizado**

Método inicial:

**Por definir después de validar el entorno**