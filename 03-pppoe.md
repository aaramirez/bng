---
titulo: "PPPoE: la sesión con usuario y clave, paso a paso"
curso: "BNG: la puerta de banda ancha"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/bng/03-pppoe.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# PPPoE: la sesión con usuario y clave, paso a paso

*Antes de navegar, la ONT y el BNG tienen una conversación de una veintena de mensajes: se buscan, se ponen de acuerdo, se identifican y se reparten una dirección. Este capítulo abre esa conversación mensaje por mensaje y muestra que el punto donde se detiene dice cuál es la falla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/03-pppoe.html.

Lunes por la mañana en el centro de operaciones de Fibra Ejemplo, el operador ficticio de este curso. Un cliente de un barrio antiguo reclama: «Cambié el router y no tengo Internet». El **router** (enrutador) es el equipo que reparte la conexión entre los aparatos de la casa. La **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a las casas de la zona, ve en línea la **ONT** (*Optical Network Terminal*, terminal de red óptica), la caja de fibra del cliente. En el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo de la central que reconoce a cada cliente, tres líneas se repiten cada pocos segundos: «PADI recibido», «PADO enviado», «autenticación rechazada». Al técnico no le hace falta más: la clave del router nuevo está mal escrita.

En Las Acacias, el barrio de ejemplo del curso, los clientes se conectan con IPoE, sin usuario ni clave (capítulo 4). Pero los barrios antiguos siguen con **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet): la ONT se presenta ante el BNG con un usuario y una clave, como en los tiempos del módem telefónico.

Para seguir con la clienta de todo el curso, imagina que la casa de Elena Paredes estuviera en uno de esos barrios antiguos y no en la casa 14 de Las Acacias. Su ONT tendría guardado el usuario `lparedes@fibraejemplo` y una clave, y cada vez que se enciende abriría una sesión con el BNG. Este capítulo recorre esa sesión de punta a punta.

## La llamada a una central

> **Imagínalo así.** Piensa en una llamada a la línea general de una empresa. Preguntas «¿hay alguien?» y suena en varias mesas a la vez. Contesta una operadora: «Central Norte, le habla Teresa». Le pides que te atienda ella y te da un número de caso. Antes de entrar en tema, acuerdan las reglas: en qué idioma hablan y qué tan largas pueden ser las frases. Después te pide tu nombre y un dato que solo tú sabes, y lo verifica. Recién entonces te dice con qué extensión te van a ubicar. De vez en cuando pregunta «¿sigue ahí?», y al final los dos dicen «hasta luego» y cuelgan.

Una sesión PPPoE es esa llamada, con cuatro etapas fijas y siempre en el mismo orden:

1. **Descubrimiento** (*discovery*): la ONT busca quién la atiende y el BNG le da un número de sesión.
2. **Acuerdo del enlace**: los dos fijan las reglas con **LCP** (*Link Control Protocol*, protocolo de control del enlace).
3. **Autenticación** (*authentication*): la ONT se identifica y el BNG lo consulta con **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios por marcación), el servidor que sabe quién es cliente y qué plan tiene.
4. **Dirección**: el BNG le entrega a la ONT su **dirección IP** (*Internet Protocol address*, dirección del protocolo de Internet), el número con que se la ubica en la red, y sus servidores **DNS** (*Domain Name System*, sistema de nombres de dominio), los que traducen nombres de sitios a direcciones.

