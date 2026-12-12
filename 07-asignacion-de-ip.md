---
titulo: "Asignación de direcciones: pools, IP fija e IPv6"
curso: "BNG: la puerta de banda ancha"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/bng/07-asignacion-de-ip.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Asignación de direcciones: pools, IP fija e IPv6

*Un cliente sin dirección no puede hablar con nadie. Este capítulo abre la bolsa de la que el BNG saca la dirección de cada sesión, muestra qué pasa cuando se vacía, qué se vende como IP fija y cómo IPv6 le da a cada casa no una dirección, sino una calle entera.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/07-asignacion-de-ip.html.

Es lunes en el centro de atención de Fibra Ejemplo. Entre las nueve y las once entran once reclamos de Las Acacias, todos parecidos: «el técnico instaló el viernes, la luz está verde y no tengo Internet». El **NOC** (*Network Operations Center*, centro de operaciones de la red) revisa el primero. La **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende las fibras del barrio, ve en línea la **ONT** (*Optical Network Terminal*, terminal de red óptica), la caja de fibra de la casa. El **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo que abre la sesión de cada cliente, ve llegar los pedidos de la casa, y el servidor **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) dice que el cliente existe y está al día. Pero la sesión no termina de abrirse.

La respuesta está en una línea del tablero del BNG que nadie miraba: el pool de direcciones de Las Acacias estaba al 100 %. Era un bloque de 256 direcciones, pensado para las unas 205 casas del primer año. Las ventas siguieron, el fin de semana se instalaron cuarenta casas más, y el bloque que alcanzaba de sobra el mes pasado ya no tenía números libres. Los clientes nuevos pedían una dirección y el BNG no tenía qué darles.

Este capítulo trata de esa bolsa de números: de dónde sale la dirección que recibe cada sesión, quién decide cuál le toca a quién, qué se vende como IP fija, qué pasa cuando la bolsa se vacía y cómo **IPv6** (*Internet Protocol version 6*, protocolo de Internet versión 6) cambia las reglas, porque con IPv6 a la casa de Elena Paredes no le llega una dirección, sino un bloque entero.

*Diagrama: **Del bloque del operador a la casa de Elena.** Cuatro columnas de izquierda a derecha. En la primera, los bloques que tiene Fibra Ejemplo: el espacio compartido `100.64.0.0/10` para los clientes detrás de CGNAT, el bloque público `203.0.113.0/24` que usa el CGNAT para salir, el bloque `198.51.100.0/25` para las IP fijas y el bloque IPv6 `2001:db8::/32`. En la segunda, lo que recibe cada BNG: `BNG-NORTE-1` tiene `100.64.0.0/16` y el IPv6 `2001:db8:1200::/40`. En la tercera, los pools de ese BNG, uno por zona: el de Las Acacias es `100.64.12.0/22`. En la cuarta, la casa 14: su router (la HGU, la ONT con router incluido) recibe `100.64.12.37` y el prefijo `2001:db8:1200:3100::/56`, y adentro reparte direcciones a sus equipos. Las flechas muestran que cada nivel parte el bloque del anterior.* ([ver el diagrama](https://aaramirez.github.io/bng/07-asignacion-de-ip.html#07-diagrama-1))

## Los pools de direcciones: el BNG reparte de un bloque

> **Imagínalo así.** Piensa en el estacionamiento de un centro comercial con lugares numerados. Al entrar, el guardia te da un ticket con un número libre, y ese lugar es tuyo mientras estés adentro. Cuando te vas, el número vuelve a la lista y se lo dan al siguiente auto. El guardia no inventa números: reparte los de su sección, y si su sección se llena, el auto que llega se queda en la entrada aunque haya lugar en otro piso.

El BNG trabaja igual. Un **pool** (conjunto o bolsa de direcciones) es un rango de direcciones IP que el operador le carga al BNG para que las preste. Cuando se abre una sesión, el BNG toma una libre, se la entrega al router de la casa y anota en su tabla «esta dirección es de esta sesión». Cuando la sesión se cierra, la dirección vuelve al pool.

Cuánto tiempo «presta» la dirección depende de cómo se abrió la sesión. Con **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet), la dirección dura lo que dura la sesión: si el router se reinicia, la sesión se cierra y la dirección se libera al instante. Con **IPoE** (*IP over Ethernet*, IP sobre Ethernet), la dirección se entrega con **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos) y viene con una **concesión** (*lease*), un plazo de uso: en Fibra Ejemplo, una hora. El router la renueva a la mitad, a los 30 minutos. Si el cliente se va sin avisar, la dirección queda ocupada hasta que la concesión vence. El capítulo 4 cuenta cómo se renueva y cómo detecta el BNG que el cliente se fue; lo básico de DHCP está en el capítulo 8 de [Cómo funciona un telco](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html).

### Por qué el BNG tiene sus propios pools

