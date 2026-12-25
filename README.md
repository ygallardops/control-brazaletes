# Control de Brazaletes de Identificación

[![Pruebas](https://github.com/ygallardops/control-brazaletes/actions/workflows/pruebas.yml/badge.svg)](https://github.com/ygallardops/control-brazaletes/actions/workflows/pruebas.yml)
[![Licencia MIT](.github/badges/licencia-mit.svg)](LICENSE)
![Google Apps Script](.github/badges/google-apps-script.svg)
![Sin dependencias](.github/badges/sin-dependencias.svg)

Herramienta para controlar el ingreso y la salida de brazaletes de identificación de pacientes en una oficina.

Registra cada ingreso desde Farmacia y cada entrega a los destinos, mantiene el stock en rollos y avisa cuando llega al mínimo. Funciona con Google Sheets y Apps Script, sin instalar software.

> [!NOTE]
> Recién implementado (noviembre de 2026). No es un desarrollo oficial de ninguna institución.

## Contenido

- [Cómo funciona](#cómo-funciona)
- [Arquitectura](#arquitectura)
- [Qué hace](#qué-hace)
- [Hojas](#hojas)
- [Instalación](#instalación)
- [Uso](#uso)
- [Estructura](#estructura)
- [Pruebas](#pruebas)
- [Versiones](#versiones)
- [Datos](#datos)
- [Caso de estudio](#caso-de-estudio)
- [Licencia](#licencia)

## Cómo funciona

```mermaid
flowchart LR
    A[Farmacia entrega<br>cajas o rollos] --> B[Registrar ingreso]
    B --> C[Stock en rollos]
    C --> D[Registrar salida<br>a un destino]
    D --> C
    C --> E{¿Stock en<br>el mínimo?}
    E -- Sí --> F[Alerta en el formulario,<br>el Resumen y por correo]
```

1. Cada ingreso desde Farmacia se registra en cajas y rollos; el sistema lo convierte a rollos.
2. Cada salida se registra en rollos, con el destino y la persona que recibe. Quien recibe firma el cuaderno de cargo como siempre: el sistema no lo reemplaza ni pide anotar nada en él.
3. Cuando una operación deja el stock en el mínimo o por debajo, se envía un correo automático (una sola vez hasta que se reponga), y otro si el stock llega a 0.

## Arquitectura

[![Formularios, código, hoja de cálculo, propiedades y servicios externos](docs/arquitectura/1-uso.png)](docs/arquitectura/1-uso.png)

| Diagrama | Qué responde |
| --- | --- |
| [Uso](docs/arquitectura/1-uso.png) | Qué partes tiene y qué ocurre al usarla (C4, contenedores) |
| [Desarrollo y publicación](docs/arquitectura/2-publicacion.png) | Cómo llega un cambio a la hoja en uso |

Se editan en [`arquitectura.drawio`](docs/arquitectura/arquitectura.drawio), una página por diagrama; al cambiar uno, se vuelve a exportar su imagen.

## Qué hace

- Registra ingresos (quién lo solicitó, quién lo recogió y referencia del pedido) y salidas (destino, quién recibe, quién entrega) desde un formulario dentro de la hoja, que sugiere los nombres ya usados.
- Cuenta en rollos: 1 caja = 5 rollos, 1 rollo = 100 brazaletes (constantes `ROLLOS_POR_CAJA` y `BRAZ_POR_ROLLO`). Las salidas son por rollos enteros.
- Rechaza una salida mayor al stock y evita números duplicados cuando registran varias personas a la vez.
- Asigna un N° interno a cada registro (`S-0001` salidas, `I-0001` ingresos), que sirve para anular.
- Anula registros sin borrarlos: quedan marcados con el motivo, quién anuló y cuándo, y dejan de contar.
- Calcula reportes por período: consumo por destino y por persona, mes a mes, consumo por destino en los últimos meses, promedio mensual y meses de cobertura.
- Exporta el Resumen a PDF en Drive, en una hoja A4 vertical.
- Protege la hoja de movimientos con aviso ante ediciones manuales.

## Hojas

La configuración inicial crea dos hojas:

| Hoja | Contenido | Se edita a mano |
| --- | --- | --- |
| Resumen | Stock, cobertura, alerta y reportes del período | Solo las celdas amarillas |
| Movimientos | Un registro por cada ingreso o salida | Solo para corregir errores |

El script redibuja el Resumen tras cada registro o edición. Las celdas amarillas son la alerta de stock (en rollos) y las fechas del período.

## Instalación

1. Crear una hoja de Google Sheets en blanco con la cuenta que será propietaria y compartirla como editor con quienes registrarán.
2. En <kbd>Extensiones</kbd> → <kbd>Apps Script</kbd>, pegar [`src/Codigo.gs`](src/Codigo.gs) en `Código.gs` y crear un archivo HTML llamado `Formulario` con el contenido de [`src/Formulario.html`](src/Formulario.html).
3. Al inicio de `Codigo.gs`, configurar estos valores:

   | Constante | Uso |
   | --- | --- |
   | `INSTITUCION` | Nombre que aparece en el Resumen y en el correo |
   | `OFICINA` | Oficina responsable de los brazaletes |
   | `MANUAL_URL` | Enlace a un manual de uso compartido (opcional) |
   | `ALERTA_CORREO` | Correo de la alerta de stock bajo si no se configura `ALERTA_PARA` (opcional) |
   | `CARPETA_REPORTES_ID` | Carpeta de Drive para los reportes PDF, compartida como Editor con quienes exportan (opcional; vacío = cada persona usa una carpeta propia) |
   | `DESTINOS`, `SOLICITANTES` | Listas fijas del formulario |

4. Opcional: en Apps Script, <kbd>Configuración del proyecto</kbd> → <kbd>Propiedades del script</kbd>, agregar los destinatarios de la alerta de stock bajo, con correos separados por comas. Se cambian ahí sin editar el código:

   | Propiedad | Uso |
   | --- | --- |
   | `ALERTA_PARA` | Destinatarios principales |
   | `ALERTA_CC` | Destinatarios en copia (opcional) |

5. Recargar la hoja y ejecutar <kbd>Brazaletes</kbd> → <kbd>Configuración inicial</kbd>: pide el stock inicial en rollos y crea las hojas.

El texto del manual para quienes registran está en [`docs/manual.md`](docs/manual.md), listo para copiarlo en un Google Doc compartido.

<details>
<summary>Alternativa: subir el código con clasp</summary>

Con [clasp](https://github.com/google/clasp) instalado y la sesión iniciada, crear un `.clasp.json` con el ID del script y `"rootDir": "src"`, y luego:

```bash
clasp push
```

`.clasp.json` está en `.gitignore`: no se sube al repositorio.

</details>

<details>
<summary>Permisos que solicita el script</summary>

La primera vez, cada persona que registra debe autorizar el script. Los permisos sirven para:

- leer y escribir la hoja de cálculo;
- crear en Drive la carpeta de reportes y guardar ahí los PDF;
- generar el PDF del Resumen;
- enviar el correo de alerta de stock bajo;
- anotar el correo de quien registra o anula cada movimiento.

</details>

## Uso

Todo se hace desde el menú <kbd>Brazaletes</kbd> de la hoja:

| Opción | Qué hace |
| --- | --- |
| Registrar movimiento | Abre el formulario de salida o ingreso |
| Anular registro | Marca como anulado un registro reciente, con su motivo |
| Actualizar resumen | Redibuja la hoja Resumen |
| Exportar reporte a PDF | Guarda en Drive el Resumen del período elegido |
| Manual de uso | Abre el enlace configurado en `MANUAL_URL` |

> [!TIP]
> Para corregir un error, anula el registro y vuelve a registrarlo bien.

## Estructura

```text
.
├── src
│   ├── Codigo.gs          Menú, registro, anulación, alerta, reportes y configuración inicial
│   ├── Formulario.html    Formulario de ingreso y salida
│   └── appsscript.json    Manifiesto de Apps Script (zona horaria y entorno de ejecución)
├── test
│   └── codigo.test.js     Pruebas de la lógica pura
└── docs
    └── manual.md          Manual de uso para quienes registran
```

## Pruebas

Cubren la lógica pura: stock, numeración, anulación, alerta, cantidades y agregaciones de los reportes. Requieren Node.js (probado con la versión 24), sin dependencias:

```bash
node --test
```

GitHub Actions las ejecuta en cada push y pull request.

## Versiones

Se usa [versionado semántico](https://semver.org/lang/es/): `MAYOR.MENOR.PARCHE`. La versión instalada se ve en la tercera fila del Resumen.

| Cambio | Ejemplo | Sube |
| --- | --- | --- |
| Obliga a cambiar las hojas o los datos ya registrados | Una columna nueva en Movimientos | MAYOR |
| Función nueva o cambio visible que no toca los datos | Rediseño del formulario | MENOR |
| Corrección sin funciones nuevas | Una fecha que no se calculaba bien | PARCHE |

Los cambios de cada versión están en [Releases](../../releases).

## Datos

Los movimientos y reportes viven en la hoja y en el Drive de quien la usa; el repositorio no contiene datos ni nombres reales.

## Caso de estudio

El problema, las decisiones, los resultados y los límites de este proyecto están explicados en [su caso de estudio](https://yersongallardo.com/proyectos/control-brazaletes/), en mi sitio [yersongallardo.com](https://yersongallardo.com/).

## Licencia

[MIT](LICENSE)
