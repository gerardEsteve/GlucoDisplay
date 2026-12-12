# Usar GlucoDisplay con Juggluco

[Juggluco](https://www.juggluco.nl/) es una app gratuita que lee el sensor directamente en un móvil. GlucoDisplay puede mostrar sus lecturas, en ese mismo móvil o en un segundo móvil, por ejemplo uno antiguo que dejes en una estantería o en el pasillo.

Con dos móviles, las lecturas van de uno a otro por la wifi de casa, sin ninguna cuenta.

**Qué necesitas**

- **Móvil A**: tiene Juggluco, conectado al sensor.
- **Móvil B**: tiene GlucoDisplay. También puede ser el propio móvil A.
- Con dos móviles, los dos conectados a **la misma red wifi**.

> En GlucoDisplay este origen está marcado como **BETA**: se ha probado con el servidor web de Juggluco, pero aún no con lecturas de un sensor real. Mantén activadas las alarmas del sensor en Juggluco.

> Juggluco muestra sus textos en el idioma del móvil. Las capturas son de un móvil en español.

---

## Paso 1: Activa el servidor web de Juggluco (móvil A)

**1.** En Juggluco, toca la **parte izquierda del gráfico** para abrir el menú y toca **Reloj**.

<img src="images/es/juggluco-1-menu.png" width="420" alt="Menú de Juggluco con Reloj resaltado">

**2.** Junto a **Servidor web**, toca **Config.**

<img src="images/es/juggluco-2-watch.png" width="320" alt="Pantalla Reloj de Juggluco con la fila Servidor web resaltada">

**3.** En la pantalla del servidor web:

1. Marca **Activo**.
2. Si GlucoDisplay está en **otro móvil**, desmarca **Solo local**. Si está en este mismo móvil, puedes dejarlo marcado.
3. Toca **Guardar**.

<img src="images/es/juggluco-3-webserver.png" width="440" alt="Ajustes del servidor web de Juggluco: Activo marcado, Solo local desmarcado, Guardar">

**Opcional: una contraseña.** Con **Solo local** desmarcado, cualquier dispositivo de tu wifi puede leer las lecturas. Para evitarlo, escribe una contraseña en el campo **api_secret** de arriba y toca **Guardar**. Escribirás la misma contraseña en GlucoDisplay.

---

## Paso 2: Busca la dirección del móvil A (solo con dos móviles)

En el **móvil A**, abre **Ajustes → Wi-Fi** de Android y toca la red a la que estás conectado (1). En algunos móviles la dirección está dentro de **Avanzado** (2). Busca **Dirección IP** (3): tiene esta forma, `192.168.1.20`. Los menús cambian un poco según la marca.

<img src="images/es/android-wifi-ip.png" width="640" alt="Detalles de la red wifi de Android con la dirección IP">

> El router puede darle otra dirección al móvil A después de reiniciarse. Si un día GlucoDisplay deja de conectar, vuelve a mirar la dirección. Para evitarlo, la mayoría de routers permiten reservar una dirección fija para un móvil (busca "reserva DHCP" o "IP estática" en los ajustes del router).

---

## Paso 3: Conecta GlucoDisplay (móvil B)

**1.** En GlucoDisplay, abre **Ajustes → Tu cuenta** y elige **Juggluco, xDrip+ o Nightscout**.

<img src="images/es/glucodisplay-1-source.png" width="550" alt="GlucoDisplay: elegir Juggluco como origen">

**2.** En **Dirección**, escribe la dirección del móvil A del paso 2, por ejemplo `192.168.1.20`. El puerto de Juggluco, 17580, se añade solo.
Si Juggluco está en este mismo móvil, toca **Este móvil**.

<img src="images/es/glucodisplay-2-address.png" width="550" alt="GlucoDisplay: campo de dirección">

**3.** Si pusiste una contraseña en Juggluco, escríbela en **API secret**.

**4.** Toca **Probar conexión** (1). Debería salir **✓ Conectado** con la última lectura (2). Después toca **Guardar** (3).

<img src="images/es/glucodisplay-3-test.png" width="550" alt="GlucoDisplay: conectado y Guardar">

Listo. La pantalla muestra ya las lecturas de Juggluco, con la flecha de tendencia y el gráfico.

<img src="images/es/glucodisplay-4-display.png" width="550" alt="GlucoDisplay mostrando una lectura de Juggluco">

---

## Si algo no funciona

| GlucoDisplay dice | Qué revisar |
|---|---|
| **No se puede conectar con el servidor web** | **Activo** está marcado en Juggluco (paso 1). Con dos móviles: **Solo local** está desmarcado, los dos móviles están en la misma wifi (no en una red de invitados) y la dirección del móvil A no ha cambiado (paso 2). |
| **API secret incorrecto** | La contraseña de GlucoDisplay tiene que ser exactamente la del **api_secret** de Juggluco. Si Juggluco no tiene contraseña, déjala vacía. |
| **Conectado, pero aún no hay lecturas** | GlucoDisplay llega a Juggluco, pero Juggluco todavía no tiene lecturas. Comprueba que Juggluco recibe datos del sensor. |

Juggluco tiene que seguir funcionando en el móvil A para que sigan llegando lecturas. La primera vez que se abre, Juggluco pide funcionar en segundo plano; acéptalo.