¿Por qué no tener una sola bolsa grande para todo el operador, de la que saquen todos los BNG? Por las rutas. Para que el tráfico de Internet vuelva a Elena, el **core** (núcleo de la red) tiene que saber qué BNG tiene la dirección `100.64.12.37`. Si cada BNG tiene su bloque, le basta con anunciar al core una sola **ruta** (*route*) por bloque: «todo `100.64.0.0/16` está detrás de mí». El core aprende una línea en lugar de cincuenta mil. Esa idea de anunciar un bloque grande en lugar de muchas direcciones sueltas se llama **sumarización** (*route summarization*), y es la razón por la que las direcciones se planifican de arriba hacia abajo.

Fibra Ejemplo lo hizo así. Para los clientes detrás de **CGNAT** (*Carrier-Grade NAT*, traducción de direcciones de nivel de operador, el mecanismo que comparte una dirección pública entre muchos clientes y que es el tema del capítulo 9) usa el espacio `100.64.0.0/10`, que la norma de Internet [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598) reservó para los operadores. Le dio a `BNG-NORTE-1` el bloque `100.64.0.0/16`, con 65.536 direcciones, para sus unos cincuenta mil suscriptores, y a `BNG-NORTE-2` el siguiente, `100.65.0.0/16`. Dentro de cada BNG, un pool por zona: el de Las Acacias es hoy `100.64.12.0/22`, con 1.024 direcciones, y de ahí salió la `100.64.12.37` de Elena. Nació como un `/24`, de 256, y creció después del lunes de los once reclamos.

Un detalle de cómo se usa ese bloque. En la red de una casa, una subred pierde dos direcciones, la de red y la de **difusión** (*broadcast*), y una tercera para la puerta de enlace. En el BNG eso cambia según el tipo de sesión. Con PPPoE, cada sesión es un enlace punto a punto y el BNG puede entregar todas las direcciones del pool. Con IPoE y una **VLAN** (*Virtual Local Area Network*, red de área local virtual: una etiqueta que separa el tráfico) por cliente, como en Las Acacias, el BNG usa una sola dirección propia como puerta de enlace de todos, con una **interfaz sin numerar** (*unnumbered interface*), que toma prestada la dirección de otra interfaz del equipo, y a cada cliente le da una dirección suelta. Así se pierde muy poco.

### Práctica (en la terminal): Mide los bloques con Python

Python trae un módulo, `ipaddress`, que sabe partir bloques y contar direcciones. Con tres líneas vas a medir el pool de Las Acacias y el espacio compartido de los operadores. Solo calcula: no toca la red.

```
# Windows
python -c "import ipaddress as i; n=i.ip_network('100.64.12.0/22'); print(n.num_addresses, n[0], n[-1])"
python -c "import ipaddress as i; print(i.ip_address('100.64.12.37') in i.ip_network('100.64.12.0/22'))"
python -c "import ipaddress as i; print(i.ip_network('100.64.0.0/10').num_addresses // 1024)"

# macOS y Linux
python3 -c "import ipaddress as i; n=i.ip_network('100.64.12.0/22'); print(n.num_addresses, n[0], n[-1])"
python3 -c "import ipaddress as i; print(i.ip_address('100.64.12.37') in i.ip_network('100.64.12.0/22'))"
python3 -c "import ipaddress as i; print(i.ip_network('100.64.0.0/10').num_addresses // 1024)"
```

1. El primer comando dice cuántas direcciones tiene el pool de Las Acacias, la primera y la última.
2. El segundo pregunta si la dirección de Elena está dentro de ese pool.
3. El tercero cuenta cuántos pools del tamaño del de Las Acacias caben en todo `100.64.0.0/10`.
4. Cambia `/22` por `/23` o `/24` en el primer comando y mira cómo se achica el bloque.

**Qué observar:** el pool va de `100.64.12.0` a `100.64.15.255`: 1.024 direcciones. La dirección de Elena da `True`. En el espacio compartido caben 4.096 pools como ese, unos cuatro millones de direcciones: por eso a un operador le alcanza para todos sus clientes de CGNAT. Cada bit menos de prefijo duplica el bloque; cada bit más lo parte por la mitad.

## Pool local o dirección que manda RADIUS

Cuando se abre la sesión de Elena, alguien tiene que decidir qué dirección le toca. Hay cuatro maneras, y un mismo BNG suele usar varias a la vez, según el cliente.

**1. El BNG elige solo, de un pool local.** La configuración del BNG dice «lo que llegue por la S-VLAN 2010 sale del pool de Las Acacias». La **S-VLAN** (*Service VLAN*, VLAN de servicio) es la etiqueta de afuera que la OLT pone a todo el barrio. RADIUS autoriza al cliente y no dice nada de direcciones. Es lo más simple y lo más común para los clientes residenciales.

