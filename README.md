# GlucoDisplay

Turn a spare Android phone into an always-on display for your glucose readings, from FreeStyle Libre
(LibreLinkUp), Dexcom (Dexcom Share) or Juggluco. Put it on a stand next to your desk, TV or bed and
see your latest value, trend arrow and graph at a glance, with a dimmed night mode.

<p align="center">
  <img src="screenshots/big-number.png" width="49%" alt="Big number layout">
  <img src="screenshots/stats.png" width="49%" alt="Stats layout">
</p>
<p align="center"><sub>Sample data · Datos de ejemplo</sub></p>

*[En español más abajo](#en-español).*

> **Not a medical device.** Don't use it for treatment or insulin decisions. Readings can be late,
> missing or wrong: keep your sensor alarms on in the app that reads your sensor (LibreLink, Dexcom
> or Juggluco). GlucoDisplay is free, independent and not affiliated with Abbott, Dexcom or Juggluco,
> and it may stop working at any time. You use it at your own risk. See the [licence](LICENSE).

## What you need

- An Android phone with Android 8 or newer, on a charger. An old phone is perfect.
- One of these sources for the readings:
  - **LibreLinkUp** (FreeStyle Libre): an account that can see the sensor. The person wearing it
    invites you from the LibreLink app, or you invite yourself with a second email.
  - **Dexcom Share** (Dexcom G7, G6 or ONE+, not Stelo) — *beta*: the Dexcom account of the person
    wearing the sensor (a follower account doesn't work), with Share turned on in their Dexcom app and
    at least one follower.
  - **Juggluco** (or xDrip+, or a Nightscout site) — *beta*: its web server, on the same phone or on
    another phone on your Wi-Fi. No account needed. Step-by-step guide with screenshots:
    [English](docs/juggluco/JUGGLUCO.md) · [Español](docs/juggluco/JUGGLUCO.es.md).

Dexcom and Juggluco are new and marked **BETA** in the app: they haven't been tested with a real
sensor yet. If you try one, please [tell us how it went](../../issues/new).

The app is in English, Spanish, Catalan and French.

## Just want to look first?

No account needed: tap **Try it** on the second page of the guide, or **Try the demo** on the sign-in
screen. The demo shows made-up readings, not real data, with a violet frame around the screen. Tap
the violet **Demo** pill when you're ready to sign in; your settings are kept.

## Install

1. Open the [latest release](../../releases/latest) on the phone and download the `.apk` file.
2. Open it. Android asks you to allow installing apps from your browser: allow it.
3. **Google Play Protect** may say it doesn't know the app, because it isn't from the Play Store.
   Tap **More details → Install without scanning** (or **Scan app** to let Google check it first).
4. Open GlucoDisplay, read the notice and follow the short guide. In **Your account**, choose where
   the readings come from, fill in the details, tap **Test connection**, then **Save**.
5. Allow what it asks for next: **Display over other apps** (so the display comes back by itself
   after a restart, a power cut or an update), **notifications** and **no battery restrictions**.

### About the Google Play Protect warning

Since version 1.0.0, if you choose **Scan app**, Google Play Protect may say the app could be harmful
("potentially unwanted"). We believe this is a false positive: GlucoDisplay only reads your own glucose
data from the source you choose, has no ads or tracking, and its on-device scan comes back clean. The
warning is likely triggered by the permissions an always-on display needs (showing over other apps,
starting at boot) and by the app updating itself. We've asked Google to review it.

You can tap **More details → Install without scanning**, or wait until the review is resolved. If you're
unsure, waiting is fine.

## Updates

GlucoDisplay checks this page once a day. When there is a new version, a blue **Update** pill
appears on the display: tap it, then confirm. Your account, settings and history are kept. The
first time, Android asks you to allow GlucoDisplay to install apps; the update then carries on by
itself. If you leave the app while it downloads, a notification lets you finish the update.

- Not now? **Skip this version** hides the pill until there is a newer one.
- Don't want the daily check? Turn off **Check for updates automatically** in Settings → Updates.
  You can still check by tapping **Updates**.
- After an update, **What's new** opens once. You'll always find it in Settings.

## Privacy

Your sign-in (LibreLinkUp or Dexcom) stays on your phone and is only sent to that service. With
Juggluco, the readings come straight from its web server over your Wi-Fi. Readings and settings stay
on your phone. No ads, analytics or tracking.

## If the display closes and comes back by itself

On phones with little memory, Android may close even the app on screen when the whole phone runs
short of memory. The display then disappears, may flicker a few times, and comes back by itself; the
readings carry on in the background. This isn't a crash, and GlucoDisplay waits a little longer each
time before reopening, so it doesn't keep getting closed. What may help: use the phone only as the
display (uninstall or disable apps it doesn't need), let the Play Store update apps only while
charging, and restart the phone now and then.

## Feedback and requests

Found a problem, or have an idea or request? [Open an issue](../../issues/new) on this repository.
Issues are public: never include your email, password or glucose readings.

---

## En español

Convierte un móvil Android que no uses en una pantalla siempre encendida con tus lecturas de glucosa,
del FreeStyle Libre (LibreLinkUp), de Dexcom (Dexcom Share) o de Juggluco. Ponlo junto al escritorio,
la tele o la cama y verás tu último valor, la flecha de tendencia y la gráfica de un vistazo, con un
modo noche atenuado.

> **No es un dispositivo médico.** No lo uses para decidir tratamientos ni dosis de insulina. Las
> lecturas pueden llegar tarde, faltar o ser incorrectas: mantén activadas las alarmas del sensor en
> la app que lee tu sensor (LibreLink, Dexcom o Juggluco). GlucoDisplay es gratuita, independiente y
> no está vinculada a Abbott, Dexcom ni Juggluco, y puede dejar de funcionar en cualquier momento. La
> usas bajo tu responsabilidad. Consulta la [licencia](LICENSE) (en inglés).

### Qué necesitas

- Un móvil con Android 8 o superior, enchufado. Un móvil antiguo es perfecto.
- Uno de estos orígenes para las lecturas:
  - **LibreLinkUp** (FreeStyle Libre): una cuenta que vea el sensor. Quien lo lleva te invita desde
    la app LibreLink, o te invitas tú mismo con un segundo email.
  - **Dexcom Share** (Dexcom G7, G6 o ONE+, no Stelo) — *beta*: la cuenta de Dexcom de la persona
    que lleva el sensor (una cuenta de seguidor no sirve), con Share activado en su app de Dexcom y al
    menos un seguidor.
  - **Juggluco** (o xDrip+, o una web de Nightscout) — *beta*: su servidor web, en el mismo móvil o
    en otro móvil de tu wifi. No necesita cuenta. Guía paso a paso con capturas:
    [Español](docs/juggluco/JUGGLUCO.es.md) · [English](docs/juggluco/JUGGLUCO.md).

Dexcom y Juggluco son nuevos y salen marcados como **BETA** en la app: aún no se han probado con un
sensor real. Si pruebas uno, [cuéntanos cómo ha ido](../../issues/new).

La app está en inglés, español, catalán y francés.

### ¿Quieres verla antes?

No necesitas cuenta: toca **Probar** en la segunda página de la guía, o **Probar la demo** en la
pantalla de inicio de sesión. La demo muestra lecturas inventadas, no datos reales, con un marco
violeta alrededor de la pantalla. Cuando quieras, toca la pastilla violeta **Demo** para iniciar
sesión; se mantienen tus ajustes.

### Instalación

1. Abre la [última versión](../../releases/latest) en el móvil y descarga el archivo `.apk`.
2. Ábrelo. Android te pedirá permitir instalar apps desde el navegador: permítelo.
3. **Google Play Protect** puede decir que no conoce la app, porque no viene de Play Store. Toca
   **Más detalles → Instalar sin analizar** (o **Analizar app** para que Google la revise antes).
4. Abre GlucoDisplay, lee el aviso y sigue la guía. En **Tu cuenta**, elige de dónde vienen las
   lecturas, rellena los datos, toca **Probar conexión** y después **Guardar**.
5. Permite lo que pide a continuación: **Mostrar sobre otras apps** (para que la pantalla vuelva sola
   tras un reinicio, un corte de luz o una actualización), **notificaciones** y **sin restricciones de
   batería**.

### Sobre el aviso de Google Play Protect

Desde la versión 1.0.0, si eliges **Analizar app**, Google Play Protect puede decir que la app podría
ser dañina ("potencialmente no deseada"). Creemos que es un falso positivo: GlucoDisplay solo lee tus
propios datos de glucosa del origen que elijas, no tiene anuncios ni seguimiento y su análisis en el
móvil sale limpio. Es probable que el aviso lo provoquen los permisos que necesita una pantalla siempre
encendida (mostrar sobre otras apps, iniciarse al encender) y que la app se actualice sola. Hemos
pedido a Google que lo revise.

Puedes tocar **Más detalles → Instalar sin analizar**, o esperar a que se resuelva la revisión. Si tienes
dudas, esperar está bien.

### Actualizaciones

GlucoDisplay revisa esta página una vez al día. Cuando hay una versión nueva aparece una pastilla
azul **Actualizar** en la pantalla: tócala y confirma. Se mantienen tu cuenta, los ajustes y el
historial. La primera vez, Android te pedirá permitir que GlucoDisplay instale apps; después la
actualización sigue sola. Si sales de la app mientras se descarga, una notificación te permite terminarla.

- ¿Ahora no? **Saltar esta versión** oculta la pastilla hasta que haya una más nueva.
- ¿No quieres la búsqueda diaria? Desactiva **Buscar actualizaciones automáticamente** en Ajustes →
  Actualizaciones. Puedes buscar igualmente tocando **Actualizaciones**.
- Después de actualizar se abre una vez **Novedades**. Siempre la tienes en Ajustes.

### Privacidad

Tu inicio de sesión (LibreLinkUp o Dexcom) se queda en tu móvil y solo se envía a ese servicio. Con
Juggluco, las lecturas llegan directamente de su servidor web por tu wifi. Las lecturas y los ajustes
se quedan en tu móvil. Sin anuncios, analíticas ni seguimiento.

### Si la pantalla se cierra y vuelve sola

En móviles con poca memoria, Android puede cerrar incluso la app que está en pantalla cuando todo el
móvil se queda sin memoria. La pantalla desaparece, puede parpadear unas cuantas veces y vuelve sola;
las lecturas siguen en segundo plano. No es un fallo de la app, y GlucoDisplay espera un poco más cada
vez antes de volver a abrirse, para que no la cierren una y otra vez. Puede ayudar: usar el móvil solo
como pantalla (desinstala o desactiva las apps que no necesite), dejar que Play Store actualice apps
solo mientras se carga y reiniciar el móvil de vez en cuando.

### Comentarios y peticiones

¿Has encontrado un problema o tienes una idea o petición? [Abre un issue](../../issues/new) en este
repositorio. Los issues son públicos: no incluyas nunca tu email, tu contraseña ni tus lecturas de
glucosa.

---

FreeStyle Libre, LibreLink, LibreLinkUp and LibreView are trademarks of Abbott. Dexcom, Dexcom G6,
Dexcom G7, Dexcom ONE+, Dexcom Share and Stelo are trademarks of Dexcom, Inc.