**PPP** (*Point-to-Point Protocol*, protocolo punto a punto) es el protocolo con el que los módems de los años noventa abrían una conexión con usuario y clave. PPPoE, definido en la **[RFC 2516](https://www.rfc-editor.org/rfc/rfc2516)** de 1999, lo mete dentro de tramas **Ethernet**, la norma de las redes locales cableadas (IEEE 802.3) que también usa la agregación entre las OLT y el BNG. Así los operadores conservaron todo lo que tenían armado para el módem (usuarios, claves, RADIUS) cuando llegó la banda ancha.

*Diagrama: **Una sesión PPPoE completa.** Tres participantes: la ONT, el BNG y el servidor RADIUS; el tiempo corre hacia abajo. En el descubrimiento (① a ④) la ONT busca un BNG con un PADI, el BNG se ofrece con un PADO, la ONT lo elige con un PADR y el BNG le da un número de sesión con el PADS. En el acuerdo (⑤) negocian las reglas con LCP. En la autenticación (⑥ a ⑩) el BNG desafía a la ONT, la ONT responde, el BNG le pregunta a RADIUS y, con el sí, le avisa a la ONT. En la dirección (⑪ y ⑫) IPCP entrega la dirección y los DNS, y al final (⑬) el BNG avisa a RADIUS que la sesión empezó. Flechas verdes: la conversación entre la casa y el BNG (capa de enlace); rosadas: la consulta a RADIUS (capa de aplicación).* ([ver el diagrama](https://aaramirez.github.io/bng/03-pppoe.html#03-diagrama-1))

## El descubrimiento: PADI, PADO, PADR y PADS

Cuando la ONT se enciende, no sabe dónde está el BNG. Solo sabe que está en una red Ethernet, la que le arma la OLT con sus **VLAN** (*Virtual Local Area Network*, red de área local virtual), las etiquetas que separan el tráfico de cada cliente (el curso de [OLT](https://aaramirez.github.io/olt/temario.html) las explica). Así que hace lo que haría cualquiera en un cuarto oscuro: pregunta en voz alta.

El descubrimiento son cuatro mensajes. Todos empiezan con **PAD** (*PPPoE Active Discovery*, descubrimiento activo de PPPoE) y viajan en tramas Ethernet de un **tipo** (*EtherType*) propio, el `0x8863`.

1. **PADI** (*Initiation*, inicio). La ONT manda una **difusión** (*broadcast*), un mensaje a todos los equipos de su VLAN, a la dirección física `ff:ff:ff:ff:ff:ff`: «busco quien me dé servicio de Internet».
2. **PADO** (*Offer*, oferta). Cada BNG que puede atenderla contesta a la dirección física de la ONT. Se presenta con su nombre (*AC-Name*, nombre del concentrador de acceso, como llama la norma al BNG) y agrega una **cookie** (*AC-Cookie*), un dato que la ONT debe devolverle y que lo protege de pedidos falsos.
3. **PADR** (*Request*, pedido). La ONT elige uno, normalmente el primero que llegó, y le pide la sesión a él solo, devolviéndole su cookie.
4. **PADS** (*Session-confirmation*, confirmación de sesión). El BNG acepta y le asigna un **número de sesión** (*Session ID*) de 16 bits, que llevará cada trama de esa conversación.

Desde el PADS, las tramas cambian al tipo `0x8864`, el de la etapa de sesión, y adentro viaja PPP. A la ONT de Elena le respondió `BNG-NORTE-1` y le asignó la sesión `0x1A2B`: la dirección física de la ONT y ese número identifican su conversación entre los miles que atiende el BNG.

Mientras el PADI y el PADR suben por la OLT, ella les agrega una etiqueta con la **identificación de la línea**: el nombre de la OLT y el puerto de la casa. La ONT no la ve ni la puede falsificar, y el BNG la usa para saber de qué casa viene el pedido y atar el usuario a esa línea. Esa función de la OLT, el **agente intermedio PPPoE** (*PPPoE Intermediate Agent*), está en el capítulo de seguridad del curso de [OLT](https://aaramirez.github.io/olt/10-seguridad-del-acceso.html).

### Cuando contestan dos BNG

En la central Norte hay dos BNG, `BNG-NORTE-1` y `BNG-NORTE-2`, y los dos escuchan la misma red. Para que no compitan, el segundo se configura con una pequeña demora antes de mandar su PADO (en la jerga, *PADO delay*). La ONT elige al primero que llega, casi siempre `BNG-NORTE-1`. Si ese BNG se cae, su PADO deja de llegar y la ONT se queda con el único que contesta. El reparto de clientes entre varios BNG es tema del capítulo 10.

*Diagrama: **El descubrimiento con dos BNG.** Tres participantes: la ONT, `BNG-NORTE-1` y `BNG-NORTE-2`. ① La ONT manda un PADI a todos y llega a los dos BNG. ② `BNG-NORTE-1` contesta enseguida con su PADO. ③ `BNG-NORTE-2` contesta unos milisegundos después, por su demora, y la ONT ya no lo toma en cuenta. ④ La ONT manda el PADR solo a `BNG-NORTE-1`, con su cookie. ⑤ El BNG confirma con el PADS y la sesión `0x1A2B`. A la izquierda, el tipo de trama: el descubrimiento viaja como `0x8863`; lo que sigue, como `0x8864`.* ([ver el diagrama](https://aaramirez.github.io/bng/03-pppoe.html#03-diagrama-2))

## LCP: ponerse de acuerdo en las reglas del enlace

Ya hay sesión, pero no hay reglas. Ese es el trabajo de LCP, la primera parte de PPP ([RFC 1661](https://www.rfc-editor.org/rfc/rfc1661)). Cada lado manda una propuesta, un **Configure-Request** (pedido de configuración), y el otro contesta con una de tres respuestas: **Configure-Ack** («de acuerdo»), **Configure-Nak** («acepto la opción, pero con este otro valor») o **Configure-Reject** («esa opción no la acepto; quítala»).

Las dos propuestas viajan a la vez, una en cada sentido, y la negociación termina cuando cada lado recibió un Ack. Con PPPoE se negocian casi siempre tres opciones:

- **MRU** (*Maximum Receive Unit*, unidad máxima de recepción): el paquete más grande que cada lado acepta recibir. Con PPPoE es **1492** bytes; más abajo se explica por qué.
- **El protocolo de autenticación**: el BNG dice si quiere que la ONT se identifique con PAP o con CHAP. La ONT puede contestar con un Nak y proponer el otro.
- **El número mágico** (*Magic-Number*): un número al azar que elige cada lado. Si un equipo recibe su propio número, sabe que la línea le está devolviendo sus mensajes («en bucle») y que no hay nadie del otro lado.

Toma unos milisegundos y casi nunca falla.

## La autenticación: PAP y CHAP

Ahora la ONT tiene que decir quién es. PPP ofrece dos formas clásicas.

**PAP** (*Password Authentication Protocol*, protocolo de autenticación por contraseña), de la [RFC 1334](https://www.rfc-editor.org/rfc/rfc1334), es la directa: la ONT manda en un mensaje su usuario y su clave, **tal cual, sin cifrar**, y el BNG contesta con un Ack (aceptado) o un Nak (rechazado).

**CHAP** (*Challenge-Handshake Authentication Protocol*, protocolo de autenticación por desafío), de la [RFC 1994](https://www.rfc-editor.org/rfc/rfc1994), evita que la clave viaje. El BNG manda un **desafío** (*challenge*), un número al azar distinto cada vez. La ONT junta el identificador del mensaje, su clave y el desafío, les aplica **MD5** (*Message Digest 5*, resumen de mensaje 5), una función que convierte cualquier texto en una huella de 16 bytes de la que no se puede volver atrás, y manda solo la huella. Quien conoce la clave hace la misma cuenta y compara. El BNG contesta con un **Success** (éxito) o un **Failure** (falla).

*Diagrama: **PAP y CHAP, lado a lado.** Dos columnas, cada una con la ONT a la izquierda y el BNG a la derecha. En PAP sube un solo mensaje con el usuario `lparedes@fibraejemplo` y la clave legible, y vuelve un Ack. En CHAP baja primero el desafío, sube el usuario con la huella MD5 de «identificador + clave + desafío» y vuelve un Success. Abajo, lo que vería alguien que pudiera leer la línea: con PAP, la clave; con CHAP, una huella que no sirve para la siguiente sesión, porque el desafío cambia.* ([ver el diagrama](https://aaramirez.github.io/bng/03-pppoe.html#03-diagrama-3))

¿Por qué hay operadores que siguen con PAP? Porque el riesgo depende de dónde viaja la clave. Entre la ONT y el BNG, con una VLAN por cliente, nadie más ve esas tramas. Y PAP ayuda del lado del servidor: como RADIUS recibe la clave, puede guardar solo una huella de ella, mientras que con CHAP necesita la clave original para hacer la cuenta.

En los dos casos, **el BNG no decide**. Arma un pedido para RADIUS, un **Access-Request**, con el usuario, la clave o la huella, el puerto por el que entró la sesión y la dirección física de la ONT, y espera. Si RADIUS contesta con un **Access-Accept**, la respuesta trae el plan escrito en **atributos** (*attributes*), pares de nombre y valor: para Elena, `Perfil-Plan = "PLAN-200"` (el atributo de perfil de su marca de BNG) y el pool del que sale su dirección. Si contesta con un **Access-Reject**, el BNG le dice que no a la ONT y cierra. Lo que el BNG pide, recibe y aplica está en el capítulo 5; el protocolo en bytes, en el curso de [RADIUS y AAA](https://aaramirez.github.io/radius-y-aaa/temario.html).

### Práctica (en la terminal): Haz la cuenta de CHAP

Vas a calcular la huella que mandaría la ONT de Elena, con una clave inventada y un desafío de ejemplo. Necesitas Python (viene en macOS y Linux; en Windows se descarga gratis de python.org). La cuenta corre en tu computadora y no se conecta a nada.

```
# Windows
python -c "import hashlib; print(hashlib.md5(bytes([7]) + b'Acacias-2026' + bytes.fromhex('3f9a1c5e7b2d4086a1c3e5f7092b4d6f')).hexdigest())"
python -c "import hashlib; print(hashlib.md5(bytes([7]) + b'acacias-2026' + bytes.fromhex('3f9a1c5e7b2d4086a1c3e5f7092b4d6f')).hexdigest())"

# macOS y Linux
python3 -c "import hashlib; print(hashlib.md5(bytes([7]) + b'Acacias-2026' + bytes.fromhex('3f9a1c5e7b2d4086a1c3e5f7092b4d6f')).hexdigest())"
python3 -c "import hashlib; print(hashlib.md5(bytes([7]) + b'acacias-2026' + bytes.fromhex('3f9a1c5e7b2d4086a1c3e5f7092b4d6f')).hexdigest())"
```

1. El `7` es el identificador del mensaje, `Acacias-2026` la clave y el texto largo, el desafío de 16 bytes que mandó el BNG.
2. Corre el primer comando y anota la huella: 32 caracteres hexadecimales, 16 bytes.
3. Corre el segundo: la misma clave con la primera letra en minúscula.
4. Cambia una cifra del desafío en el primer comando y vuelve a correrlo.

**Qué observar:** el primer comando da `57019db719c69521737d2e608ee0c85f`. Una letra distinta en la clave, o un desafío distinto, cambia la huella por completo. El BNG y RADIUS hacen la misma cuenta y comparan; por la línea solo viaja la huella, que no sirve para la próxima sesión porque el desafío cambia. Hoy MD5 se considera débil para muchos usos, pero la idea es la misma que usan métodos más modernos.

## IPCP e IPv6CP: recibir la dirección

Con la ONT autenticada, falta la dirección. PPP la reparte con unos protocolos que llama **NCP** (*Network Control Protocol*, protocolo de control de la red), uno por tipo de dirección: **IPCP** (*IP Control Protocol*, protocolo de control de IP), de la [RFC 1332](https://www.rfc-editor.org/rfc/rfc1332), para **IPv4** (*Internet Protocol version 4*, la versión clásica, con direcciones de 32 bits), e **IPv6CP** (*IPv6 Control Protocol*, protocolo de control de IPv6), de la [RFC 5072](https://www.rfc-editor.org/rfc/rfc5072), para **IPv6** (*Internet Protocol version 6*, la versión nueva, con direcciones de 128 bits).

IPCP usa el mismo juego de pedidos y respuestas que LCP, con un truco para pedir lo que no se sabe:

1. La ONT manda un Configure-Request con la dirección `0.0.0.0` y los dos DNS en `0.0.0.0`: «no sé qué me toca; dime tú».
2. El BNG contesta con un Configure-Nak con los valores correctos: para Elena, `100.64.12.37` y los DNS `192.0.2.53` y `192.0.2.54`. Las opciones de DNS las agregó la [RFC 1877](https://www.rfc-editor.org/rfc/rfc1877).
3. La ONT repite el pedido con esos valores y el BNG lo acepta con un Ack.

En paralelo, el BNG manda su propio pedido con su dirección del lado del enlace, y la ONT lo acepta. Desde ahí, Elena navega. Su dirección es del rango compartido `100.64.0.0/10`, que el **CGNAT** (*Carrier-Grade NAT*, traducción de direcciones de nivel de operador) traduce a una pública a la salida. De dónde sale la dirección está en el capítulo 7, y el CGNAT en el 9.

**IPv6CP hace menos de lo que parece.** No entrega una dirección IPv6, sino un **identificador de interfaz** (*interface identifier*): la mitad final, de 64 bits, de la dirección con que cada lado habla con el otro por el enlace. Lo demás llega ya dentro de la sesión: el BNG anuncia un prefijo de 64 bits para el enlace y la ONT pide con **DHCPv6** (*Dynamic Host Configuration Protocol for IPv6*, protocolo de configuración dinámica para IPv6) un bloque para toda la casa, la **delegación de prefijo** (*prefix delegation*). Elena recibe el `2001:db8:1200:3100::/56`. El capítulo 7 lo cuenta a fondo.

Al final, el BNG manda a RADIUS un aviso de **contabilidad** (*accounting*), el **Accounting-Request** de inicio: «empezó la sesión de `lparedes@fibraejemplo`, con esta dirección, a esta hora». Ahora míralo de cerca.

> **Laboratorio interactivo: Sesión PPPoE paso a paso**
>
> Elige cómo se autentica la ONT (PAP o CHAP) y si la sesión también pide IPv6. Avanza mensaje por mensaje, desde el PADI hasta la contabilidad, y mira el contenido de cada uno: el tipo de trama, el número de sesión y los campos que importan. Compara qué viaja por la línea con PAP y con CHAP.
>
> Se usa en la página: https://aaramirez.github.io/bng/03-pppoe.html#03-lab-1

### Práctica (en el navegador): Una sesión PPPoE real, en una captura pública

Vas a abrir una captura de la colección pública de **Wireshark**, el analizador de tráfico gratuito y de código abierto, que se descarga sin registro desde [wireshark.org](https://www.wireshark.org/download.html). Es una sesión PPPoE completa de un cliente de **ADSL** (*Asymmetric Digital Subscriber Line*, línea digital asimétrica de abonado, la banda ancha por el cable del teléfono) de un operador europeo, tomada en 2015 del lado de la casa. No capturas nada: solo abres un archivo.

1. Descarga [telecomitalia-pppoe.pcap](https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/telecomitalia-pppoe.pcap), de la página [SampleCaptures](https://wiki.wireshark.org/SampleCaptures), y ábrela con Wireshark (*File* → *Open*).
2. En los cuatro primeros paquetes (PADI, PADO, PADR y PADS), busca en el PADO el nombre del BNG (*AC-Name*) y la cookie, y en el PADS el número de sesión.
3. En los paquetes 5 a 8, busca en el LCP el *Maximum Receive Unit* y el método de autenticación que pide el BNG.
4. Busca el paquete de PAP (*Authenticate-Request*) y mira el usuario y la clave.
5. En IPCP, sigue el pedido con `0.0.0.0`, el Nak con la dirección y los DNS, y el Ack. Mira qué le pasa al pedido de IPv6CP.

**Qué observar:** el MRU es 1492 y el BNG pide PAP. El usuario y la clave se leen tal cual y son iguales para todos los clientes, porque ese operador reconocía a cada uno por la etiqueta de línea que agrega el equipo de acceso, no por la clave. El IPCP sigue el truco de pedir `0.0.0.0` y recibir un Nak. El BNG rechaza IPv6CP con un *Protocol-Reject*: ese servicio todavía no daba IPv6. Del PADI al último Ack pasa menos de un segundo. Después aparecen pares de *Echo-Request* y *Echo-Reply*, que explica la sección siguiente.

## Mantener la sesión viva y cerrarla

Una sesión PPPoE puede durar semanas, con ratos largos sin tráfico, y ni la ONT ni el BNG saben si el otro sigue ahí. Para eso LCP tiene el **Echo-Request** (pedido de eco), «¿sigue ahí?», que el otro contesta con un **Echo-Reply** (respuesta de eco).

En Fibra Ejemplo, el BNG manda un eco cada 30 segundos y, si se pierden tres seguidos, da la sesión por muerta, entre 60 y 90 segundos después de la caída: la borra, libera la dirección y le avisa a RADIUS. La ONT hace lo mismo y, si deja de recibir respuestas, vuelve a empezar con un PADI. Un intervalo corto detecta antes una caída, pero multiplica los mensajes.

Para cerrar bien está el **PADT** (*Terminate*, fin): cualquiera de los dos lo manda y dice «esta sesión terminó». Antes suelen despedirse en PPP con un **Terminate-Request** y un **Terminate-Ack** de LCP. Una sesión se cierra porque el cliente apagó el router, porque los sistemas del negocio ordenaron desconectarla (capítulo 6), porque se agotó un tiempo máximo o porque se cortó la luz en la casa. En el último caso no hay PADT: la ONT se apagó sin despedirse y la sesión queda **colgada** en el BNG hasta que los ecos la descubren.

Al cerrar, el BNG le manda a RADIUS el aviso de fin, con el tiempo conectado, los bytes y el **motivo de cierre** (*terminate cause*), que se leen en el capítulo 11.

## El tamaño de paquete de 1492 y los sitios que no cargan

En Ethernet, el paquete más grande que cabe en una trama es de 1500 bytes: la **MTU** (*Maximum Transmission Unit*, unidad máxima de transmisión). PPPoE mete en esa trama dos cabeceras antes del paquete del cliente: la de PPPoE, de 6 bytes (versión, código, número de sesión y largo), y la de PPP, de 2 (qué protocolo viaja adentro). **1500 − 8 = 1492**.

*Diagrama: **Dónde se van los 8 bytes.** Arriba, una trama de IPoE: cabecera Ethernet con dos etiquetas de VLAN y un paquete IP de hasta 1500 bytes. Abajo, la misma trama con PPPoE: entre la cabecera Ethernet y el paquete aparecen la cabecera PPPoE (6 bytes) y la de PPP (2), y el paquete se achica a 1492. A la derecha, la cuenta para la web: 1492 menos 20 bytes de cabecera IP y 20 de TCP deja 1452 bytes de datos por paquete, el MSS que escribe el BNG.* ([ver el diagrama](https://aaramirez.github.io/bng/03-pppoe.html#03-diagrama-4))

El problema no son los 8 bytes, sino que alguien no se entere. Un servidor de Internet manda paquetes de 1500 bytes hacia Elena; al llegar al BNG, no caben en la sesión. Lo correcto es que el BNG los descarte y avise con un mensaje **ICMP** (*Internet Control Message Protocol*, protocolo de mensajes de control de Internet): «demasiado grande, manda de 1492». Pero hay cortafuegos que bloquean todo ICMP, y el aviso no llega. El servidor sigue mandando paquetes grandes y el BNG sigue descartándolos.

El cliente ve algo desconcertante: **algunos sitios cargan y otros no**. La conexión se abre, porque los primeros paquetes son pequeños, y la página se queda en blanco cuando llegan los grandes.

La solución habitual es el **ajuste del MSS** (*MSS clamping*). **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión), el de las páginas web y casi todo lo demás, anuncia al abrir cada conexión cuántos datos acepta por paquete, el **MSS** (*Maximum Segment Size*, tamaño máximo de segmento). El BNG, o el router de la casa, reescribe ese valor a 1452, y el servidor nunca manda paquetes que no caben. La otra salida es la **[RFC 4638](https://www.rfc-editor.org/rfc/rfc4638)**: si toda la red de acceso acepta tramas de 1508 bytes, la ONT y el BNG negocian un MRU de 1500 y el problema desaparece.

### Práctica (en la terminal): Encuentra la MTU de tu conexión

Vas a mandar unos pocos `ping` a un servidor público, con un tamaño fijo y la marca de «no fragmentar», para encontrar el paquete más grande que pasa entero. Son cuatro mensajes pequeños: no saturan nada.

```
# Windows
ping -f -l 1472 -n 2 1.1.1.1
ping -f -l 1464 -n 2 1.1.1.1
netsh interface ipv4 show subinterfaces

# macOS
ping -D -s 1472 -c 2 1.1.1.1
ping -D -s 1464 -c 2 1.1.1.1
ifconfig | grep mtu

# Linux
ping -M do -s 1472 -c 2 1.1.1.1
ping -M do -s 1464 -c 2 1.1.1.1
ip link | grep mtu
```

1. El número es el tamaño de los datos del `ping`; súmale 28 bytes de cabeceras (20 de IP y 8 de ICMP): 1472 da 1500 y 1464 da 1492.
2. Si el primero responde, tu camino acepta 1500. Si dice que hace falta fragmentar (o *Message too long*), prueba el segundo.
3. Si tampoco pasa, baja de a 10 o 20 bytes hasta encontrar el mayor que responde.
4. El último comando muestra la MTU de cada interfaz de tu computadora.

**Qué observar:** si pasa 1472, tienes 1500 de punta a punta, lo normal con IPoE. Si el mayor es 1464, hay una sesión PPPoE en el camino, casi siempre entre tu router y el BNG. Si es menor, como 1300, hay un túnel en el medio, por ejemplo una **VPN** (*Virtual Private Network*, red privada virtual), que resta sus cabeceras; lo verás en la MTU de alguna interfaz. Si ningún `ping` responde, tu red puede bloquear ICMP y el resultado no dice nada.

## Los errores más comunes

Para diagnosticar sirve la regla del capítulo: **el mensaje donde se detiene la sesión dice cuál es la falla.** Los tres errores más comunes caen en lugares distintos.

**Clave equivocada.** El descubrimiento y el LCP salen bien; la ONT se identifica y RADIUS contesta con un Access-Reject. El BNG le dice que no (un Nak de PAP o un Failure de CHAP), cierra, y la ONT vuelve a intentar unos segundos después, una y otra vez. En el BNG se ve toda la secuencia hasta el rechazo. Causas típicas: un router nuevo configurado a mano, una ONT reemplazada sin credenciales o una clave cambiada en los sistemas y no en el equipo.

**Sin respuesta del BNG.** La ONT manda un PADI y no recibe ningún PADO. Lo repite y, como pide la [RFC 2516](https://www.rfc-editor.org/rfc/rfc2516), duplica cada vez la espera: uno, dos, cuatro, ocho segundos. Lo revelador es lo que **no** hay: en el BNG no queda ningún rastro, porque el PADI nunca llegó. El problema está antes: la VLAN en la OLT, la agregación que no la lleva o la interfaz del BNG que no la atiende.

**Usuario duplicado.** RADIUS suele permitir una sola sesión por usuario; en FreeRADIUS, un servidor RADIUS de código abierto muy usado, esa regla se llama *Simultaneous-Use*. Si ya hay una sesión con `lparedes@fibraejemplo`, rechaza la nueva. Pasa por dos razones. La inocente: se cortó la luz, la ONT se apagó sin PADT y la sesión vieja quedó colgada; la ONT vuelve y es rechazada hasta que los ecos matan la sesión vieja, entre 60 y 90 segundos después del corte. La sospechosa: la misma clave está en otra ONT, en otra casa. Por eso muchos operadores atan el usuario a la línea que informa la OLT.

*Diagrama: **Dónde se detiene, qué falla.** Una escalera de cinco escalones: descubrimiento, LCP, autenticación, dirección y sesión abierta. Debajo de cada uno, la falla que lo detiene y la pista que deja. Sin PADO: la VLAN, la agregación o el BNG, sin rastro en el BNG. LCP sin cerrar: opciones incompatibles, raro. Access-Reject: la clave, el usuario duplicado o la cuenta. Sin dirección: el pool lleno o un perfil sin dirección. Sesión abierta sin navegación: los DNS, el portal de pago o el CGNAT, que son otros capítulos.* ([ver el diagrama](https://aaramirez.github.io/bng/03-pppoe.html#03-diagrama-5))

Rómpela tú mismo y mira dónde se detiene cada vez.

> **Laboratorio interactivo: Rompe la sesión**
>
> Elige qué sale mal: nada, la clave, ningún BNG que conteste o un usuario que ya tiene otra sesión abierta. Aprieta «Conectar» y mira en qué mensaje se detiene la sesión, qué queda en el registro del BNG y qué ve el cliente. Con el usuario duplicado, mueve cuántos segundos pasaron desde el corte de luz y mira cuándo puede volver a entrar.
>
> La ONT se apagó sin mandar PADT. El BNG manda un eco cada 30 segundos y da la sesión vieja por muerta después de 3 ecos sin respuesta. RADIUS permite una sola sesión por usuario.
>
> Se usa en la página: https://aaramirez.github.io/bng/03-pppoe.html#03-lab-2

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región recibía, cada vez que volvía la luz en un sector, una oleada de reclamos de clientes que «no conectaban» durante un par de minutos. El registro de RADIUS lo explicó: las ONT se habían apagado sin despedirse y la regla de una sesión por usuario rechazaba a todos los que volvían. Se resolvió por dos lados: el BNG pasó a reemplazar la sesión vieja cuando llega una nueva desde la misma línea, y se acortó el tiempo de los ecos. La lección: el usuario duplicado no siempre es un fraude; muchas veces es una sesión que nadie cerró.

> **En la práctica.** Ante un cliente PPPoE que no navega con la ONT en línea, la pregunta para el BNG no es «¿tiene sesión?», sino «¿hasta dónde llegó?». Si el BNG no vio ni un PADI, el problema está en la VLAN o en la agregación, y no tiene sentido pedirle al cliente que revise su clave. Si hay rechazo de autenticación, se comparan el usuario y la clave del equipo con los de los sistemas del negocio y se corrige el que está mal, casi siempre desde el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), en el curso de [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html). Y si la sesión está abierta, el problema ya no es PPPoE.

La idea con la que cierra este capítulo es la regla de diagnóstico de todo PPPoE: **una sesión PPPoE avanza por etapas fijas; el mensaje donde se detiene dice cuál es la falla.**

### Pruébate

- **¿Cuáles son las cuatro etapas de una sesión PPPoE, en orden?**
  Respuesta: Descubrimiento (PADI, PADO, PADR y PADS), acuerdo del enlace con LCP, autenticación con PAP o CHAP (que el BNG consulta con RADIUS) y entrega de la dirección con IPCP (e IPv6CP).
- **¿Por qué el PADI se manda a todos y el PADR a uno solo?**
  Respuesta: Porque al principio la ONT no sabe dónde está el BNG y pregunta en difusión; después de recibir las ofertas, elige una y le pide la sesión solo a ese BNG.
- **¿Qué viaja por la línea con PAP y qué con CHAP?**
  Respuesta: Con PAP, el usuario y la clave legibles. Con CHAP, el usuario y una huella MD5 de identificador, clave y desafío, que no sirve para la siguiente sesión porque el desafío cambia.
- **La ONT pide en IPCP la dirección 0.0.0.0. ¿Qué le contesta el BNG?**
  Respuesta: Un Configure-Nak con la dirección y los DNS correctos, que la ONT vuelve a pedir y el BNG acepta con un Ack. Pedir 0.0.0.0 es decir «no sé qué dirección me toca».
- **¿Por qué con PPPoE el paquete más grande es de 1492 bytes y qué pasa si nadie lo ajusta?**
  Respuesta: Porque PPPoE agrega 6 bytes y PPP 2 más dentro de una trama de 1500. Si nadie ajusta el MSS y el aviso ICMP se bloquea, los paquetes grandes se pierden y algunos sitios no cargan.
- **Una ONT manda PADI cada vez más espaciados y el BNG no tiene ningún registro de ese cliente. ¿Dónde está el problema?**
  Respuesta: Antes del BNG: la VLAN en la OLT, la agregación o la interfaz del BNG. El PADI nunca llegó, por eso no hay rastro.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es L2TP y cómo permite que un operador mayorista entregue las sesiones PPP de sus clientes a otro proveedor de Internet?
   Pista: busca «L2TP LAC LNS wholesale broadband».
2. ¿Por qué hoy se considera débil a MD5 y qué alternativas usan los métodos de autenticación más nuevos de PPP, como EAP?
   Pista: busca «MD5 colisiones» y «EAP PPP [RFC 3748](https://www.rfc-editor.org/rfc/rfc3748)».
3. ¿Qué es la etiqueta PPP-Max-Payload de la [RFC 4638](https://www.rfc-editor.org/rfc/rfc4638) y qué pasa si la ONT la pide y el BNG no la entiende?
   Pista: busca «[RFC 4638](https://www.rfc-editor.org/rfc/rfc4638) PPP-Max-Payload tag».
4. ¿Por qué las direcciones IPv6 de enlace local empiezan con `fe80::` y cómo se arman con el identificador de interfaz que negocia IPv6CP?
   Pista: busca «IPv6 link-local fe80::/10 [RFC 4291](https://www.rfc-editor.org/rfc/rfc4291)».

### Para saber más

- [RFC 2516: un método para transmitir PPP sobre Ethernet, PPPoE (inglés)](https://www.rfc-editor.org/rfc/rfc2516) · norma
- [RFC 1661: el protocolo punto a punto, PPP (inglés)](https://www.rfc-editor.org/rfc/rfc1661) · norma
- [RFC 1994: CHAP, el protocolo de autenticación por desafío (inglés)](https://www.rfc-editor.org/rfc/rfc1994) · norma
- [RFC 4638: MTU mayores que 1492 en PPPoE (inglés)](https://www.rfc-editor.org/rfc/rfc4638) · norma
- [De la casa al core, capítulo 19 de Cómo funciona un telco](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html) · lectura