**2. RADIUS dice de qué pool.** En su respuesta, el servidor RADIUS incluye el atributo `Framed-Pool` con un nombre, por ejemplo `ACACIAS-CGN`. El BNG toma una dirección libre de ese pool. Sirve para separar clientes por tipo sin cambiar la configuración del BNG: los residenciales a un pool, los de empresa a otro, los suspendidos a un tercero cuyas direcciones solo llegan al portal de pago.

**3. RADIUS dice la dirección exacta.** El atributo `Framed-IP-Address` lleva una dirección concreta, por ejemplo `198.51.100.25`. El BNG no elige: entrega esa. Es la forma de dar una IP fija, que se ve en la sección siguiente.

**4. Un servidor DHCP aparte.** En algunas redes IPoE el BNG no reparte: hace de **agente de retransmisión** (*relay agent*) y pasa el pedido a un servidor DHCP central del operador, que tiene todos los pools en un solo lugar. Servidores de código abierto como **Kea**, de la fundación sin fines de lucro ISC, son un ejemplo público de esa pieza. A cambio de centralizar, se agrega un equipo más del que depende cada conexión.

*Diagrama: **Quién decide la dirección de Elena.** Cuatro participantes: el router de la casa 14 (la HGU), la OLT, el BNG y RADIUS; el tiempo corre hacia abajo. ① El router pide una dirección con un DHCP Discover. ② La OLT le agrega la opción 82 con el circuito `OLT-NORTE-1 xpon 0/5/3:1` y lo sube. ③ El BNG pregunta a RADIUS con un Access-Request por esa línea. ④ RADIUS acepta y en el Access-Accept manda el perfil y el atributo `Framed-Pool = ACACIAS-CGN` (si fuera una IP fija, mandaría `Framed-IP-Address`). ⑤ El BNG toma la `100.64.12.37` de ese pool, sin mandar ningún mensaje. ⑥ y ⑦ El BNG la ofrece y el router la pide (Offer y Request). ⑧ El BNG confirma con un Ack. ⑨ El BNG avisa a RADIUS con un Accounting-Start que lleva la dirección entregada. Azul: DHCP; rosado: RADIUS.* ([ver el diagrama](https://aaramirez.github.io/bng/07-asignacion-de-ip.html#07-diagrama-2))

El paso ⑨ es el que más importa después. Aunque la dirección haya salido de un pool local y RADIUS no la haya elegido, el BNG la informa en la **contabilidad** (*accounting*): el registro de inicio de la sesión dice «la sesión de la línea `0/5/3:1` recibió `100.64.12.37` a las 9:14». Con esos registros se responde, meses después, quién tenía una dirección a una hora dada, y por eso deben guardarse con la hora exacta.

Estos son los atributos de RADIUS que tienen que ver con direcciones. Cada uno viaja como un número; los nombres son para las personas.

| Atributo | Número | Qué le dice al BNG | Ejemplo |
|---|---|---|---|
| `Framed-IP-Address` | 8 | La dirección IPv4 exacta | `198.51.100.25` |
| `Framed-Pool` | 88 | De qué pool IPv4 sacarla | `ACACIAS-CGN` |
| `Framed-IPv6-Prefix` | 97 | El prefijo del enlace con la casa | `2001:db8:12ff:14::/64` |
| `Framed-IPv6-Pool` | 100 | De qué pool sacar ese prefijo | `NORTE1-WAN6` |
| `Delegated-IPv6-Prefix` | 123 | El bloque para la red de la casa | `2001:db8:1200:3100::/56` |
| `Delegated-IPv6-Prefix-Pool` | 171 | De qué pool sacar ese bloque | `NORTE1-PD` |

Cómo viaja cada atributo por dentro del paquete de RADIUS es materia del curso [RADIUS y AAA](https://aaramirez.github.io/radius-y-aaa/temario.html); el capítulo 5 de este curso cuenta qué pide el BNG y qué hace con la respuesta.

## La IP fija como producto

La dirección que recibe Elena puede cambiar cada vez que su router se reconecta, y para navegar da igual. Pero hay clientes que necesitan **ser encontrados**: una empresa con un servidor de correo, un consultorio que entra de forma remota a su sistema, una casa con cámaras que se miran desde el celular, un local con un sistema de cobro que exige una dirección conocida. Para ellos existe la **IP fija** (*static IP*): una dirección pública que se reserva para un cliente y se le da siempre la misma.

Desde el BNG, la IP fija es la tercera manera de la sección anterior: RADIUS manda `Framed-IP-Address = 198.51.100.25` y el BNG la entrega. Lo que la convierte en producto, y en un producto caro, es todo lo que hay alrededor:

- **Sale de un bloque aparte.** Las fijas de Fibra Ejemplo viven en `198.51.100.0/25`, fuera de todos los pools dinámicos. Si una fija estuviera dentro de un pool, tarde o temprano el BNG se la prestaría a otro cliente, y habría dos casas con la misma dirección.
- **Tiene que llegar a donde esté el cliente.** Si el cliente de la `198.51.100.25` se conecta a `BNG-NORTE-1`, ese BNG tiene que anunciar al core una ruta para esa dirección sola, un `/32`. Y si un día `BNG-NORTE-1` falla y el cliente entra por `BNG-NORTE-2`, el segundo tiene que poder anunciarla también. Cada fija es una excepción a la sumarización, y por eso se cuidan una por una.
- **Se lleva en un inventario.** Quién tiene cada fija, desde cuándo y para qué se registra en un sistema de **IPAM** (*IP Address Management*, gestión de direcciones IP). Herramientas de código abierto como NetBox o phpIPAM son ejemplos públicos. El alta, la baja y el cobro de la fija los maneja el negocio, en el curso de [BSS](https://aaramirez.github.io/bss/temario.html).
- **Suele llevar su nombre.** Muchas empresas piden que su dirección tenga un **registro inverso** en el **DNS** (*Domain Name System*, sistema de nombres de dominio), el que va de dirección a nombre, por ejemplo que `198.51.100.25` responda como `correo.example.com`.

Entre la dirección compartida y la fija hay un escalón intermedio que algunos operadores venden: la **IP pública dinámica**. Es pública, no pasa por el CGNAT, pero sale de un pool, por ejemplo `198.51.100.128/25`, y puede cambiar al reconectarse. Alcanza para los juegos en línea o para abrir un puerto a una cámara con un servicio de nombre dinámico, y cuesta menos que una fija.

*Diagrama: **Tres tipos de dirección para un cliente.** Una tabla con tres columnas: compartida detrás de CGNAT, pública dinámica y fija. Cada fila responde una pregunta: de qué bloque sale (`100.64.12.0/22`, `198.51.100.128/25`, `198.51.100.0/25`), quién la elige (el BNG, el BNG, RADIUS), qué atributo manda RADIUS (ninguno o `Framed-Pool`, `Framed-Pool`, `Framed-IP-Address`), si cambia al reconectar (sí, sí, no), si se puede llegar a la casa desde afuera (no, sí, sí), cuántas direcciones públicas gasta (una por cada 63 clientes, una por cliente conectado, una por cliente aunque esté apagado) y cuántas rutas agrega al core (ninguna, ninguna, una). La última fila resume para quién es cada una.* ([ver el diagrama](https://aaramirez.github.io/bng/07-asignacion-de-ip.html#07-diagrama-3))

En IPv6 la fija tiene su equivalente: un prefijo que no cambia, que RADIUS manda con `Delegated-IPv6-Prefix`. Como en IPv6 no hay escasez, lo razonable es que **todos** los clientes tengan su prefijo estable, como se verá más abajo.

## El pool que se llena: qué pasa con el cliente que ya no cabe

Volvamos al lunes de los once reclamos. ¿Qué vive la casa que llega cuando el pool ya no tiene direcciones, la número doscientos cincuenta y tantos de un `/24`?

**En IPoE**, el router manda su DHCP Discover, el BNG lo recibe, RADIUS lo autoriza… y el BNG no tiene qué ofrecer. DHCP para IPv4 no tiene un mensaje para rechazar un Discover: el BNG simplemente no manda el Offer. El router espera y vuelve a intentar, cada vez con más pausa. Mientras tanto, su lado **WAN** (*Wide Area Network*, red de área amplia: el lado que mira al operador) queda vacío o, en algunos equipos, con una dirección `169.254.x.x`, la que un equipo se pone a sí mismo cuando nadie le da una, y la luz de Internet de la ONT queda apagada o en rojo. Los equipos de la casa siguen recibiendo su dirección `192.168.x.x` de la HGU, y por eso el Wi-Fi «anda».

**En PPPoE** es peor, porque falla tarde. El descubrimiento funciona, la clave es correcta, RADIUS acepta… y en la etapa de **IPCP** (*IP Control Protocol*, protocolo de control de IP), la que entrega la dirección, el BNG no tiene ninguna. La sesión se cierra. El router vuelve a empezar desde el principio, y cada intento le cuesta al BNG y a RADIUS una autenticación completa. Cien clientes así son un pequeño ataque contra el propio operador.

En los dos casos, el cliente ve lo mismo que vieron los once del lunes: luz verde y nada de Internet. Por eso un pool lleno es tan engañoso para quien atiende: todo lo que se mira primero está bien.

> **Laboratorio interactivo: Llena el pool**
>
> Imagina que Las Acacias recibiera direcciones públicas, como los barrios antiguos de la ciudad. Empieza con un pool público de 62 direcciones, la mitad del `198.51.100.128/25`, y conecta clientes con el deslizador o de a uno. Mira cómo se ocupan los lugares, cuándo salta la alarma y qué le pasa al cliente que ya no cabe. Después agrega un segundo bloque, o pasa los clientes a CGNAT, y mira cuántos entran y cuántas direcciones públicas hacen falta.
>
> El pool público es hipotético, la mitad alta del bloque de documentación 198.51.100.0/24 (198.51.100.128/25, partido en dos /26); las IP fijas del capítulo están en la mitad baja. El CGNAT sale por 203.0.113.0/24. Con PPPoE o IPoE sin numerar, el BNG puede usar casi todo el bloque; aquí se reservan la primera y la última de cada uno.
>
> Se usa en la página: https://aaramirez.github.io/bng/07-asignacion-de-ip.html#07-lab-1

### Cómo se evita

Un pool que se llena casi nunca es una sorpresa: crece a la velocidad de las ventas. Lo que falla es que nadie lo mire. Las defensas habituales son cuatro.

- **Alarmas por umbral.** El BNG cuenta las direcciones libres de cada pool y avisa al 80 % y al 90 % de uso. Las alarmas llegan al sistema de monitoreo de la red, que está en el curso de [NMS](https://aaramirez.github.io/nms/temario.html). El capítulo 11 muestra este indicador en el tablero diario.
- **Pools encadenados.** Muchos BNG permiten decir «cuando se acabe este pool, sigue con aquel». Así un bloque nuevo entra sin tocar a los clientes que ya están. Fue lo que hizo Fibra Ejemplo el lunes: encadenó `100.64.13.0/24` y los dos siguientes, y el pool de Las Acacias pasó a ser el `/22` de hoy.
- **Concesiones más cortas.** En IPoE, una dirección de un cliente que se fue queda ocupada hasta que vence la concesión. Con concesiones de una semana, un barrio con mucha rotación tiene muchas direcciones «fantasma». Con la de una hora de Fibra Ejemplo se recuperan pronto, a cambio de más renovaciones.
- **Reservar lugar para el respaldo.** Si `BNG-NORTE-1` cae, sus clientes pasan a `BNG-NORTE-2`. Sin espejo de sesiones, reconectan y el segundo necesita direcciones para ellos: un pool dimensionado solo para el día normal se llena la noche de la falla. Con espejo, como en Fibra Ejemplo, el gemelo ya tiene copiadas las sesiones y anuncia el bloque del otro, así que nadie cambia de dirección. El capítulo 10 cuenta cómo se arma ese par.

Y hay una salida de fondo para las direcciones públicas: dejar de dar una a cada cliente. Por eso Las Acacias nació con direcciones compartidas detrás de CGNAT, y por eso, en paralelo, recibe IPv6.

## IPv6 en la sesión: un prefijo para toda la casa

IPv6 usa direcciones de 128 bits en lugar de 32: tantas que la escasez deja de existir. Cómo se escriben y por qué sobran está en el capítulo 5 de [Cómo funciona un telco](https://aaramirez.github.io/telco/05-ip.html). Aquí importa lo que cambia para el BNG.

> **Imagínalo así.** Con IPv4, el BNG le da a la casa un número de puerta, y el router de la casa se las arregla para que todos sus equipos salgan por esa puerta. Con IPv6, el BNG le entrega a la casa una calle entera, con 256 cuadras numeradas. El router pone a cada red de la casa en su propia cuadra, la de la familia, la de invitados, la de las cámaras, y cada equipo tiene su propia dirección, visible desde afuera, sin compartir puerta con nadie.

En la práctica, el router de Elena recibe dos cosas del BNG:

1. **Un prefijo para el enlace WAN**, un `/64`, el tramo entre el router y el BNG. De ahí sale la dirección del propio router en ese enlace, por ejemplo dentro de `2001:db8:12ff:14::/64`, que sale del bloque `2001:db8:12ff::/48` que `BNG-NORTE-1` reserva para los enlaces WAN. Algunos operadores ni siquiera dan este prefijo y dejan el enlace solo con las direcciones locales que cada equipo se pone a sí mismo.
2. **Un prefijo delegado para la casa**, un `/56`: `2001:db8:1200:3100::/56`. Eso se llama **delegación de prefijo** (*prefix delegation*), y se pide con **DHCPv6-PD** (*DHCPv6 Prefix Delegation*, delegación de prefijo por DHCP para IPv6), hoy definido en la [RFC 8415](https://www.rfc-editor.org/rfc/rfc8415).

Con el `/56`, el router arma sus redes. Cada red de una casa es un `/64`, y entre `/56` y `/64` hay 8 bits: 256 redes posibles. La red principal puede ser `2001:db8:1200:3100::/64`, la de invitados `2001:db8:1200:3101::/64`, y así hasta la `31ff`. Dentro de cada red, los equipos arman su propia dirección con el prefijo que les anuncia el router, un mecanismo que se llama **SLAAC** (*Stateless Address Autoconfiguration*, autoconfiguración de direcciones sin estado). Ni el router ni el BNG tienen que llevar la cuenta de cada celular.

*Diagrama: **IPv6 en la sesión de Elena.** Tres participantes: los equipos de la casa, el router de la casa 14 (la HGU) y el BNG; el tiempo corre hacia abajo. ① El router pregunta si hay un router en el enlace WAN (Router Solicitation). ② El BNG responde con un anuncio (Router Advertisement) que dice «pide tus datos por DHCPv6». ③ El router manda un Solicit que pide dos cosas: una dirección para su WAN, en la opción **IA_NA** (*Identity Association for Non-temporary Addresses*, pedido de direcciones no temporales), y un prefijo para la casa, en la opción **IA_PD** (*Identity Association for Prefix Delegation*, pedido de prefijo delegado). ④ El BNG ofrece (Advertise). ⑤ El router pide (Request). ⑥ El BNG confirma (Reply) con la dirección WAN y el prefijo `2001:db8:1200:3100::/56`. ⑦ El router parte el `/56` en redes `/64`, sin mandar ningún mensaje. ⑧ Anuncia a la red de la casa el prefijo `2001:db8:1200:3100::/64`. ⑨ Cada equipo arma su dirección con ese prefijo. Las líneas punteadas son anuncios de **ICMPv6** (*Internet Control Message Protocol for IPv6*, protocolo de mensajes de control de Internet para IPv6); las llenas, DHCPv6. A la derecha, las fases: en la última el BNG ya no participa.* ([ver el diagrama](https://aaramirez.github.io/bng/07-asignacion-de-ip.html#07-diagrama-4))

Dos detalles según el tipo de sesión. **Con IPoE**, la OLT hace con DHCPv6 lo mismo que hace con DHCP: agrega la identificación de la línea, ahora en las opciones *Interface-ID* (18) y *Remote-ID* (37), actuando como **LDRA** (*Lightweight DHCPv6 Relay Agent*, agente de retransmisión ligero de DHCPv6, [RFC 6221](https://www.rfc-editor.org/rfc/rfc6221)). Así el BNG sabe que el Solicit viene de la casa 14. **Con PPPoE**, como en los barrios antiguos (si Elena viviera en uno, entraría con un usuario como `lparedes@fibraejemplo`), la etapa **IPv6CP** (*IPv6 Control Protocol*, protocolo de control de IPv6) de la sesión solo acuerda los identificadores locales del enlace; el prefijo llega después, por DHCPv6, dentro de la misma sesión PPP.

### Cuánto darle a cada casa y que no cambie

¿Por qué un `/56` y no un `/64`? Porque con un solo `/64` la casa tiene una sola red: el router no puede separar a los invitados ni a las cámaras en su propia red. La guía RIPE-690, que escribieron operadores europeos y se usa como referencia en todo el mundo, recomienda dar a los hogares un `/56` o un `/48`, nunca un `/64` solo. Y alcanza: el `2001:db8:1200::/40` de `BNG-NORTE-1` contiene 65.536 bloques `/56`, de sobra para sus cincuenta mil clientes.

*Diagrama: **Una dirección IPv6 de la casa 14, tramo por tramo.** Arriba, los 128 bits de la dirección en una barra, con sus cifras hexadecimales. Cada color es un tramo que decide alguien distinto: los primeros 32 bits (`2001:db8`) son del operador; los 8 siguientes (`12`) eligen a `BNG-NORTE-1`; los 16 siguientes (`0031`) son la casa de Elena, y hasta ahí llega el `/56` que delega el BNG; los 8 siguientes, de `00` a `ff`, numeran las redes de la casa; los últimos 64 los arma cada equipo. Abajo, las 256 redes `/64` de la casa: cuatro en uso y 252 libres.* ([ver el diagrama](https://aaramirez.github.io/bng/07-asignacion-de-ip.html#07-diagrama-5))

La misma guía insiste en otra cosa: que el prefijo de cada casa **no cambie** cuando el router se reconecta. Con IPv4 a nadie le importa que la dirección cambie, porque el **NAT** (*Network Address Translation*, traducción de direcciones) de la casa la esconde. Con IPv6, el prefijo está en la dirección de cada equipo de la casa: si cambia, cambian todas, y se rompen las reglas del cortafuegos de la casa, los accesos a la impresora o a la cámara y cualquier cosa que haya guardado una dirección. En el BNG, un prefijo estable se logra de dos maneras: que RADIUS mande siempre el mismo con `Delegated-IPv6-Prefix`, o que el BNG recuerde qué prefijo tenía cada línea.

> **Laboratorio interactivo: IPv6 en la casa**
>
> Elige qué tamaño de prefijo le da el BNG a la casa de Elena y qué redes quiere tener adentro: la principal, la de invitados, la de cámaras y la de la oficina. Mira cómo se parte el prefijo, qué dirección toma cada equipo y cuántas redes sobran. Después reconecta la sesión con prefijo estable y sin él, y mira qué cambia en la casa.
>
> El bloque del BNG es 2001:db8:1200::/40, como en el capítulo. Las segundas mitades de las direcciones son de ejemplo: cada equipo arma la suya.
>
> Se usa en la página: https://aaramirez.github.io/bng/07-asignacion-de-ip.html#07-lab-2

### Práctica (en la terminal): Mira el prefijo que recibió tu casa

Tu computadora arma su dirección IPv6 con el prefijo que le anuncia el router, y ese prefijo es un pedazo del que el BNG de tu operador le delegó al router. Solo vas a mirar.

```
# Windows (PowerShell)
Get-NetIPAddress -AddressFamily IPv6 | Select-Object IPAddress, PrefixLength, PrefixOrigin, SuffixOrigin

# macOS
ifconfig en0 | grep inet6

# Linux
ip -6 addr show scope global
```

1. Busca las direcciones que empiezan con `2` o `3`: son las globales, las que se ven desde Internet. Las que empiezan con `fe80` son locales del enlace y no salen de tu red.
2. Toma los cuatro primeros grupos de una dirección global: ese es el `/64` de tu red.
3. En Windows, mira las columnas `PrefixOrigin` (de dónde salió el prefijo) y `SuffixOrigin` (cómo armó la segunda mitad tu computadora).
4. Si tienes el dato, compara los primeros grupos con los de un vecino o con los del celular conectado al mismo Wi-Fi: dentro de la casa todos comparten el `/64`.

**Qué observar:** si ves direcciones globales, tu operador te da IPv6, y tu router recibió un bloque del BNG por delegación de prefijo. En Windows, `PrefixOrigin` dirá `RouterAdvertisement`: el prefijo lo anunció el router, como en el paso ⑧ del diagrama. Es normal ver dos o más direcciones globales con el mismo prefijo y distinta segunda mitad. Si solo aparecen direcciones `fe80`, tu conexión no tiene IPv6, o tu router no lo tiene activado. Con una **VPN** (*Virtual Private Network*, red privada virtual) encendida puedes ver las direcciones de la VPN.

## Doble pila: IPv4 e IPv6 en la misma sesión

Ningún operador puede apagar IPv4: todavía hay sitios, juegos y equipos que solo hablan IPv4. Lo que se hace es dar las dos versiones a la vez, lo que se llama **doble pila** (*dual stack*). Elena tiene la `100.64.12.37` y el `2001:db8:1200:3100::/56` al mismo tiempo, y cada aplicación usa la que le conviene.

Para el BNG, eso significa que una sesión tiene dos «familias» de direcciones, pero sigue siendo **una sola sesión**, de un solo cliente, con un solo plan:

- **Con PPPoE**, dentro de la misma sesión corren en paralelo IPCP, que entrega la dirección IPv4, e IPv6CP seguido de DHCPv6, que entrega el prefijo.
- **Con IPoE**, el router hace dos conversaciones, una de DHCP y otra de DHCPv6. El BNG las une en un solo suscriptor porque las dos llegan por la misma línea, con la misma identificación que puso la OLT.
- **RADIUS** autoriza una vez y manda todo junto: el pool IPv4 y el pool o el prefijo IPv6.
- **La contabilidad** cuenta por separado los datos de cada familia, así el operador sabe qué parte del tráfico ya va por IPv6.
- **La velocidad** es una sola: el plan de 500 Mbps de Elena es la suma de lo que pasa por IPv4 y por IPv6, no 500 por cada una. El capítulo 8 muestra cómo se arma esa cola única por cliente.

¿Quién elige entre IPv4 e IPv6? El equipo de la casa: los navegadores prueban las dos casi a la vez, con una pequeña ventaja para IPv6, y se quedan con la que responde primero (la técnica **Happy Eyeballs**, «ojos felices», de la [RFC 8305](https://www.rfc-editor.org/rfc/rfc8305)). Como los sitios de video, las redes sociales y los buscadores responden por IPv6, buena parte del tráfico de una casa con doble pila ya no usa IPv4.

Eso tiene una consecuencia directa para el operador: **lo que va por IPv6 no pasa por el CGNAT.** Cada video que se ve por IPv6 es un flujo menos que traducir, puertos que no se gastan y registros que no hay que guardar. Por eso activar IPv6 es también la forma más barata de alargar la vida del CGNAT, como se verá en el capítulo 9.

El paso siguiente, que algunos operadores móviles ya dieron, es que el acceso sea **solo IPv6** y que IPv4 viaje como un servicio encima, con mecanismos de transición que meten el IPv4 en túneles o lo traducen. En las redes de fibra de la región la doble pila sigue siendo lo más común, y lo será por años.

> **Un caso real.** Un operador FTTH de la región activó IPv6 en sus BNG con delegación de prefijo, pero sin prefijos estables: cada vez que un router se reconectaba, recibía un `/56` distinto del pool. Semanas después llegaron reclamos difíciles de entender: impresoras que «desaparecían», cámaras que dejaban de verse desde el celular, una pequeña oficina cuyo acceso remoto fallaba cada vez que se cortaba la luz. Todos tenían reglas que apuntaban a direcciones IPv6 que habían cambiado. La solución fue que el BNG recordara el prefijo de cada línea y lo volviera a entregar al reconectarse. La lección que repiten: en IPv6 el prefijo es parte de la dirección de cada equipo de la casa, y cambiarlo es como cambiarle el nombre a la calle.

> **En la práctica.** Ante un «conecta pero no navega», la dirección WAN del router dice mucho en una sola mirada, y atención puede pedírsela al cliente o verla en el sistema de gestión remota. Si está vacía, en `0.0.0.0` o en `169.254.x.x`, el router no recibió dirección: puede ser un pool lleno, y vale la pena mirar el tablero antes de mandar un técnico. Si empieza con `100.64` a `100.127`, el cliente está detrás de CGNAT: navega, pero no puede recibir conexiones desde afuera. Si un cliente con IP fija dice que su cámara no se ve, lo primero es confirmar en la contabilidad que la sesión recibió la dirección que figura en su contrato.

La regla con la que Fibra Ejemplo planifica sus direcciones, y con la que cierra este capítulo, es esta: **cada sesión recibe su dirección de un pool que hay que planificar; IPv6 resuelve la escasez, pero convive años con IPv4.**

### Pruébate

- **¿Por qué cada BNG tiene sus propios bloques de direcciones en lugar de sacar todos de una bolsa común?**
  Respuesta: Para poder anunciar al core una sola ruta por bloque (sumarización). Si las direcciones de un BNG estuvieran mezcladas con las de otros, el core tendría que aprender una ruta por cliente.
- **¿Cuál es la diferencia entre los atributos `Framed-Pool` y `Framed-IP-Address`?**
  Respuesta: `Framed-Pool` le dice al BNG de qué pool sacar una dirección libre; `Framed-IP-Address` le dice la dirección exacta que debe entregar, que es como se da una IP fija.
- **¿Por qué las IP fijas tienen que estar fuera de los pools dinámicos?**
  Respuesta: Porque si una fija estuviera dentro de un pool, el BNG podría prestársela a otro cliente, y habría dos casas con la misma dirección.
- **Un cliente PPPoE se autentica bien pero su sesión se cierra enseguida, una y otra vez, y el pool está al 100 %. ¿En qué etapa falla?**
  Respuesta: En IPCP, la etapa que entrega la dirección IPv4: el BNG no tiene una libre, cierra la sesión y el router vuelve a empezar, con una autenticación completa en cada intento.
- **¿Cuántas redes `/64` puede armar una casa que recibe un `/56`? ¿Y una que recibe un `/64`?**
  Respuesta: Con un `/56`, 256 redes (8 bits de diferencia). Con un `/64`, una sola, así que no puede separar invitados, cámaras u oficina.
- **En una sesión con doble pila y plan de 500 Mbps, ¿cuánto puede usar el cliente por IPv4 y cuánto por IPv6?**
  Respuesta: 500 Mbps en total, sumando las dos: es una sola sesión con un solo plan y una sola cola.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Antes de 2012 no existía `100.64.0.0/10`: ¿qué direcciones usaban los operadores detrás de su CGNAT y qué problemas les trajo usar direcciones privadas o ajenas?
   Pista: busca la introducción de la [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598) y «squat space carrier-grade NAT».
2. ¿Cómo se compran y venden bloques IPv4 entre empresas, y cuánto cuesta hoy una dirección en ese mercado?
   Pista: busca «LACNIC transferencias IPv4» y «IPv4 market price».
3. ¿Qué son las direcciones temporales de privacidad de IPv6 y por qué tu computadora cambia de dirección cada cierto tiempo?
   Pista: busca la [RFC 8981](https://www.rfc-editor.org/rfc/rfc8981).
4. ¿Por qué algunos servidores de correo rechazan mensajes que vienen de direcciones sin registro inverso?
   Pista: busca «reverse DNS PTR correo rechazo».
5. ¿Cómo funcionan DS-Lite y 464XLAT, y por qué los operadores móviles los adoptaron antes que los de fibra?
   Pista: busca «DS-Lite [RFC 6333](https://www.rfc-editor.org/rfc/rfc6333)» y «464XLAT [RFC 6877](https://www.rfc-editor.org/rfc/rfc6877)».

### Para saber más

- [IP: direcciones, subredes, ARP, NAT e IPv6, capítulo 5 de Cómo funciona un telco](https://aaramirez.github.io/telco/05-ip.html) · lectura
- [RIPE-690: Best Current Operational Practice for Operators, IPv6 prefix assignment for end-users (inglés)](https://www.ripe.net/publications/docs/ripe-690/) · guía
- [RFC 8415: Dynamic Host Configuration Protocol for IPv6 (inglés)](https://www.rfc-editor.org/rfc/rfc8415) · norma
- [RFC 6911: RADIUS Attributes for IPv6 Access Networks (inglés)](https://www.rfc-editor.org/rfc/rfc6911) · norma
- [Registro de atributos de RADIUS (IANA, inglés)](https://www.iana.org/assignments/radius-types) · referencia
