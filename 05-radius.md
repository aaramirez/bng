---
titulo: "RADIUS a fondo: pedidos, respuestas, atributos y contabilidad"
curso: "BNG: la puerta de banda ancha"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/bng/05-radius.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# RADIUS a fondo: pedidos, respuestas, atributos y contabilidad

*El BNG no sabe quién paga ni qué plan compró cada casa: lo pregunta cada vez. Este capítulo se sienta en el BNG y mira esa conversación: qué pide, qué recibe, cómo viene escrito el plan y qué registros deja cada sesión.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/05-radius.html.

Lunes, 7:58 de la mañana, en Las Acacias. Volvió la luz después de un corte de veinte minutos y la **ONT** (*Optical Network Terminal*, terminal de red óptica) de Elena Paredes, en la casa 14, se enciende, se sincroniza con la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende las fibras del barrio, y pide una dirección. El pedido sube por la fibra, la OLT le agrega la identificación de la línea y lo entrega a `BNG-NORTE-1`, en la central Norte: el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha) por el que entra a Internet todo el barrio.

El BNG no sabe si la casa 14 es clienta, si pagó noviembre ni si su plan es de 200 o de 500 Mbps: esa información no vive en él. Entonces **pregunta**. Le manda un mensaje a `radius-1` y en milésimas de segundo llega la respuesta: «sí, es Elena Paredes, plan `PLAN-200`, dale una dirección del pool `ACACIAS-CGN` y avísame cada quince minutos cuánto usa». El BNG obedece al pie de la letra.

Este capítulo mira esa conversación desde el BNG: qué pone en la pregunta, qué viene en la respuesta, por qué cada marca escribe el plan distinto y qué registros deja la sesión.

> **Imagínalo así.** Vuelve a la caseta de la urbanización del capítulo 1. Cuando llega un auto, el guardia no decide solo: levanta el teléfono y llama a la administración. Dice «soy la caseta norte, llega el auto de la casa 14 por el portón 3». La administración busca en su fichero y contesta llenando un formulario fijo, casilla por casilla: «residente: sí; pase: verde; puede circular hasta las 23 h; avísame cuando salga». El guardia no discute el formulario: lo aplica. Y lleva su propio cuaderno: a qué hora entró el auto, que cada hora sigue adentro y a qué hora salió.

En la red, la caseta es el BNG, la administración es el servidor RADIUS, el formulario son los **atributos** y el cuaderno es la **contabilidad**.

## AAA en una línea

El capítulo 20 de [Cómo funciona un telco](https://aaramirez.github.io/telco/20-aaa-y-radius.html) presenta las tres preguntas de **AAA** (*Authentication, Authorization and Accounting*, autenticación, autorización y contabilidad): ¿eres quien dices ser?, ¿qué puedes hacer? y ¿cuánto usaste? Aquí basta con recordar que **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios por marcación) es el protocolo con que el BNG hace esas tres preguntas en las redes fijas, y que el BNG cumple el papel que la norma llama **NAS** (*Network Access Server*, servidor de acceso a la red): el equipo que tiene al cliente enfrente y le pregunta a otro qué hacer con él.

El protocolo byte por byte, con su secreto compartido y sus debilidades, es el tema del curso [RADIUS y AAA](https://aaramirez.github.io/radius-y-aaa/temario.html). Aquí importa lo que el BNG pide, recibe y aplica.

## El pedido y la respuesta

La conversación entre el BNG y RADIUS viaja por **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario), el transporte sin saludo previo, al puerto 1812 del servidor. Como UDP no garantiza la entrega, el BNG lleva la cuenta: si no hay respuesta en unos segundos, repite, y después de unos intentos le pregunta al otro servidor. En Fibra Ejemplo, `BNG-NORTE-1` tiene configurados a `radius-1` como primero y a `radius-2` como respaldo.

La pregunta se llama **Access-Request** (pedido de acceso). La respuesta puede ser de dos clases:

- **Access-Accept** (acceso aceptado): «es cliente, ábrele la sesión, y estas son sus condiciones». Las condiciones vienen en atributos dentro del mismo mensaje.
- **Access-Reject** (acceso rechazado): «no le abras». Puede traer un texto con el motivo (`Reply-Message`), pero el BNG no lo necesita: simplemente no abre la sesión.

Hay un tercero, el **Access-Challenge** (desafío), para pedir un dato más; en el BNG de un operador de fibra casi no se usa.

### Qué pone el BNG en la pregunta

En Las Acacias las sesiones son **IPoE** (*IP over Ethernet*, IP sobre Ethernet): la casa pide su dirección por **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos) y no hay usuario ni clave. El BNG reconoce a la casa por la **opción 82** (*Relay Agent Information Option*, opción de información del agente de retransmisión) que la OLT agrega al pedido, como explica el capítulo 4. Con eso arma la pregunta de Elena:

