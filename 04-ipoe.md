---
titulo: "IPoE: la sesión sin usuario ni clave"
curso: "BNG: la puerta de banda ancha"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/bng/04-ipoe.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# IPoE: la sesión sin usuario ni clave

*En Las Acacias nadie escribe un usuario ni una clave: la ONT pide su dirección por DHCP y el BNG reconoce a la casa por la línea de donde viene el pedido. Este capítulo muestra cómo se arma esa sesión, cómo se mantiene y cómo se migra un barrio entero de PPPoE a IPoE sin cortar a nadie.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/04-ipoe.html.

Sábado por la tarde en Las Acacias, el barrio de ejemplo de Fibra Ejemplo, el operador ficticio de este curso. Una tormenta quemó la **ONT** (*Optical Network Terminal*, terminal de red óptica) de la casa 14, la de Elena Paredes: el equipo que convierte la luz de la fibra en Internet para la casa. El técnico llega con una ONT nueva, la conecta a la misma fibra y la registra en la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende las fibras del barrio, con su número de serie, que es trabajo de la OLT. No escribe ningún usuario ni ninguna clave. Un minuto después, Elena navega con su plan de siempre, la misma dirección y el mismo perfil.

Nadie tocó el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo por el que entra a Internet cada casa del barrio, ni **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios por marcación), el sistema que sabe qué plan tiene cada cliente. Lo que pasó es que la ONT nueva pidió una dirección, como cualquier equipo, y el BNG reconoció a la casa por **la línea** de donde venía el pedido: el puerto `0/5/3`, la ONT número 1 de ese puerto. Para el BNG, Elena no es un usuario con clave; es la casa que está detrás de esa línea. El aparato cambió, la línea no.

Eso es **IPoE** (*IP over Ethernet*, IP sobre Ethernet), la forma de abrir la sesión que usa todo Las Acacias. El capítulo 3 contó **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet), la forma con usuario y clave que siguen usando los barrios antiguos. Este cuenta la otra: cómo se reconoce a la casa, cómo se arma la sesión, cómo se mantiene y cómo se pasa un barrio entero de una forma a la otra.

## Lo que el BNG hace con DHCP

**DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos) es el protocolo con el que cualquier equipo pide su dirección al conectarse a una red: el celular al Wi-Fi de la casa, la computadora a la red de la oficina. Son cuatro mensajes: el equipo pregunta a todos (**Discover**, descubrir), un servidor le ofrece una dirección (**Offer**, oferta), el equipo la pide (**Request**, pedido) y el servidor la confirma (**Ack**, confirmación). La dirección no se regala: se presta por un tiempo, la **concesión** (*lease*). El capítulo 8 de [Cómo funciona un telco](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html) lo explica desde cero, con la recepción de un hotel como analogía.

En IPoE la ONT hace exactamente eso: pide su dirección por DHCP, sin túnel ni sobre extra. El paquete IP del cliente va directo dentro de la trama Ethernet, y de ahí el nombre. Lo que cambia es todo lo que pasa del otro lado.

**El BNG convierte un pedido de dirección en una sesión.** Para el router de una casa, un Discover es solo un pedido de dirección. Para el BNG es la primera señal de vida de un cliente: al recibirlo, crea una **sesión de suscriptor** (*subscriber session*), le pregunta a RADIUS quién es esa línea, le aplica su plan y recién entonces le contesta. El Broadband Forum, el consorcio que escribe las normas de banda ancha, describe estas sesiones IP en su documento **TR-146** (*Subscriber Sessions*, sesiones de suscriptor).

**El BNG puede ocupar tres lugares en la conversación DHCP.** Puede ser él mismo el **servidor DHCP** (*DHCP server*), que reparte direcciones de sus propios **pools** (conjuntos de direcciones); es lo que hace Fibra Ejemplo. Puede ser un **agente de retransmisión** (*relay agent*) que pasa los pedidos a un servidor DHCP central y le anota por dónde llegaron. O puede hacer de **intermediario** (*proxy*): servidor para la ONT y cliente para el servidor central. En los tres casos, la sesión la arma y la controla el BNG.

