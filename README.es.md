[English](README.md) · **Español**

<h1 align="center">OurClass</h1>

<p align="center">
  <strong>Dales clase a los que están en el aula y a los que están en su casa, al mismo tiempo.</strong><br>
  Tu cámara, tus láminas y las preguntas de tus alumnos en una sola ventana, hecha para docentes.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

Dar una clase híbrida suele ser tener abiertos a la vez una videollamada, un visor de láminas, un grabador y
un chat, con treinta personas esperándote. OurClass los junta. Elegís el tipo de clase, pasás un enlace y das
la clase.

## Qué podés hacer

- **Sumar a los que están en su casa.** Abren un enlace en el navegador y entran con cámara y micrófono. No
  instalan nada, y vos decidís quién pasa desde la sala de espera.
- **Cambiar lo que ven todos con un clic.** Vos, tu PDF, el grupo entero o el alumno que pregunta. Cada vista
  es una miniatura, así sabés qué vas a mostrar.
- **Recibir preguntas sin perder el hilo.** Los alumnos las mandan y votan las que comparten. Vos las mostrás
  en pantalla o las descartás.
- **Saber si se entendió.** Un botón pregunta «¿Se entendió?» y cada alumno contesta con su celular, sin poner
  su nombre. La pregunta y los resultados salen también en el proyector.
- **Tomar asistencia sin pasar lista.** Pegás los nombres del curso una vez. Los que entran desde su casa se
  marcan solos; los del aula, de un toque. Después la copiás para preceptoría.
- **Grabar la clase para el que faltó.** La grabación queda en tu computadora. También podés transmitir en
  vivo por YouTube, con un enlace que no aparece en las búsquedas.
- **Pasar un solo enlace.** El curso tiene una página con clave: ahí entra a la clase, contesta, baja los
  materiales y ve la tarea. Sin el enlace, la página no muestra nada.
- **Cuidar la imagen de los chicos.** Si transmitís, sus caras salen tapadas. Al que no se puede mostrar lo
  marcás una vez y, cuando habla desde su casa, sale solo su voz. No es infalible y no reemplaza el permiso.
- **Tapar la clase al instante.** Si se ve algo que no tiene que verse, un botón deja en negro y sin sonido la
  transmisión y la grabación.
- **Pedir lo que necesitás con tus palabras.** «Armá una clase de 40 minutos sobre la célula», «Preparame un
  repaso», «Mostrá otro ejemplo con una torta». El asistente incluido lo arma.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

<p align="center">
  <img alt="La página que abre el público en su teléfono o su computadora" src="docs/screenshots/es/page.jpg" width="600">
</p>

## Arrancá con una clase armada, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Clase híbrida** | Hay alumnos en el aula y otros en su casa |
| **Clase grabada** | Vos y tus láminas, para compartir después |
| **Taller** | Todos se ven y participan |
| **Clase o charla online** | Con inscriptos, preguntas y material |

Las clases que guardás aparecen en el inicio, listas para volver a abrirlas. Para preparar una, seis pasos te
llevan desde los temas hasta la grabación: preparar, materiales, probar, si transmitís, asistencia y terminar.

Cuatro temas cambian todo el aspecto con un clic: Recreo, Pizarrón, Cuaderno y Noche.

<p align="center">
  <img alt="La misma pantalla de inicio con otro tema" src="docs/screenshots/es/themes.jpg" width="860">
</p>

## Probalo

> [!NOTE]
> Todavía no hay un instalador para bajar. El primero va a aparecer en **Releases**, en este repositorio.
> Mientras tanto se puede compilar.

Necesitás Windows 10 (1809) o posterior de 64 bits, o una Mac con Apple Silicon y macOS 13.3 o posterior.
Con los dos repositorios uno al lado del otro:

```bash
git clone https://github.com/broadcast-appliance/ourclass.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourclass/BASE)"
make deps
make app VERSION_ARCHIVO=../ourclass/version.json BUILD_DIR=build/ourclass
```

Estos comandos son para Mac. La
[guía para compilar](https://github.com/blairq/broadcast-appliance/blob/master/docs/es/compilar.md) dice qué
herramientas hacen falta antes y los pasos para Windows.

## Conviene saber

- **La ventana está en español y en inglés.** Al asistente le podés escribir en tu idioma.
- **El asistente usa una cuenta tuya:** Claude o Google Antigravity o, en «Avanzado», OpenCode o una clave de
  API. Todo lo demás anda sin él.
- **Es una beta.** Ensayá con tus equipos y tu conexión antes de algo importante.

## Cómo está hecho

OurClass es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), un estudio
libre de producción en vivo. Usa el mismo motor y muestra solo lo que hace falta para este trabajo. Este
repositorio guarda los ajustes de la versión; el código del programa, y el lugar para avisar de problemas o
colaborar, es el repositorio principal. Los archivos de acá se generan desde ahí, así que los cambios van allá.

## Licencia

Software libre, [GPL-3.0](LICENSE).