```
Access-Request   BNG-NORTE-1 → radius-1:1812
  User-Name            = "OLT-NORTE-1 xpon 0/5/3:1"
  User-Password        = (clave fija de las sesiones IPoE)
  NAS-Identifier       = "BNG-NORTE-1"
  NAS-IP-Address       = 192.0.2.11
  NAS-Port-Type        = Ethernet
  NAS-Port-Id          = "lag-1:2010.1301"
  ADSL-Agent-Circuit-Id= "OLT-NORTE-1 xpon 0/5/3:1"
  ADSL-Agent-Remote-Id = "EJMP0001A2B3"
  Calling-Station-Id   = "00:00:5e:00:53:14"
  Service-Type         = Framed-User
```

Cada línea responde una de tres preguntas. **Quién dice ser**: con IPoE no hay usuario, así que el BNG usa como nombre de usuario (`User-Name`) el identificador del circuito que escribió la OLT, y una clave fija que es la misma para todas las sesiones IPoE; la identidad real es la línea. **Por dónde entró**: el par de **VLAN** (*Virtual Local Area Network*, red de área local virtual) 2010/1301, que el BNG escribe como `NAS-Port-Id`, el circuito `0/5/3:1`, el número de serie de la ONT y la dirección física de la ONT (`Calling-Station-Id`). **Quién pregunta**: el nombre y la dirección del BNG, para que el servidor sepa a qué equipo le está contestando.

Si Elena estuviera en uno de los barrios antiguos, con **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet), el `User-Name` sería `lparedes@fibraejemplo` y la clave viajaría protegida en `User-Password` o en `CHAP-Password`, según el método que negoció la ONT: **PAP** (*Password Authentication Protocol*, protocolo de autenticación por clave), que manda la clave, o **CHAP** (*Challenge Handshake Authentication Protocol*, protocolo de autenticación por desafío), que solo manda una prueba de conocerla (capítulo 3). La identificación de línea iría igual, porque la OLT también la agrega a los mensajes PPPoE, y le sirve al servidor para atar ese usuario a esa línea: una clave copiada en otra casa no sirve.