## Reconocer al cliente por la línea

Si no hay usuario ni clave, el BNG necesita otra forma de saber de quién es el pedido. La respuesta es la misma que en la caseta de la urbanización del capítulo 1: no le pide el documento al vecino, sino que mira **de qué casa sale**. En la red de Fibra Ejemplo, cada pedido de Elena llega al BNG con dos huellas de su línea, y las dos las pone la OLT, no la casa.

**La primera huella es la pareja de etiquetas.** En la casa, Internet viaja en la VLAN 100. La OLT la traduce a dos **VLAN** (*Virtual Local Area Network*, red de área local virtual), una dentro de la otra: la de afuera, la **S-VLAN** (*Service VLAN*, VLAN de servicio) 2010, dice «Las Acacias»; la de adentro, la **C-VLAN** (*Customer VLAN*, VLAN de cliente), dice qué casa. Fibra Ejemplo la calcula con una regla que se lee a simple vista: mil, más cien por el número de puerto, más el número de ONT. Para Elena, puerto 3 y ONT 1: **2010/1301**. El curso de [OLT](https://aaramirez.github.io/olt/07-vlan-y-servicios.html) explica por qué se eligió este modelo.

**La segunda huella es la opción 82.** Mientras el pedido DHCP sube, la OLT le agrega la **opción 82** (*DHCP Relay Agent Information Option*, opción de información del agente de retransmisión), de la **[RFC 3046](https://www.rfc-editor.org/rfc/rfc3046)**, con dos datos:

- el **identificador del circuito** (*Agent Circuit ID*): `OLT-NORTE-1 xpon 0/5/3:1`, el nombre de la OLT y la dirección del puerto y la ONT;
- el **identificador remoto** (*Agent Remote ID*): `EJMP0001A2B3`, el número de serie de la ONT.

La OLT la agrega a todo lo que sube, la borra de lo que baja y no le cree a una casa que mande su propia opción 82: esas reglas de seguridad son de la OLT y están en su capítulo de [seguridad del acceso](https://aaramirez.github.io/olt/10-seguridad-del-acceso.html). Aquí importa lo que hace el BNG con ella.

*Diagrama: **Las dos huellas de la línea de Elena.** A la izquierda, una trama de un pedido DHCP tal como llega al BNG, con sus partes: la cabecera Ethernet, las dos etiquetas (S-VLAN 2010 y C-VLAN 1301) y el mensaje DHCP con la opción 82 al final. La lupa abre la opción 82 byte por byte: el código 82, el largo, la subopción 1 con el circuito `OLT-NORTE-1 xpon 0/5/3:1` y la subopción 2 con el número de serie `EJMP0001A2B3`. Abajo a la izquierda, lo que el BNG arma con eso para preguntarle a RADIUS: el usuario es el circuito; el número de serie y la dirección física de la ONT, `00:00:5e:00:53:14`, van como datos de control. Abajo a la derecha, la comprobación de que las dos huellas dicen lo mismo: C-VLAN 1301 es puerto 3, ONT 1.* ([ver el diagrama](https://aaramirez.github.io/bng/04-ipoe.html#04-diagrama-1))

Con esas huellas, el BNG arma un pedido a RADIUS como si hubiera un usuario. En Fibra Ejemplo, el **usuario** es el identificador del circuito, `OLT-NORTE-1 xpon 0/5/3:1`, y la **clave** es un texto fijo, igual para todos, configurado en el BNG, porque RADIUS espera recibir una. Además, el BNG copia las dos subopciones en atributos propios del Broadband Forum (*Agent-Circuit-Id* y *Agent-Remote-Id*, de la [RFC 4679](https://www.rfc-editor.org/rfc/rfc4679)), junto con la pareja de etiquetas y la dirección física de la ONT, `00:00:5e:00:53:14`. RADIUS busca la línea en su base y contesta con el plan de quien vive ahí. El capítulo 5 recorre esa conversación.

¿Por qué el usuario es el circuito y no el número de serie? Porque el número de serie cambia cuando se cambia la ONT, como pasó en la casa 14 el sábado, y el circuito no. El identificador remoto queda como dato de control: cuando cambia, los sistemas registran que hubo un cambio de equipo.

En IPv6 la idea es la misma con otros nombres. **DHCPv6** (*DHCP for IPv6*, DHCP para IPv6) no tiene opción 82; la OLT hace de **agente de retransmisión liviano** (*Lightweight DHCPv6 Relay Agent*, LDRA, de la [RFC 6221](https://www.rfc-editor.org/rfc/rfc6221)) y agrega dos opciones equivalentes: el identificador de la interfaz y el identificador remoto. Así el pedido del prefijo IPv6 de la casa también llega con la línea escrita.

### Práctica (en la terminal): Arma la opción 82 de Elena

Vas a construir, byte por byte, la opción 82 que la OLT agrega a los pedidos de la casa 14, y a ver cuánto ocupa. Necesitas Python (viene en macOS y Linux; en Windows se descarga gratis de python.org). Todo corre en tu computadora y no se conecta a nada.

```
# Windows
python -c "c=b'OLT-NORTE-1 xpon 0/5/3:1'; r=b'EJMP0001A2B3'; s=bytes([1,len(c)])+c+bytes([2,len(r)])+r; o=bytes([82,len(s)])+s; print(len(o), o.hex(' '))"
python -c "print(bytes.fromhex('4f4c542d4e4f5254452d312078706f6e20302f352f333a31').decode())"

# macOS y Linux
python3 -c "c=b'OLT-NORTE-1 xpon 0/5/3:1'; r=b'EJMP0001A2B3'; s=bytes([1,len(c)])+c+bytes([2,len(r)])+r; o=bytes([82,len(s)])+s; print(len(o), o.hex(' '))"
python3 -c "print(bytes.fromhex('4f4c542d4e4f5254452d312078706f6e20302f352f333a31').decode())"
```

1. El primer comando arma la opción: el código 82, el largo total y las dos subopciones, cada una con su número, su largo y su texto. Anota el primer número que imprime y los primeros bytes.
2. Separa los bytes: `52` es 82 en hexadecimal; el siguiente es el largo; después vienen `01` y el largo del circuito, y más adelante `02` y el largo del número de serie.
3. El segundo comando hace el camino inverso: convierte los bytes del circuito de vuelta a texto, como lo hace el BNG.

**Qué observar:** la opción completa ocupa 42 bytes y empieza con `52 28 01 18`: código 82, largo 40, subopción 1, largo 24 (los 24 caracteres de `OLT-NORTE-1 xpon 0/5/3:1`). Más adelante aparece `02 0c`: subopción 2, largo 12, el número de serie. No hay nada cifrado: es texto plano que escribe la OLT. Su valor no está en ser secreto, sino en que la casa no lo puede escribir ni cambiar.

## La sesión IPoE, del primer pedido a la política aplicada

Con las huellas claras, la sesión de Elena se arma así:

1. **Discover.** La ONT de la casa 14 se enciende y pide dirección a todos, en la VLAN 100. La OLT cambia la etiqueta por la pareja 2010/1301, le agrega la opción 82 y lo sube.
2. **El BNG lo detiene.** El pedido llega a la interfaz del BNG que atiende la S-VLAN 2010. No hay ninguna sesión para esa línea, así que el BNG crea una en estado «en espera» y todavía no contesta.
3. **Access-Request.** El BNG le pregunta a `radius-1` por el usuario `OLT-NORTE-1 xpon 0/5/3:1`, con las dos subopciones, las etiquetas y la dirección física de la ONT.
4. **Access-Accept.** RADIUS contesta que sí, con el plan (`Perfil-Plan = "PLAN-200"`) y el pool del que sale su dirección (`Framed-Pool = ACACIAS-CGN`). Si la cuenta estuviera suspendida, la política sería `SUSPENDIDO`, que lleva al portal de pago (capítulo 6).
5. **Offer.** Ahora sí, el BNG le ofrece a la ONT la dirección `100.64.12.37`, por una concesión de una hora, con su **puerta de enlace** (*default gateway*), `100.64.0.1`, que es el propio BNG, y los servidores **DNS** (*Domain Name System*, sistema de nombres de dominio), los que traducen nombres como `example.com` a direcciones: `192.0.2.53` y `192.0.2.54`. La oferta baja con la opción 82, que la OLT usa para saber a qué casa entregarla y borra antes de entregarla.
6. **Request y Ack.** La ONT pide esa dirección y el BNG la confirma. En el mismo momento, el BNG instala la política del plan y anota que en la línea 2010/1301 (su interfaz `lag-1:2010.1301`) vive la dirección `100.64.12.37` con esa dirección física.
7. **Contabilidad.** El BNG le avisa a RADIUS que la sesión empezó, igual que con PPPoE.

Si la casa tiene IPv6, la ONT pide además, por DHCPv6, su prefijo `2001:db8:1200:3100::/56` para la casa y el `/64` del enlace, `2001:db8:12ff:14::/64`. Los dos pedidos van en paralelo, y el capítulo 7 cuenta cómo se reparte el prefijo.

*Diagrama: **Una sesión IPoE.** Cuatro participantes: la ONT de la casa 14, la OLT, el BNG y `radius-1`; el tiempo corre hacia abajo. ① La ONT manda el Discover en la VLAN 100. ② La OLT lo sube con las etiquetas 2010/1301 y la opción 82. ③ El BNG detiene el pedido y pregunta a RADIUS por la línea, y ④ recibe el sí con `PLAN-200`. ⑤ El BNG ofrece `100.64.12.37` con la opción 82, y ⑥ la OLT la borra y entrega la oferta solo a esa casa. ⑦ y ⑧: pedido y confirmación, por el mismo camino. ⑨ El BNG avisa a RADIUS que la sesión empezó. Las flechas azules son DHCP y las rosadas, RADIUS; los dos son protocolos de aplicación y el color solo sirve para distinguirlos.* ([ver el diagrama](https://aaramirez.github.io/bng/04-ipoe.html#04-diagrama-2))

Fíjate en lo que no hay: ningún descubrimiento del BNG, ninguna negociación de reglas del enlace, ninguna autenticación de la ONT. La identidad viajó dentro del primer mensaje, escrita por la OLT. Por eso una sesión IPoE tiene menos pasos que una PPPoE.

Hay un último detalle de seguridad. Como no hay clave, el BNG cuida que nadie use una dirección que no le dio: en cada línea, solo deja pasar el tráfico de la dirección y la dirección física que entregó por DHCP. Un vecino que se pusiera a mano la dirección de Elena no saldría por la línea de él.

> **Laboratorio interactivo: Sesión IPoE paso a paso**
>
> Elige cómo identifica la OLT a la línea (opción 82 y etiquetas, solo etiquetas o nada) y el estado de la cuenta de Elena. Avanza mensaje por mensaje: mira el pedido DHCP tal como sale de la casa y tal como llega al BNG, la consulta a RADIUS y la dirección asignada. Fíjate qué pasa cuando el BNG no puede saber de qué casa viene el pedido.
>
> Se usa en la página: https://aaramirez.github.io/bng/04-ipoe.html#04-lab-1

## Renovar la dirección y detectar que el cliente se fue

La dirección de Elena es un préstamo de una hora. DHCP define tres momentos en la vida de esa concesión, y cada uno tiene su nombre:

- **A la mitad, la renovación** (*renewing*, momento T1). A los 30 minutos, la ONT le pide al BNG, directamente y sin gritarle a todos, que le extienda el préstamo. El BNG contesta con un Ack y el reloj vuelve a cero. Es lo normal: la ONT renueva cada media hora, todo el día, sin que nadie lo note.
- **Al 87,5 %, el reenganche** (*rebinding*, momento T2). Si el BNG no contestó la renovación, a los 52 minutos y medio la ONT pregunta a todos los servidores. Si hay un BNG de respaldo que conoce la sesión, contesta él.
- **Al 100 %, el vencimiento.** Si nadie contestó, la ONT deja de usar la dirección y vuelve a empezar con un Discover.

Renovar es fácil. Lo difícil es lo contrario: **darse cuenta de que el cliente se fue.** Si Elena apaga la ONT con cuidado, en teoría la ONT avisa con un **Release** (liberación). Pero cuando se corta la luz, la ONT no avisa nada. Para el BNG, la sesión sigue abierta y la dirección ocupada hasta que venza la concesión: hasta una hora con un cliente «conectado» que no existe. PPPoE tenía para eso los ecos de **LCP** (*Link Control Protocol*, protocolo de control del enlace), el «¿sigues ahí?» que el BNG manda cada 30 segundos; DHCP no tiene nada parecido.

Por eso el BNG vigila por su cuenta. Cada cierto tiempo, por ejemplo cada minuto, le pregunta a la dirección de la ONT si sigue ahí, con un mensaje **ARP** (*Address Resolution Protocol*, protocolo de resolución de direcciones), el que se usa en IPv4 para preguntar «¿quién tiene esta dirección?». En IPv6 usa su equivalente, la **solicitud de vecino** (*Neighbor Solicitation*). Si varias preguntas seguidas quedan sin respuesta, el BNG cierra la sesión, libera la dirección y manda a RADIUS el aviso de fin con el motivo de cierre.

*Diagrama: **La vida de una concesión de una hora.** Una línea de tiempo de 0 a 60 minutos. Arriba, la concesión normal: a los 30 minutos (T1) la ONT renueva con el BNG y el reloj vuelve a cero. En el medio, el BNG que no contesta: a los 52,5 minutos (T2) la ONT pregunta a todos, y a los 60 la concesión vence y la ONT vuelve a empezar con un Discover. Abajo, el corte de luz: la ONT se apaga a los 10 minutos sin avisar. Sin vigilancia, la sesión queda abierta hasta el minuto 60; con las preguntas ARP del BNG, cada minuto, se cierra unos tres minutos después del corte.* ([ver el diagrama](https://aaramirez.github.io/bng/04-ipoe.html#04-diagrama-3))

Elegir la duración de la concesión es un equilibrio. Una concesión corta hace que las direcciones de los que se fueron vuelvan antes al pool, pero multiplica los mensajes: cincuenta mil clientes que renuevan cada media hora son unas 28 renovaciones por segundo para cada BNG. Una concesión larga alivia al BNG, pero sin la vigilancia ARP deja sesiones fantasma durante horas. Con la vigilancia activa, la concesión puede ser más larga, porque ya no es ella la que detecta las ausencias.

### Práctica (en el navegador): Mira los tiempos de una concesión

Vas a abrir una captura DHCP de la colección pública de **Wireshark**, el analizador de tráfico gratuito y de código abierto, que se descarga sin registro desde [wireshark.org](https://www.wireshark.org/download.html). Tiene los cuatro mensajes de una concesión entre un equipo y un servidor DHCP de una red local. No capturas nada: solo abres un archivo.

1. Descarga [dhcp.pcap](https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/dhcp.pcap), de la página [SampleCaptures](https://wiki.wireshark.org/SampleCaptures), y ábrela con Wireshark (*File* → *Open*).
2. Mira los cuatro paquetes: Discover, Offer, Request y Ack. Fíjate en las direcciones de origen y destino del primero y el tercero.
3. En la oferta (*Offer*), despliega *Dynamic Host Configuration Protocol* y busca tres opciones: *IP Address Lease Time* (51), *Renewal Time Value* (58) y *Rebinding Time Value* (59).
4. Divide los dos últimos valores por el primero.

**Qué observar:** el Discover y el Request salen desde `0.0.0.0` hacia `255.255.255.255`, porque el equipo todavía no tiene dirección y no sabe quién es el servidor. La concesión dura 3600 segundos (una hora), la renovación es a los 1800 (el 50 %) y el reenganche a los 3150 (el 87,5 %): los mismos tres momentos de esta sección. La captura es de una red local sin opción 82; en la red de un operador, cada mensaje que sube llevaría además la línea escrita por la OLT.

## PPPoE frente a IPoE

Las dos formas terminan en lo mismo: una sesión en el BNG con una dirección y un plan. Lo que cambia es para quién es más simple cada cosa.

**Para el cliente**, IPoE no tiene nada que configurar. La ONT solo necesita saber que Internet va por la VLAN 100 y que la dirección se pide por DHCP. Si la ONT se cambia, la nueva funciona sin escribir nada, y un cliente que quiere poner su propio router detrás de una ONT en modo puente tampoco tiene que pedir credenciales. Con PPPoE, la clave tiene que estar bien escrita en el equipo, y es la primera causa de «no conecta».

**Para el técnico y para atención**, IPoE quita un paso de cada instalación y un tipo entero de reclamo. A cambio, el diagnóstico cambia de pregunta: con PPPoE es «¿la clave está bien?»; con IPoE es «¿el pedido llegó con la línea correcta?». Y aparece una dependencia nueva: el inventario. Si un técnico conecta la fibra de una casa en otro puerto del divisor y no lo actualiza, IPoE le da a esa casa el plan del vecino. Con PPPoE, la clave la seguiría identificando.

**Para la red**, IPoE es más liviana: sin los 8 bytes de PPPoE, el paquete entero es de 1500 bytes y desaparece el problema de los sitios que no cargan del capítulo 3. El BNG no tiene que abrir ni cerrar sobres PPPoE en cada paquete, y el tráfico de video **multicast** (*multicast*, un mismo flujo para muchos receptores) y el IPv6 encajan de forma más natural. A cambio, el BNG tiene que hacer de servidor DHCP para decenas de miles de clientes y vigilar sus sesiones con ARP, porque DHCP no lo hace.

PPPoE conserva una ventaja que pesa en algunos negocios: la identidad viaja con el usuario, no con la línea. Por eso sigue siendo la forma habitual cuando un operador **mayorista** (*wholesale*) le revende el acceso a otros proveedores de Internet, que reciben las sesiones de sus clientes con su propio usuario y su propio RADIUS.

*Diagrama: **PPPoE e IPoE, lado a lado.** Una tabla con dos columnas y ocho filas: cómo se identifica el cliente (usuario y clave, o la línea), qué se configura en la ONT, mensajes hasta navegar, tamaño máximo de paquete (1492 o 1500), cómo se detecta que el cliente se fue (ecos de LCP o preguntas ARP del BNG), qué pasa al cambiar la ONT, de qué depende que funcione (de la clave o del inventario de la OLT) y dónde se sigue usando cada una. Cuando una de las dos tiene ventaja clara en una fila, su celda está resaltada.* ([ver el diagrama](https://aaramirez.github.io/bng/04-ipoe.html#04-diagrama-4))

Compara las dos sesiones en una misma carrera.

> **Laboratorio interactivo: PPPoE o IPoE**
>
> Aprieta «Conectar» y mira las dos sesiones avanzar lado a lado, mensaje por mensaje. Mueve el tiempo de ida y vuelta entre la casa y el BNG y el que tarda RADIUS en contestar, y activa o desactiva IPv6: mira cuántos mensajes necesita cada una, cuánto tarda en navegar y qué hay que configurar en la ONT en cada caso.
>
> Se usa en la página: https://aaramirez.github.io/bng/04-ipoe.html#04-lab-2

## Migrar de PPPoE a IPoE sin cortar a nadie

Fibra Ejemplo quiere pasar los barrios antiguos a IPoE, como Las Acacias. No puede apagar PPPoE un domingo y prender IPoE el lunes: serían miles de clientes sin Internet al mismo tiempo. La migración se hace en olas, y cada ola se puede deshacer.

**1. El BNG acepta las dos formas en la misma línea.** Antes de tocar una sola casa, la interfaz del BNG que atiende cada barrio se configura para recibir, en las mismas etiquetas, tanto PADI de PPPoE como Discover de DHCP. Así, cada casa puede estar en una forma o en la otra sin que nadie más se entere.

**2. RADIUS conoce cada línea.** Para cada casa hace falta un registro nuevo, cuyo usuario es el circuito de la OLT, con el mismo plan que tiene hoy el usuario PPPoE. Los datos salen del inventario de los sistemas de operación, en el curso de [OSS](https://aaramirez.github.io/oss/temario.html). Hay un truco para verificarlo antes de migrar: las sesiones PPPoE de hoy ya llegan con la línea que agrega la OLT, así que los registros de contabilidad dicen desde qué circuito se conecta cada usuario. Si el inventario dice otra cosa, el error aparece antes de que un cliente reciba el plan del vecino.

**3. Se cambia la ONT a distancia.** La configuración de Internet de cada ONT pasa de «PPPoE con usuario y clave» a «DHCP», desde el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), el sistema que configura las ONT a distancia, en el curso de [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html). Primero un piloto con una veintena de casas, después un puerto de la OLT por noche. Cada casa pierde la conexión unos segundos, mientras la ONT cierra su sesión PPPoE y pide su dirección por DHCP.

**4. Se vigila y se puede volver atrás.** Después de cada ola se comparan dos números: cuántas sesiones PPPoE se cerraron y cuántas IPoE se abrieron. Deben ser iguales. Si una casa no aparece en IPoE, el ACS le devuelve la configuración PPPoE, que sigue funcionando porque su usuario todavía existe en RADIUS.

**5. Se limpia.** Semanas después de la última ola, cuando nadie volvió a PPPoE, se borran los usuarios PPPoE viejos y se quita PPPoE de esas interfaces del BNG.

*Diagrama: **La migración en olas.** Una línea de tiempo con cinco etapas: preparar el BNG para las dos formas, cargar las líneas en RADIUS y verificarlas contra la contabilidad de PPPoE, el piloto, las olas por puerto de la OLT y la limpieza. Debajo, dos barras que avanzan en sentido contrario: las sesiones PPPoE, que bajan de ola en ola, y las IPoE, que suben. En cada ola, una flecha de vuelta atrás: el ACS puede devolver una casa a PPPoE mientras su usuario siga en RADIUS.* ([ver el diagrama](https://aaramirez.github.io/bng/04-ipoe.html#04-diagrama-5))

Hay clientes que el ACS no alcanza: los que tienen su propio router detrás de una ONT en modo puente y escribieron ellos mismos el usuario PPPoE. Para ellos, la migración es un aviso de atención al cliente con fecha e instrucciones, no un cambio a distancia. Por eso la migración no es solo un proyecto de red: atención, ventas y comunicación tienen que saber qué día le toca a cada barrio.

> **Un caso real.** Un operador FTTH de la región migró sus barrios de PPPoE a IPoE en unos pocos meses. Antes de la primera ola cruzó el inventario de puertos con los registros de contabilidad de PPPoE, que ya traían la línea de la OLT, y encontró una parte de las casas conectadas en un puerto distinto del que decía el sistema: fibras cambiadas de lugar en reparaciones que nadie había anotado. Con PPPoE, esos errores eran invisibles, porque la clave identificaba al cliente. Con IPoE, cada uno habría sido un cliente navegando con el plan de su vecino. Los corrigió primero y migró después. La lección: IPoE no perdona un inventario desordenado, y conviene ordenarlo antes de necesitarlo.

> **En la práctica.** Ante un cliente IPoE que no navega con la ONT en línea, no hay clave que revisar. Las preguntas son otras. ¿El BNG tiene una sesión en la línea 2010/1301, o en el circuito `OLT-NORTE-1 xpon 0/5/3:1`? Si no la tiene, ¿llegó algún Discover? Si no llegó, el problema está en la VLAN o en la OLT. Si llegó y RADIUS lo rechazó, la línea no está cargada o no coincide con el inventario. Si la sesión existe, se mira su política: un cliente en `SUSPENDIDO` no navega, aunque todo funcione. Y si la sesión existe con su plan, el problema ya no es IPoE: es la dirección, los DNS o el **CGNAT** (*Carrier-Grade NAT*, traducción de direcciones de nivel de operador), que se ven en el capítulo 11.

La idea con la que cierra este capítulo es la que hace de IPoE la forma preferida para la fibra: **con IPoE, la identidad del cliente es su línea, no una clave: el equipo de la casa se vuelve intercambiable.**

### Pruébate

- **¿Qué hace el BNG cuando recibe un Discover de una línea que no tiene sesión?**
  Respuesta: Lo detiene, crea una sesión en espera, le pregunta a RADIUS por la línea y, con el sí y el plan, recién entonces le ofrece una dirección.
- **¿Cuáles son las dos huellas de la línea que llegan con el pedido de Elena y quién las pone?**
  Respuesta: La pareja de etiquetas S-VLAN 2010 y C-VLAN 1301, y la opción 82 con el circuito `OLT-NORTE-1 xpon 0/5/3:1` y el número de serie `EJMP0001A2B3`. Las dos las pone la OLT, no la casa.
- **¿Por qué Fibra Ejemplo usa el circuito, y no el número de serie, como usuario en RADIUS?**
  Respuesta: Porque el número de serie cambia cuando se reemplaza la ONT y el circuito no. Así una ONT nueva funciona sin tocar RADIUS.
- **Con una concesión de una hora, ¿cuándo renueva la ONT y qué pasa si el BNG no contesta?**
  Respuesta: Renueva a los 30 minutos (T1). Si el BNG no contesta, a los 52,5 minutos (T2) pregunta a todos los servidores, y a los 60 la concesión vence y vuelve a empezar con un Discover.
- **¿Cómo se entera el BNG de que una casa con IPoE se quedó sin luz?**
  Respuesta: Preguntándole por ARP (o por solicitud de vecino en IPv6) cada cierto tiempo; si varias preguntas quedan sin respuesta, cierra la sesión. DHCP no tiene un mecanismo propio, y la ONT sin luz no manda Release.
- **¿Qué riesgo nuevo trae IPoE que PPPoE no tenía?**
  Respuesta: Que depende del inventario de la OLT: si una casa queda en un puerto distinto del registrado, recibe el plan del cliente que el sistema tiene en ese puerto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace el *DHCP snooping* de un switch y en qué se parece a lo que hacen la OLT y el BNG con los pedidos DHCP?
   Pista: busca «DHCP snooping trusted untrusted ports».
2. ¿Qué es 802.1X y por qué algunos operadores lo usan para autenticar el equipo de la casa en redes IPoE?
   Pista: busca «IEEE 802.1X EAP banda ancha».
3. ¿Qué es la opción 61 de DHCP (*client identifier*) y en qué se diferencia de la dirección física del equipo?
   Pista: busca «DHCP option 61 client identifier».
4. ¿Por qué los celulares y las computadoras modernas cambian su dirección física al conectarse a cada red, y qué problema le causaría eso a un operador que identificara a sus clientes por esa dirección?
   Pista: busca «MAC aleatoria privacidad Wi-Fi».
5. ¿Qué es SLAAC y en qué se diferencia de pedir una dirección IPv6 por DHCPv6?
   Pista: busca «SLAAC vs DHCPv6».

### Para saber más

- [RFC 2131: el protocolo DHCP (inglés)](https://www.rfc-editor.org/rfc/rfc2131) · norma
- [RFC 3046: la opción 82, información del agente de retransmisión (inglés)](https://www.rfc-editor.org/rfc/rfc3046) · norma
- [TR-101: Migration to Ethernet-Based Broadband Aggregation (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-101-2-0-0.pdf) · norma
- [RFC 4679: los atributos RADIUS del Broadband Forum, como Agent-Circuit-Id (inglés)](https://www.rfc-editor.org/rfc/rfc4679) · norma
- [Los servicios invisibles: DNS, DHCP y NTP, capítulo 8 de Cómo funciona un telco](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html) · lectura
