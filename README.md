# Biblioteca Impresiones

Aplicación para Windows para registrar impresiones y fotocopias, clientes, pagos y deudas de una biblioteca escolar.

**Versión de evaluación 0.1.0.** Antes de adoptarla como registro diario, hay que completar la prueba con la impresora y el contador real de la escuela.

## Descargar e instalar

[**Descargar instalador para Windows**](https://github.com/agustin-y2k/biblioteca-impresiones/releases/download/v0.1.0-prueba/Biblioteca-Instalador-0.1.0.exe)

[Ver la versión y sus notas](https://github.com/agustin-y2k/biblioteca-impresiones/releases/tag/v0.1.0-prueba). El archivo a descargar es **Biblioteca-Instalador-0.1.0.exe**.

1. Ejecutá el instalador. Podés crear el acceso directo y dejar habilitado el inicio al iniciar sesión en Windows.
2. Abrí Biblioteca e ingresá el número **Total** que muestra la pantalla de la impresora. El acumulado anterior no crea trabajos ni deudas.
3. En **Ajustes → Impresora**, seleccioná la impresora instalada en Windows y esperá la detección activa antes de imprimir.
4. Revisá **Ajustes → Precios** y **Ajustes → Copias de seguridad**.
5. El tutorial y la guía completa están en **? Ayuda**, arriba a la derecha, y con **F1**.

El instalador normal funciona con datos reales. La etiqueta de versión de prueba indica el estado de evaluación del programa.

## Qué registra

- Impresiones detectadas mediante Windows y fotocopias cargadas manualmente.
- Hojas simples y dobles confirmadas por la bibliotecaria; el importe se calcula con las tarifas guardadas.
- Clientes registrados antes o durante una atención; pagos completos, parciales y pendientes.
- Deudas anteriores del cuaderno, correcciones con motivo e historial.
- Trabajos institucionales sin cobro y hojas fallidas o recuperadas que no se cobran al cliente.
- Control manual usando únicamente el **Total** de la impresora.

Precios iniciales: **$100 por hoja simple y $150 por hoja doble completa**, modificables desde Ajustes. Los trabajos anteriores conservan su precio.

## Datos y respaldos

Los datos predeterminados se guardan en `%LOCALAPPDATA%\BibliotecaImpresiones\production\biblioteca.db`, separados del programa. Las copias automáticas se actualizan al abrir, cada quince minutos y al cerrar normalmente; se conservan catorce días.

Al cerrar se solicita comprobar el Total de la impresora. Actualizar o desinstalar conserva los datos y respaldos. Para cubrir una falla del disco, conservá también una copia en otro dispositivo y comprobá su recuperación.

## Alcance de esta versión

- Windows detecta trabajos y caras; la bibliotecaria confirma las hojas simples/dobles y qué salió bien o mal.
- Los pagos usan actualmente la fecha de registro; todavía falta poder indicar la fecha real de un pago cargado tarde.
- Los cambios de impresora, precios y respaldos se completan desde Ajustes; todavía no hay un asistente único para toda la configuración inicial.
- El icono B es provisional. Los instaladores de prueba no tienen firma digital del proyecto.
- Se aprobaron 680 pruebas en Linux y 680 en Windows; en la VM se comprobaron instalación, tutorial, inicio automático y conservación de datos al reinstalar y desinstalar. Falta completar la validación del instalador normal con la impresora de la escuela.

El instalador incluye sus dependencias y avisos de terceros. Este repositorio de descargas no contiene bases de clientes, pagos, respaldos ni archivos de la máquina virtual.