*Diagrama: **Del pedido de la casa a la respuesta de RADIUS.** Cuatro participantes: la ONT de la casa 14 (con la OLT en el medio, que agrega la opción 82), `BNG-NORTE-1`, `radius-1` y `radius-2`; el tiempo corre hacia abajo. ① La casa pide dirección con un DHCP Discover. ② El BNG retiene el pedido y pregunta a `radius-1` con un Access-Request. ③ `radius-1` no contesta: el BNG espera unos segundos y repite. ④ Sin respuesta, pregunta a `radius-2`. ⑤ `radius-2` contesta Access-Accept con el plan y el pool de la dirección. ⑥ Recién entonces el BNG ofrece la dirección a la casa (DHCP Offer) y sigue el resto del DHCP. Abajo, en gris, el otro final posible: un Access-Reject, después del cual el BNG no ofrece nada y la casa queda pidiendo. A la derecha, el tiempo de cada fase: el reintento es lo que más cuesta.* ([ver el diagrama](https://aaramirez.github.io/bng/05-radius.html#05-diagrama-1))

El orden importa. El BNG **retiene** el pedido de la casa mientras espera a RADIUS: no le ofrece nada hasta tener la respuesta. Si RADIUS tarda, la casa tarda en conectarse; si RADIUS no responde nunca, la casa no se conecta. Por eso los dos servidores, y por eso el capítulo 10 dedica una sección entera a lo que pasa si RADIUS no responde.

### Qué hace el BNG con la respuesta

Con un Access-Accept, el BNG crea la sesión: reserva la dirección, arma las colas del plan, guarda los tiempos y empieza a contar. Con un Access-Reject, no crea nada y, en IPoE, muchos equipos ignoran a la casa durante un rato para que no lo inunde de pedidos; la casa volverá a intentar sola. En PPPoE, el BNG le contesta al router con un mensaje de falla y cierra la negociación.

Hay un detalle que confunde a mucha gente de soporte: **un cliente que no pagó casi nunca recibe un Access-Reject.** Si lo rechazaran, no tendría sesión ni dirección, no podría abrir el portal de pago y vería exactamente lo mismo que si se hubiera cortado la fibra. Lo que recibe es un Access-Accept con un perfil distinto, `SUSPENDIDO`, que lo deja entrar solo al portal. El rechazo se reserva para lo que de verdad no debe entrar: una línea que no es de nadie, una clave equivocada, una ONT robada o dada de baja. El capítulo 6 recorre el perfil de suspensión.

## Atributos: lo que viaja en la respuesta

Un **atributo** (*attribute*) es un par de nombre y valor. En la red viaja como un número de tipo, un largo y el valor: el BNG no ve la palabra `Framed-IP-Address`, ve el tipo 8 seguido de cuatro bytes. Los nombres son para las personas, y los pone un **diccionario** (*dictionary*), un archivo que traduce números a nombres, tanto en el servidor como en el BNG.

Esta es la respuesta que recibe `BNG-NORTE-1` para Elena:

```
Access-Accept   radius-1 → BNG-NORTE-1
  Framed-Pool             = "ACACIAS-CGN"
  Delegated-IPv6-Prefix   = 2001:db8:1200:3100::/56
  Framed-IPv6-Pool        = "NORTE1-WAN6"
  Perfil-Plan             = "PLAN-200"
  Acct-Interim-Interval   = 900
  Class                   = "cli=48211;plan=200"
```

Los atributos se agrupan en cuatro familias, aunque no todas vengan en cada respuesta, y conviene reconocerlas porque aparecen en cualquier pantalla de sesión:

| Familia | Atributo | Qué hace el BNG con él |
|---|---|---|
| Dirección | `Framed-Pool` (88) | De qué pool propio sacar la dirección IPv4: a Elena le toca `ACACIAS-CGN` y el BNG le da `100.64.12.37`. |
|  | `Framed-IP-Address` (8) | Una dirección IPv4 exacta. Solo viene para quien contrató IP fija, como `198.51.100.25`. |
|  | `Delegated-IPv6-Prefix` (123) | Le delega ese bloque IPv6 a la casa, para todos sus equipos (capítulo 7). |
|  | `Framed-IPv6-Pool` (100) | De qué pool sacar el bloque del enlace entre el BNG y la ONT: `NORTE1-WAN6`. |
| Plan | `Perfil-Plan` (el atributo de perfil de la marca del BNG) | Aplica el perfil `PLAN-200`, que ya existe en el BNG: velocidades, colas y filtros (capítulo 8). Cada fabricante le da su propio nombre, como muestra la tabla de más abajo. |
| Tiempos | `Session-Timeout` (27) | Si viene, la duración máxima de la sesión en segundos; al cumplirse, el BNG la cierra. A Elena no se lo mandan: su sesión dura lo que dure su conexión. El prepago lo usa (capítulo 6). |
|  | `Idle-Timeout` (28) | Si viene, cuántos segundos sin tráfico antes de cerrar. Tampoco viene: una casa con fibra puede pasar horas sin tráfico y no tiene sentido echarla. |
| Contabilidad | `Acct-Interim-Interval` (85) | Cada 900 segundos (quince minutos), un aviso intermedio con lo consumido. |
|  | `Class` (25) | Un texto opaco que el BNG no entiende ni necesita entender: lo devuelve tal cual en cada registro de contabilidad. |

Dos atributos de esa tabla merecen un comentario.

**El plan va por nombre, no por números.** RADIUS podría mandar «200 Mbps de bajada, 200 de subida, ráfaga de tantos bytes», y algunos equipos lo aceptan. Casi todos los operadores prefieren mandar el nombre del perfil, `PLAN-200`, que el BNG tiene definido de antemano. Así, si mañana el área de producto decide que el plan de 200 tiene una ráfaga más generosa, se cambia la definición en los BNG una sola vez, y no en la ficha de cada cliente. La contracara es que el nombre tiene que existir en el BNG: si RADIUS manda `PLAN-1000` y nadie lo creó en `BNG-NORTE-1`, la sesión no abre o abre con un perfil por defecto, según el equipo.

**`Class` es una nota para después.** El servidor pone ahí, por ejemplo, el número de cliente y el plan vigente, y el BNG la repite en cada registro de contabilidad: quien los procesa sabe a quién corresponden sin volver a buscar.

Ahora siéntate del otro lado del teléfono.

> **Laboratorio interactivo: Responde como RADIUS**
>
> Llegan los pedidos de cinco casas, uno tras otro. Lee lo que trae cada Access-Request y la ficha del cliente en la base, y contesta: rechaza, o acepta con `PLAN-200`, `PLAN-500` o `SUSPENDIDO`. Mira los atributos que recibe el BNG, qué vive el cliente y si respondiste como lo haría un servidor bien configurado.
>
> Casa por casa: lee el pedido y la ficha, y elige la respuesta.
>
> Se usa en la página: https://aaramirez.github.io/bng/05-radius.html#05-lab-1

*Diagrama: **La pregunta y la respuesta de Elena, casilla por casilla.** Dos tarjetas lado a lado. A la izquierda, el Access-Request, con sus atributos agrupados en tres colores: quién dice ser (el usuario y la clave), por dónde entró (la VLAN 2010/1301, el circuito `0/5/3:1`, el número de serie y la dirección física de la ONT) y quién pregunta (el nombre y la dirección del BNG). A la derecha, el Access-Accept, en tres grupos: dirección (IPv4 compartida e IPv6), plan (`PLAN-200`) y contabilidad (cada cuánto avisar y la nota `Class`); una casilla punteada recuerda los tiempos, que en su caso no vienen. Debajo de cada grupo de la respuesta, en qué parte del BNG termina: el pool de direcciones, las colas del plan y el contador.* ([ver el diagrama](https://aaramirez.github.io/bng/05-radius.html#05-diagrama-2))

## Atributos de fabricante: por qué complican tener varias marcas

Las normas definen unos doscientos atributos estándar, pero ninguno describe un perfil de velocidad con sus colas y prioridades. Para lo que la norma no cubre, RADIUS tiene una caja: el atributo 26, **Vendor-Specific** (específico del fabricante). Adentro, cada fabricante mete sus propios atributos, los **VSA** (*Vendor-Specific Attributes*, atributos específicos del fabricante), identificados por su número de empresa en el registro de la **IANA** (*Internet Assigned Numbers Authority*, autoridad de números asignados de Internet). Cada fabricante publica un diccionario con los suyos.

El mismo `PLAN-200` de Elena, escrito para cuatro marcas del mercado, según los diccionarios públicos de FreeRADIUS:

| Fabricante (número IANA) | Cómo se pide el plan |
|---|---|
| Nokia, antes Alcatel-Lucent (6527) | `Alc-SLA-Prof-Str = "PLAN-200"` |
| Huawei (2011) | `Huawei-Qos-Profile-Name = "PLAN-200"` |
| Juniper, serie E y sus sucesores (4874) | `ERX-Service-Activate:1 = "PLAN-200"` |
| MikroTik (14988) | `Mikrotik-Rate-Limit = "200M/200M"`, con las velocidades escritas |

La identificación de línea tiene el mismo problema, pero resuelto: el Broadband Forum, entonces DSL Forum, registró sus propios atributos (número 3561) y la **[RFC 4679](https://www.rfc-editor.org/rfc/rfc4679)** los publicó. Por eso el circuito y el identificador remoto se llaman `ADSL-Agent-Circuit-Id` y `ADSL-Agent-Remote-Id` aunque la línea sea de fibra: el nombre quedó de la época del cobre.

*Diagrama: **Un plan, cuatro idiomas.** Una tabla. Arriba, la ficha de Elena en la base de suscriptores, igual para todos: plan 200 Mbps, al día, pool `ACACIAS-CGN`. Debajo, cuatro columnas, una por marca de BNG del mercado. Las filas comunes (dirección y contabilidad) se escriben igual en las cuatro, con los atributos estándar, y van en gris. La fila del plan cambia en cada columna: un atributo de perfil con nombre en tres marcas y velocidades escritas en la cuarta. La fila de la redirección al portal también cambia, y en dos de las marcas ni siquiera es un atributo: se arma con la configuración del propio equipo. Una llave a la derecha marca lo que el servidor tiene que traducir según quién pregunta.* ([ver el diagrama](https://aaramirez.github.io/bng/05-radius.html#05-diagrama-3))

Con una sola marca de BNG esto no se nota. El día que llega una segunda, por precio o por una fusión, aparecen tres problemas.

**El servidor tiene que hablar dos idiomas.** Mira el `NAS-Identifier` de quien pregunta y elige la traducción. Funciona, pero cada plan nuevo se escribe y se prueba dos veces.

**Los perfiles tienen que ser equivalentes.** `PLAN-200` tiene que dar la misma velocidad, ráfaga y prioridades en las dos marcas, aunque cada una encole un poco distinto.

**No todo existe en las dos.** Lo que una hace con un atributo, la otra lo hace con configuración local, o no lo hace: la redirección al portal es el ejemplo clásico.

Por eso los operadores que tienen varias marcas ponen una capa propia entre la ficha del cliente y el atributo final: la ficha dice «plan 200», y una tabla de traducción por marca decide qué atributo mandar. Cómo se construye esa capa, con diccionarios y código, está en [Automatizar el BNG](https://aaramirez.github.io/automatizacion-del-bng/temario.html).

### Práctica (en la terminal): Cuenta los atributos de cada fabricante

Los diccionarios de FreeRADIUS, el servidor RADIUS de código abierto más usado, son archivos de texto públicos en GitHub. Vas a descargar dos y contar cuántos atributos propios define cada fabricante. Solo lees archivos públicos: no te conectas a ningún equipo.

```
# Windows (PowerShell)
(curl.exe -s https://raw.githubusercontent.com/FreeRADIUS/freeradius-server/v3.2.x/share/dictionary.mikrotik | Select-String '^ATTRIBUTE').Count
(curl.exe -s https://raw.githubusercontent.com/FreeRADIUS/freeradius-server/v3.2.x/share/dictionary.alcatel.sr | Select-String '^ATTRIBUTE').Count
curl.exe -s https://raw.githubusercontent.com/FreeRADIUS/freeradius-server/v3.2.x/share/dictionary.alcatel.sr | Select-String 'Prof-Str'
curl.exe -s https://raw.githubusercontent.com/FreeRADIUS/freeradius-server/v3.2.x/share/dictionary.rfc4679 | Select-String 'Agent'

# macOS y Linux
curl -s https://raw.githubusercontent.com/FreeRADIUS/freeradius-server/v3.2.x/share/dictionary.mikrotik | grep -c '^ATTRIBUTE'
curl -s https://raw.githubusercontent.com/FreeRADIUS/freeradius-server/v3.2.x/share/dictionary.alcatel.sr | grep -c '^ATTRIBUTE'
curl -s https://raw.githubusercontent.com/FreeRADIUS/freeradius-server/v3.2.x/share/dictionary.alcatel.sr | grep 'Prof-Str'
curl -s https://raw.githubusercontent.com/FreeRADIUS/freeradius-server/v3.2.x/share/dictionary.rfc4679 | grep 'Agent'
```

1. Anota los dos números que imprimen las primeras líneas.
2. En la tercera, busca las líneas de `Alc-Subsc-Prof-Str` y `Alc-SLA-Prof-Str` y el número que llevan.
3. En la cuarta, busca `ADSL-Agent-Circuit-Id` y `ADSL-Agent-Remote-Id`.

**Qué observar:** un fabricante de equipos para operadores chicos define unas pocas decenas de atributos; el de un BNG de operador grande, cerca de doscientos. Los números de cada línea (12, 13, 1, 2) son los que viajan en la red, dentro de la caja 26, junto al número de empresa. Los totales pueden cambiar un poco con las versiones del diccionario.

## Contabilidad: inicio, avisos intermedios y fin

La tercera A corre por otro puerto, el 1813, y con otro mensaje: el **Accounting-Request** (pedido de contabilidad), que el servidor confirma con un **Accounting-Response**. El atributo `Acct-Status-Type` dice de qué clase de registro se trata:

- **Start** (inicio): la sesión empezó. Lleva la hora, la dirección asignada, el BNG, la línea y un identificador único de la sesión, `Acct-Session-Id`, que acompañará a todos los registros de esa sesión.
- **Interim-Update** (aviso intermedio): la sesión sigue viva y lleva tanto consumido. Sale cada `Acct-Interim-Interval` segundos: en Fibra Ejemplo, cada quince minutos.
- **Stop** (fin): la sesión terminó. Lleva los totales y el motivo, en `Acct-Terminate-Cause`.
- **Accounting-On** y **Accounting-Off**: no son de un cliente sino del BNG entero. Un BNG que arranca manda un Accounting-On, que quiere decir «todo lo que tenías abierto de mí, dalo por cerrado».

Si el BNG se reinicia de golpe, no alcanza a mandar los Stop de sus cincuenta mil sesiones: sin el Accounting-On, el servidor las creería abiertas.

*Diagrama: **Una sesión contada de punta a punta.** Dos participantes: `BNG-NORTE-1` y `radius-1`; el tiempo corre hacia abajo. ① Accounting-Request Start con la dirección y el identificador de la sesión, y su confirmación. ② ③ Dos avisos intermedios, cada quince minutos, con los contadores que crecen: los valores no se suman, cada aviso trae el total desde el inicio. ④ El Stop, con los totales finales y el motivo, `Lost-Carrier`. Abajo, separado por una línea, el caso del BNG que se reinicia: no manda ningún Stop y, al volver, manda un Accounting-On que cierra de una vez todas sus sesiones viejas. Sobre cada flecha, las dos cifras que importan: bytes hacia la casa (↓) y desde la casa (↑).* ([ver el diagrama](https://aaramirez.github.io/bng/05-radius.html#05-diagrama-4))

### Los contadores y sus trampas

Los contadores tienen tres trampas.

**El sentido está visto desde el BNG.** `Acct-Input-Octets` son los bytes que **entraron** al BNG desde la casa: la subida del cliente. `Acct-Output-Octets` son los que **salieron** hacia la casa: la bajada. Quien los lee al revés informa que Elena sube diez veces más de lo que baja.

**Los contadores son acumulados.** Cada aviso intermedio trae el total desde el inicio de la sesión, no lo de los últimos quince minutos. Para saber cuánto usó Elena en una sesión se toma el último valor, el del Stop o el del último aviso, y no la suma de todos. Sumarlos es el error más común, y da cifras absurdas.

**Los contadores dan la vuelta.** Cada contador ocupa 32 bits, así que llega como máximo a 4 294 967 295 bytes, unos 4,3 GB, y vuelve a cero. Para eso existen `Acct-Input-Gigawords` y `Acct-Output-Gigawords` ([RFC 2869](https://www.rfc-editor.org/rfc/rfc2869)), que cuentan cuántas vueltas dio el contador. El total real es:

**bytes = gigawords × 4 294 967 296 + octets**

Una película en alta definición ya pasa de los 4,3 GB. Un sistema que ignora los gigawords informa que una casa que bajó 38 GB en dos días usó 4.

El motivo de cierre es tan útil como los bytes. Los más comunes en un BNG con IPoE son `Lost-Carrier` (la casa dejó de responder: corte de luz, ONT apagada, fibra), `Idle-Timeout` (pasó el tiempo sin tráfico), `Session-Timeout` (se cumplió la duración máxima), `Admin-Reset` (alguien cerró la sesión a propósito, desde la consola o con una orden de desconexión) y `NAS-Reboot` (el BNG se reinició). El capítulo 11 los usa para diagnosticar.

### Práctica (en la terminal): Arma el total con los gigawords

Vas a calcular, con Python, cuánto bajó Elena en su primera sesión de la semana a partir de los dos contadores que manda el BNG en el Stop: `Acct-Output-Gigawords = 8` y `Acct-Output-Octets = 4240261632`. Si no tienes Python, usa la calculadora: la cuenta es la misma.

```
# Windows
python -c "print(8 * 2**32 + 4240261632)"
python -c "print((8 * 2**32 + 4240261632) / 1e9, 'GB')"
python -c "print(4240261632 / 1e9, 'GB si se ignoran los gigawords')"

# macOS y Linux
python3 -c "print(8 * 2**32 + 4240261632)"
python3 -c "print((8 * 2**32 + 4240261632) / 1e9, 'GB')"
python3 -c "print(4240261632 / 1e9, 'GB si se ignoran los gigawords')"
```

1. Las dos primeras líneas dan el total en bytes y en gigabytes.
2. Compara con la tercera: lo que diría un sistema que solo mira `Acct-Output-Octets`.

**Qué observar:** el total es de 38,6 GB, y sin los gigawords quedan 4,24: casi diez veces menos. Por eso cualquier sistema que procesa contabilidad tiene que leer los dos atributos juntos, y por eso un reclamo del tipo «según ustedes casi no uso Internet» a veces es un error de lectura y no un error de la red.

Recorre ahora una semana entera de registros de la casa 14.

> **Laboratorio interactivo: Lee la contabilidad**
>
> Avanza registro por registro por una semana de la casa 14: tres sesiones, con sus inicios, sus avisos intermedios y sus fines. Elige cómo calcular el consumo (el correcto, sumar todos los registros o ignorar los gigawords) y mira cuánto da cada método frente al real. Fíjate en el motivo de cada cierre.
>
> Se usa en la página: https://aaramirez.github.io/bng/05-radius.html#05-lab-2

## De dónde saca RADIUS los datos

RADIUS responde rápido porque no piensa: busca una ficha y la copia en atributos. La ficha vive en una **base de suscriptores** (*subscriber database*), normalmente una base de datos relacional o un directorio, con una fila por cliente: su identidad de red (la línea o el usuario PPPoE), su plan, su estado (activo, suspendido, dado de baja) y, si tiene, su dirección fija.

Esa base no la llena RADIUS ni el BNG: la llenan los sistemas del negocio. El **BSS** (*Business Support Systems*, sistemas de soporte al negocio), donde están la venta, el catálogo de planes, la facturación y la cobranza, decide qué plan tiene Elena y si está al día. Un sistema intermedio, que en este curso se llama **servicio de órdenes** y que muchos operadores llaman orquestador o sistema de aprovisionamiento, traduce cada decisión del negocio en un cambio en la ficha: «la cuenta 48211 pasa a mora» se vuelve «el perfil de la línea `0/5/3:1` es `SUSPENDIDO`».

*Diagrama: **De la venta al atributo, y del registro al reporte.** Tres franjas, de izquierda a derecha: sistemas del negocio, sistemas de AAA y red. En el negocio, el BSS con la venta, la facturación y la cobranza; una flecha lleva sus decisiones al servicio de órdenes, que escribe en la base de suscriptores. En el centro, `radius-1` y `radius-2` leen esa base, la misma para los dos. A la derecha, `BNG-NORTE-1` y `BNG-NORTE-2`: cada uno habla con los dos servidores, les pregunta por el puerto 1812 y les manda la contabilidad por el 1813. Abajo, el camino de vuelta: los servidores RADIUS pasan los registros de contabilidad a un almacén, del que leen atención (sesiones de un cliente), legal (quién tenía una dirección a una hora) y finanzas o producto (consumo por plan). Las flechas de arriba son órdenes; las de abajo, datos.* ([ver el diagrama](https://aaramirez.github.io/bng/05-radius.html#05-diagrama-5))

De esa arquitectura salen dos consecuencias que conviene repetir a cualquiera que atienda reclamos.

**El BNG hace lo que dice la ficha.** Si un cliente pagó y sigue suspendido, el BNG casi nunca es el culpable: el pago no llegó a la base, o llegó y nadie le avisó al BNG. Lo primero que se mira es la ficha, no el equipo.

**RADIUS no debería depender del BSS en el momento de la pregunta.** Si cada Access-Request tuviera que consultar al sistema de facturación, una lentitud de facturación dejaría sin Internet a quien se conecte en ese momento. Por eso la base de suscriptores es una copia propia, rápida y duplicada, que el servicio de órdenes mantiene al día. La forma de esa ficha y del servicio que la alimenta es tema de [Automatizar el BNG](https://aaramirez.github.io/automatizacion-del-bng/temario.html); el BSS en sí, del curso de [BSS](https://aaramirez.github.io/bss/temario.html), y el mapa de todos estos sistemas y cómo se conectan, de [Arquitectura de los sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html).

> **Un caso real.** Un operador FTTH de la región migró de sistema de facturación en un fin de semana. El traductor que escribía la base de RADIUS no tenía equivalente para un plan promocional antiguo, y el lunes cada cliente con ese plan que se reconectaba recibía un perfil que no existía en el BNG; el equipo le aplicaba su perfil por defecto, de pocos megabits. El diagnóstico tardó porque la luz, la sesión y la dirección estaban bien: solo el nombre del perfil, en la pantalla de la sesión, delataba el problema. La lección que quedó: probar cada plan del catálogo contra cada marca de BNG antes de cualquier migración, y vigilar cuántas sesiones abren con el perfil por defecto.

## Servidores RADIUS del mercado

El servidor RADIUS no es un equipo de red: es software, y hay de todos los tamaños. Algunos ejemplos públicos del mercado:

- **FreeRADIUS**, de código abierto, el más usado del mundo según su propio proyecto. Corre en Linux, lee la ficha del cliente de una base de datos **SQL** (*Structured Query Language*, lenguaje de consulta estructurado, el de las bases relacionales), de un directorio o de archivos, y trae los diccionarios de cientos de fabricantes. Muchos operadores medianos y grandes lo usan detrás de su propio software.
- **Interfaces sobre FreeRADIUS**, como daloRADIUS u OpenWISP RADIUS, que agregan pantallas web para cargar clientes y planes.
- **Servidores comerciales**, como Radiator, y las plataformas de gestión de suscriptores que venden los grandes fabricantes de redes, que suman a RADIUS la base de clientes, las reglas de políticas y la conexión con el BSS.
- **El servidor que trae el propio equipo**, como el gestor de usuarios de algunos routers, pensado para operadores muy chicos.

Todos hablan el mismo protocolo; lo que decide es cuántas preguntas por segundo aguanta cuando vuelve la luz, cómo se duplica, cómo se conecta con el negocio y quién lo mantiene de madrugada. Montar un FreeRADIUS paso a paso está en [RADIUS y AAA](https://aaramirez.github.io/radius-y-aaa/temario.html); escribir la lógica que lo alimenta, en [Automatizar el BNG](https://aaramirez.github.io/automatizacion-del-bng/temario.html).

> **En la práctica.** La pantalla de la sesión en el BNG muestra lo que RADIUS respondió: dirección, perfil y desde cuándo está conectado. Tres lecturas resuelven la mayoría de los casos. Si el perfil es `SUSPENDIDO`, el problema es de cobranza o de un pago que no llegó, no de la red. Si el perfil es el que no corresponde al plan vendido, el problema está en la ficha o en la traducción a la marca de BNG. Y si no hay sesión, hay que buscar el Access-Reject en el registro del servidor y leer el motivo antes de mandar a nadie a la casa.

La idea del capítulo cabe en una frase: **el BNG no decide solo: pregunta a RADIUS, y la respuesta trae el plan escrito en atributos.**

### Pruébate

- **En IPoE no hay usuario ni clave. ¿Qué pone el BNG en el User-Name del Access-Request de Elena?**
  Respuesta: El identificador del circuito que agregó la OLT en la opción 82, `OLT-NORTE-1 xpon 0/5/3:1`, con una clave fija que es igual para todas las sesiones IPoE. La identidad real es la línea.
- **¿Por qué a un cliente moroso conviene responderle con un Access-Accept y no con un Access-Reject?**
  Respuesta: Porque con el rechazo no tendría sesión ni dirección, no podría llegar al portal de pago y vería lo mismo que una avería. Con un Accept con el perfil `SUSPENDIDO` entra, pero solo al portal.
- **¿Por qué la mayoría de los operadores manda el nombre del perfil (`PLAN-200`) y no las velocidades?**
  Respuesta: Porque así la definición del plan vive en el BNG y se cambia una vez para todos los clientes, en lugar de cambiar la ficha de cada uno. A cambio, el perfil tiene que existir en cada BNG.
- **Un aviso intermedio dice `Acct-Output-Octets = 3000000000` y el siguiente, 15 minutos después, `3500000000`, con los gigawords en 0. ¿Cuánto bajó la casa en esos 15 minutos y cuánto en total?**
  Respuesta: En esos 15 minutos, 500 millones de bytes (0,5 GB), porque los contadores son acumulados. En total, desde el inicio de la sesión, 3,5 GB: el último valor.
- **¿Qué problema trae comprar una segunda marca de BNG, desde el punto de vista de RADIUS?**
  Respuesta: Que cada marca pide el plan, la redirección y otras cosas con sus propios atributos de fabricante. El servidor tiene que traducir la misma ficha a dos idiomas, mantener perfiles equivalentes en las dos marcas y resolver lo que una hace con atributos y la otra no.
- **¿Para qué sirve el Accounting-On que manda un BNG al arrancar?**
  Respuesta: Para avisar que todas las sesiones que el servidor tenía abiertas de ese BNG terminaron. Si se reinició de golpe no alcanzó a mandar los Stop, y sin ese aviso el servidor las creería abiertas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo protege RADIUS la clave del usuario y la integridad de las respuestas con el secreto compartido, y qué es el ataque Blast-RADIUS de 2024?
   Pista: busca «Blast-RADIUS Message-Authenticator».
2. ¿Qué otros contadores de la red, como los de las interfaces que lee el monitoreo por SNMP, tienen el mismo problema de dar la vuelta, y cómo lo resolvieron?
   Pista: busca «ifHCInOctets contadores de 64 bits».
3. ¿Qué es un realm, como el `@fibraejemplo` de un usuario PPPoE, y cómo lo usan los servidores proxy RADIUS para mandar el pedido a otro operador?
   Pista: busca «RADIUS realm proxy mayorista».
4. ¿Qué diferencia hay entre una base de datos relacional y un directorio LDAP, y por qué los servidores RADIUS suelen leer de una o de otro?
   Pista: busca «LDAP vs SQL autenticación».
5. ¿Qué ley de tu país obliga a un operador a guardar registros de conexión, y por cuánto tiempo?
   Pista: busca «retención de datos de tráfico» y el nombre de tu regulador.

### Para saber más

- [RADIUS y AAA: el protocolo a fondo, del paquete a RadSec](https://aaramirez.github.io/radius-y-aaa/temario.html) · curso
- [RFC 2866: RADIUS Accounting (inglés)](https://www.rfc-editor.org/rfc/rfc2866) · norma
- [RFC 2869: extensiones de RADIUS, con los gigawords y el intervalo de avisos (inglés)](https://www.rfc-editor.org/rfc/rfc2869) · norma
- [RFC 4679: atributos de fabricante del DSL Forum, con la identificación de línea (inglés)](https://www.rfc-editor.org/rfc/rfc4679) · norma
- [Diccionarios de FreeRADIUS en GitHub (inglés)](https://github.com/FreeRADIUS/freeradius-server/tree/v3.2.x/share) · referencia
- [Registro de tipos de RADIUS de la IANA (inglés)](https://www.iana.org/assignments/radius-types) · referencia
