[English](README.md) · **Español**

<h1 align="center">OurMeet</h1>

<p align="center">
  <strong>Un enlace para entrar, los temas con su tiempo y la minuta escrita.</strong><br>
  Reuniones con unos en la mesa y otros en su casa, donde todos ven lo mismo.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

En una reunión híbrida, los que están en su casa suelen ver una mesa a lo lejos y escuchar la mitad. OurMeet les
muestra quién habla, el documento y el tema, y guarda la grabación para el que no pudo estar.

## Qué podés hacer

- **Invitar con un enlace.** Entran desde el navegador con cámara y micrófono, sin instalar nada. Vos los hacés
  pasar desde la sala de espera.
- **Terminar a hora.** Cada tema tiene sus minutos y quién lo lleva. Ves cuánto queda y a qué hora se termina de
  verdad.
- **Anotar quién hace qué.** Decisiones, tareas con nombre y fecha, y lo que quedó sin resolver. Si falta quién o
  cuándo, te lo marca. Lo marcado «Solo para nosotros» no sale en la página, ni en la minuta, ni en la imagen.
- **Tener la minuta escrita al terminar.** La entera para todos y a cada uno lo suyo. La próxima reunión arranca con
  lo que quedó pendiente.
- **Mostrar el documento, el grupo o al que habla.** Cambiás con un clic.
- **Usar los micrófonos Bosch de la mesa.** Si tu sala los tiene, al abrirse uno aparece el nombre y la cámara de quien
  habla, y siempre podés pasar a mano. Por ahora está probado con un equipo simulado.
- **Ordenar la palabra.** Las manos levantadas aparecen en orden, y el que no puede hablar escribe en el chat.
- **Tener a la vista de qué se habla.** El tema, hasta qué hora y qué sigue, adentro de la imagen, con el tema y la letra
  que elijas.
- **Tapar lo que no tiene que salir.** Los avisos de la computadora o una columna de precios, arrastrando sobre la imagen.
- **Poner subtítulos con un botón.** Lo que se dice en la sala aparece escrito en la imagen para quien necesita leerlo.
- **Saber antes de empezar si está todo.** Micrófono, cámara, enlace y lugar para grabar, con qué hacer si algo falta.
- **Quedarte con la grabación en tu computadora.** Los que entraron por el enlace ven que se está grabando.
- **Darle a cada reunión su página.** Temas con su hora, documentos, decisiones y las tareas de cada uno, solo para
  quien tiene el enlace. El que faltó se pone al día ahí.
- **Que no salga a internet.** Transmitir es un paso aparte y se decide a propósito.
- **Pedir lo que necesitás con tus palabras.** «Armá la reunión del lunes con los temas pendientes», «¿Qué quedó
  pendiente del lunes pasado?». El asistente incluido lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

<p align="center">
  <img alt="La página que abre el público en su teléfono o su computadora" src="docs/screenshots/es/page.jpg" width="600">
</p>

## Arrancá con una reunión armada, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Reunión chica** | Hasta diez personas |
| **Reunión de trabajo híbrida** | Unos en la mesa, otros en su casa |
| **Reunión de directorio** | Temas, documentos y minuta |
| **Presentación a un cliente** | Tu pantalla y tu cámara |

Tus reuniones aparecen en el inicio, listas para repetirlas. Seis pasos te llevan desde los temas hasta la
minuta: preparar, invitar, probar, mostrar, reunión y terminar.

Cuatro temas cambian todo el aspecto con un clic: Coral, Bosque, Ciruela y Noche.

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
git clone https://github.com/broadcast-appliance/ourmeet.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourmeet/BASE)"
make deps
make app VERSION_ARCHIVO=../ourmeet/version.json BUILD_DIR=build/ourmeet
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

OurMeet es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), un estudio
libre de producción en vivo. Usa el mismo motor y muestra solo lo que hace falta para este trabajo. Este
repositorio guarda los ajustes de la versión; el código del programa, y el lugar para avisar de problemas o
colaborar, es el repositorio principal. Los archivos de acá se generan desde ahí, así que los cambios van allá.

## Licencia

Software libre, [GPL-3.0](LICENSE).
