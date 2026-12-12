---
titulo: "Qué es un BNG: la puerta entre el cliente e Internet"
curso: "BNG: la puerta de banda ancha"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/bng/01-que-es-un-bng.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es un BNG: la puerta entre el cliente e Internet

*La fibra lleva la luz hasta la casa, pero no sabe quién vive ahí. Este capítulo presenta el equipo que sí lo sabe: el que abre la sesión de cada cliente, pregunta si está al día, le da su dirección y le aplica el plan que pagó.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/01-que-es-un-bng.html.

Es sábado por la mañana en Las Acacias, el barrio de 512 casas donde Fibra Ejemplo, el operador ficticio que recorre este curso, tiende su fibra. Un técnico termina la instalación en la casa 14: la fibra llega con buena potencia, la **ONT** (*Optical Network Terminal*, terminal de red óptica), la caja de fibra de la casa, tiene la luz verde fija y Elena Paredes, la clienta, que contrató el plan de 200 Mbps, ya conectó su computadora. Abre el navegador y no carga nada.

El técnico llama al centro de operaciones. Del otro lado, alguien mira una pantalla y le dice: «La luz está perfecta, la OLT te ve en línea. Lo que no veo es la sesión. El BNG no tiene a nadie en la casa 14». La **OLT** (*Optical Line Terminal*, terminal de línea óptica) es el equipo de la central que atiende a todas las ONT de una zona; el BNG, el que presenta este capítulo. Dos minutos después aparece el problema: la línea de la casa, el puerto `0/5/3:1` de la `OLT-NORTE-1`, no había quedado asociada al contrato de Elena en los sistemas, así que cada vez que la ONT pedía conexión, la respuesta era «no conozco esta línea». Lo corrigen, la ONT vuelve a pedir y Elena navega.

Esa frase, «el BNG no tiene a nadie», resume este capítulo. Entre la fibra y la Internet hay un equipo que no mueve luz, sino que **reconoce personas**: sabe quién es cada cliente, si pagó, qué plan tiene y con qué dirección sale al mundo. Este capítulo lo presenta: dónde está, qué hace, cómo se llamaba antes y qué no le corresponde.

*Diagrama: **Dónde estamos.** Tres franjas, de izquierda a derecha: la casa del cliente, la red del operador e Internet. En la casa, la ONT, que también hace de **router** (enrutador), el equipo que reparte la conexión entre los aparatos de la casa: la HGU (*Home Gateway Unit*, ONT con router). En la red del operador, la OLT, unida a la casa por la fibra (línea naranja gruesa), la red de agregación y el BNG; arriba del BNG, el servidor RADIUS y los sistemas del negocio que lo alimentan. Del BNG sale el core, que lleva el tráfico a Internet. Las dos llaves de abajo dividen el camino: hasta la agregación, la parte óptica y las etiquetas (los cursos de GPON, OLT y ONT); desde el BNG, la parte de sesión, que es este curso.* ([ver el diagrama](https://aaramirez.github.io/bng/01-que-es-un-bng.html#01-diagrama-1))

## El mapa en un minuto: de la OLT al BNG y del BNG al core

El capítulo 19 de [Cómo funciona un telco](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html) recorre el camino completo de la casa al core. En una frase: la ONT convierte la luz en datos; la OLT junta el tráfico de cientos de casas; la **red de agregación** (*aggregation network*), una cadena de **switches** (conmutadores) y routers, junta el de muchas OLT; y todo llega al **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha). Después del BNG está el **core** (núcleo), la parte central de la red, que lleva el tráfico a Internet.

Hasta la OLT, el tráfico de Elena viaja como **tramas** (*frames*), los bloques de datos de la capa de enlace, marcadas con una **VLAN** (*Virtual Local Area Network*, red de área local virtual): una etiqueta numérica que dice a qué servicio, y a veces a qué cliente, pertenece cada trama. La OLT y la agregación miran esas etiquetas y empujan las tramas hacia el BNG. No saben nada más.

En Las Acacias, la casa pone el Internet en la VLAN 100 y la OLT lo traduce a dos etiquetas: la de afuera, la **S-VLAN** (*Service VLAN*, VLAN de servicio) 2010, dice «todo Las Acacias»; la de adentro, la **C-VLAN** (*Customer VLAN*, VLAN de cliente), dice la casa. La de Elena es la 1301: mil, más cien por el puerto 3, más la ONT 1. El curso de [OLT](https://aaramirez.github.io/olt/temario.html) explica esa regla; aquí basta con saber que el BNG recibe la pareja 2010/1301.

El BNG es donde ese tráfico deja de ser «lo que salió de la ONT 1 del puerto `0/5/3` con las etiquetas 2010/1301» y pasa a ser «Elena Paredes, plan de 200 Mbps, al día con su factura, dirección `100.64.12.37`». Ahí termina la **red de acceso** (*access network*), la que llega a las casas, y empieza la red de servicios.

En Fibra Ejemplo, las 512 casas de Las Acacias cuelgan de los puertos `0/5/0` a `0/5/7` de la `OLT-NORTE-1`; unas veinte OLT, entre ellas esa, suben por la agregación hasta un par de BNG en la central Norte, `BNG-NORTE-1` y `BNG-NORTE-2`, que atienden a unos cincuenta mil clientes cada uno y pueden tomar los del otro si uno cae. Los números son inventados, pero la forma es la de casi cualquier operador de fibra.

Para ver qué agrega y qué quita cada equipo, sigue un paquete de Elena de punta a punta.

> **Laboratorio interactivo: El recorrido del cliente**
>
> Elige cómo abre la sesión la casa (IPoE, como en Las Acacias, o PPPoE, como en los barrios antiguos) y cómo etiqueta la OLT (dos etiquetas por cliente o una VLAN para todos). Avanza equipo por equipo, de la casa al core, y mira los sobres que envuelven al paquete en cada tramo. Fíjate en la última línea de cada paso: qué sabe ese equipo de quién es el cliente.
>
> Tamaños de las cabeceras en bytes. La dirección pública después del BNG supone CGNAT, que el capítulo 9 explica.
>
> Se usa en la página: https://aaramirez.github.io/bng/01-que-es-un-bng.html#01-lab-1

### Práctica (en la terminal): Encuentra la puerta de tu operador

El comando que traza el camino de tus paquetes muestra los primeros equipos por los que pasan. Uno de los primeros, después de tu router, suele ser el BNG de tu operador. Solo mide: no cambia nada.

```
# Windows
tracert -d -h 4 1.1.1.1

# macOS y Linux
traceroute -n -m 4 1.1.1.1
```

1. El primer salto es tu router o tu ONT, con una dirección privada como `192.168.1.1`.
2. Anota el segundo salto y cuánto tarda. Fíjate si empieza con `100.` y un segundo número entre 64 y 127, o si es una dirección pública.
3. Repite el comando un par de veces y compara: el segundo salto casi siempre es el mismo.

**Qué observar:** en muchas redes de fibra, el segundo salto es el BNG, el primer equipo del operador que trabaja con direcciones IP; la OLT y la agregación no aparecen porque solo mueven tramas, no paquetes IP. Si el segundo salto responde con asteriscos, ese equipo no contesta a las trazas, y es normal. Si usas una **VPN** (*Virtual Private Network*, red privada virtual), verás el camino de la VPN, no el de tu operador. En redes de cable o móviles el camino es otro, pero también hay un equipo que cumple el papel de puerta.

## La caseta de una urbanización

> **Imagínalo así.** Piensa en una urbanización cerrada. La reja de la entrada deja pasar a los autos que tienen el control remoto, pero no sabe quién maneja. Más adentro está la caseta de vigilancia. El guardia pide el nombre, busca en la lista de la administración si esa familia vive ahí y está al día con las cuotas, entrega un pase con el número de la casa y dice por qué calles se puede circular y a qué velocidad. Anota además a qué hora entró y a qué hora salió cada auto. Si una familia debe cuotas, el guardia no la deja ir a su casa: la manda a la oficina de la administración a pagar.

En la red de un operador, la reja es la OLT: deja pasar a las ONT autorizadas, pero no sabe quién vive detrás de cada una. La caseta es el BNG. La lista de la administración es el servidor **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios por marcación), que guarda quién es cliente, qué plan tiene y si está al día. El pase con el número de la casa es la **dirección IP** (*Internet Protocol address*, dirección del protocolo de Internet), el número con el que el cliente se identifica en la red. Las calles y la velocidad son la **política** (*policy*): el plan contratado. La oficina de la administración es el **portal cautivo** (*captive portal*), la página de pago a la que va el cliente suspendido.

La analogía tiene un límite que conviene decir: el guardia mira cada auto una vez, al entrar. El BNG, en cambio, está en el medio de **todo** el tráfico del cliente, todo el tiempo. Cada paquete que Elena manda o recibe pasa por él. Por eso un BNG es a la vez un portero y una autopista, y por eso es uno de los equipos más grandes y caros de la red.

## Las cuatro tareas del BNG

Todo lo que hace un BNG cabe en cuatro verbos, siempre en el mismo orden. El conjunto de los cuatro, desde que el cliente se conecta hasta que se desconecta, se llama **sesión** (*session*): cuando alguien de soporte dice «la sesión está arriba» o «la sesión no levanta», habla de esto.

**1. Abrir la sesión.** La ONT de la casa, o el router que está detrás, toca la puerta del BNG. Hay dos formas de hacerlo. Con **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet, la norma IEEE 802.3 de las redes locales cableadas), la ONT se presenta con un usuario y una clave, como en los tiempos del módem telefónico; así siguen los barrios antiguos de la ciudad, con usuarios como `jgomez@fibraejemplo`. Con **IPoE** (*IP over Ethernet*, IP sobre Ethernet), la ONT pide una dirección con **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos) y el BNG la reconoce por la línea de la que viene, sin clave: la OLT le agrega al pedido la **opción 82** (*Relay Agent Information*, información del agente de retransmisión) con el puerto, `OLT-NORTE-1 xpon 0/5/3:1`, y el número de serie de la ONT, `EJMP0001A2B3`. Así entra Las Acacias. Los capítulos 3 y 4 cuentan cada una mensaje por mensaje.

**2. Preguntar a RADIUS.** El BNG no guarda la lista de clientes. Con el usuario o con la identificación de la línea, le pregunta al servidor RADIUS (en la central Norte hay dos, `radius-1` y `radius-2`, por si uno falla): «¿esto es un cliente?, ¿está al día?, ¿qué plan tiene?». RADIUS responde en milésimas de segundo con un sí o un no y, si es un sí, con los datos del plan escritos en **atributos** (*attributes*), pares de nombre y valor como `Perfil-Plan = "PLAN-200"`, el atributo de perfil de su marca de BNG. Ese es el **AAA** (*Authentication, Authorization and Accounting*, autenticación, autorización y contabilidad), que el capítulo 5 recorre desde el BNG; el protocolo byte por byte está en el curso [RADIUS y AAA](https://aaramirez.github.io/radius-y-aaa/temario.html).

**3. Dar la dirección.** Un cliente sin dirección IP no puede hablar con nadie. El BNG le asigna una, tomada de un **pool** (conjunto) de direcciones que administra, o la que RADIUS le indique. Le da también la dirección de los servidores **DNS** (*Domain Name System*, sistema de nombres de dominio), los que traducen nombres como `www.example.com` a direcciones. Si no alcanzan las direcciones públicas, la dirección es del rango compartido de operador (`100.64.0.0/10`, [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598)) y se traduce a una pública que se comparte a la salida con **CGNAT** (*Carrier-Grade NAT*, traducción de direcciones de nivel de operador). Los capítulos 7 y 9 tratan las dos cosas.

**4. Aplicar la política.** Con el plan que mandó RADIUS, el BNG crea para ese cliente sus límites de velocidad (los 200 Mbps de la política `PLAN-200`, por ejemplo), sus prioridades, sus filtros y, si está suspendido, la redirección al portal de pago (la política `SUSPENDIDO`). Desde ese momento, cada paquete de Elena pasa por esas reglas. El capítulo 8 muestra cómo se convierte un plan en una cola por cliente.

Hay una quinta tarea que corre en paralelo y que nadie ve hasta que hace falta: **llevar la cuenta**. Al abrir la sesión, el BNG le avisa a RADIUS «empezó», cada cierto tiempo le manda cuántos datos se movieron y al cerrar le avisa «terminó». Con esos registros se sabe cuánto usó cada cliente y, cuando hay un reclamo, desde cuándo estaba conectado.

*Diagrama: **Las cuatro tareas, en orden.** Tres participantes: la ONT de la casa, el BNG y el servidor RADIUS; el tiempo corre hacia abajo. En «abrir» (①) la ONT pide sesión, con usuario y clave o desde su línea. En «preguntar» (② y ③) el BNG consulta a RADIUS y recibe un sí con el plan. En «dar la dirección» (④) el BNG le entrega a la ONT su dirección IP y sus DNS. En «aplicar» (⑤) el BNG crea las reglas del plan sin mandar ningún mensaje: es trabajo interno. Al final (⑥) avisa a RADIUS que la sesión empezó, para la contabilidad, y el tráfico de la clienta ya pasa por sus reglas (⑦). Las flechas verdes son la conversación entre la casa y el BNG (capa de enlace); las rosadas, la consulta a RADIUS (capa de aplicación). Todo cabe en menos de un segundo.* ([ver el diagrama](https://aaramirez.github.io/bng/01-que-es-un-bng.html#01-diagrama-2))

Mirada desde el negocio, esa secuencia explica por qué el BNG le importa a todas las áreas. **Ventas** vende un plan de 200 o de 500 Mbps; el BNG es quien lo hace cierto. **Cobranza** decide suspender a un cliente moroso; el BNG es quien lo manda al portal de pago. **Atención** recibe la llamada de «no tengo Internet»; la sesión en el BNG dice en segundos si el cliente está conectado, desde cuándo y con qué dirección. **Finanzas** necesita saber cuántos clientes navegan de verdad; el BNG los cuenta, sesión por sesión.

### Práctica (en el navegador): ¿De quién es tu dirección?

La dirección pública con la que sales a Internet viene de un bloque que tu operador le pidió a un registro regional y que su BNG reparte, o que su CGNAT comparte. Vas a ver de qué bloque es. Necesitas solo el navegador.

1. Abre [api.ipify.org](https://api.ipify.org): la página muestra tu dirección pública y nada más.
2. Abre [bgp.he.net](https://bgp.he.net), un buscador público y gratuito de direcciones, y escribe esa dirección en la caja de búsqueda.
3. Mira el **prefijo** (*prefix*) que la contiene, por ejemplo algo terminado en `/16` o `/22`, y el nombre de la organización dueña.

**Qué observar:** el dueño del prefijo es tu operador, o la empresa de la que compra salida a Internet. El número después de la barra dice el tamaño del bloque: un `/22` son 1.024 direcciones, un `/16` son 65.536. Si estás detrás de CGNAT, cientos de clientes comparten tu misma dirección pública; si tu dirección cambia al reiniciar el router, sale de un pool dinámico que el BNG reparte. Si usas una VPN, verás la dirección de la VPN.

## BRAS y BNG: el nombre viejo y el nuevo

En muchos operadores el equipo todavía se llama **BRAS** (*Broadband Remote Access Server*, servidor de acceso remoto de banda ancha). No es un error: es el nombre de su generación anterior, y la historia explica por qué cambió.

En los años noventa, los clientes se conectaban a Internet con un **módem** (modulador-demodulador) que marcaba un número de teléfono. Del otro lado atendía un **servidor de acceso remoto** (*Remote Access Server*), que pedía usuario y clave con **PPP** (*Point-to-Point Protocol*, protocolo punto a punto) y le preguntaba a RADIUS. De ahí viene el *dial-in* («marcación») del nombre de RADIUS.

Con la llegada del **DSL** (*Digital Subscriber Line*, línea digital de abonado), la banda ancha sobre el par de cobre del teléfono, ese servidor creció y se volvió de «banda ancha»: el BRAS. En las primeras normas de la industria, las del entonces DSL Forum (hoy **Broadband Forum**, el consorcio de fabricantes y operadores que escribe las normas de banda ancha), el BRAS recibía el tráfico de las centrales DSL por una red **ATM** (*Asynchronous Transfer Mode*, modo de transferencia asíncrono), terminaba las sesiones PPP y poco más.

En 2006 el entonces DSL Forum publicó **TR-101** (*Technical Report 101*, informe técnico 101), que cambió la red de agregación de ATM a Ethernet. Para no confundir el equipo nuevo con el viejo, el documento adoptó un nombre nuevo: **Broadband Network Gateway**. El BNG hace lo mismo que el BRAS, y mucho más: recibe tramas Ethernet con VLAN, acepta sesiones PPPoE e IPoE, aplica colas por cliente, sirve a varios servicios a la vez y, más tarde, trabaja con **IPv6** (*Internet Protocol version 6*, la versión nueva del protocolo de Internet, con direcciones mucho más largas) y CGNAT. Normas posteriores, como **TR-178** (2014, con una segunda edición en 2017), lo describen como un **BNG multiservicio** (*Multi-Service BNG*).

*Diagrama: **Del servidor de acceso al BNG.** Una línea de tiempo con cuatro etapas, de izquierda a derecha. Debajo de cada una, cómo llegaba el cliente, cómo se llamaba el equipo y qué hacía. Con el módem telefónico, un servidor de acceso remoto con PPP. Con el DSL sobre ATM, el BRAS. Desde TR-101 (2006), con agregación Ethernet y luego con fibra, el BNG. Desde TR-459 (2020), el BNG separado en partes, que el capítulo 2 explica. Las tareas se acumulan de izquierda a derecha: lo que hacía cada etapa lo sigue haciendo la siguiente.* ([ver el diagrama](https://aaramirez.github.io/bng/01-que-es-un-bng.html#01-diagrama-3))

En la práctica, BRAS y BNG se usan como sinónimos. Si en un correo interno o en una pantalla aparece «BRAS», casi siempre se refiere al mismo equipo que este curso llama BNG. Lo que sí cambió, y vale la pena saberlo, es el tipo de red que lo rodea: un BNG moderno vive en una red Ethernet o **MPLS** (*Multiprotocol Label Switching*, conmutación de etiquetas multiprotocolo), atiende fibra, cobre y a veces radio, y puede estar partido en dos piezas que viven en lugares distintos.

## Dónde se ubica: centralizado o cerca de los clientes

El BNG tiene que estar en el camino de todo el tráfico de sus clientes. La pregunta es **en qué punto** de ese camino. Hay dos respuestas clásicas, y cada operador elige una o mezcla las dos.

**Centralizado.** Pocos BNG grandes, en uno o dos sitios de la ciudad o del país, normalmente junto al core. Todo el tráfico de las OLT viaja por la agregación hasta ahí. Es más barato de operar: menos equipos, menos sitios con energía y aire acondicionado, menos configuraciones que mantener iguales. El costo es que la agregación tiene que llevar todo el tráfico hasta el centro, incluso el que va a un servidor que está en el mismo barrio, y que una falla en ese sitio afecta a muchísimos clientes.

**Distribuido** (*distributed*), o cerca de los clientes. Muchos BNG más chicos, en cada central regional o junto a las OLT. El tráfico sale a Internet, o a una **caché** (*cache*, servidor que guarda copias de contenido popular, como el video), más cerca de donde se origina, y una falla afecta a menos gente. El costo es tener más equipos, en más lugares, que se configuran, actualizan y vigilan uno por uno. La norma TR-178 contempla los dos casos, y hasta un caso extremo en el que la función del BNG va dentro del mismo equipo de acceso.

*Diagrama: **Centralizado o distribuido.** Dos filas con la misma red: cuatro zonas con sus OLT a la izquierda e Internet a la derecha. Arriba, un BNG central: todas las OLT suben por la agregación hasta él, y las flechas gruesas muestran que todo el tráfico recorre el camino largo. Abajo, un BNG chico por zona: cada uno saca su tráfico cerca, y el core solo lleva lo que va lejos. A la derecha de cada fila, lo que se gana y lo que se paga: equipos, sitios, tráfico por la agregación y clientes afectados si falla un BNG.* ([ver el diagrama](https://aaramirez.github.io/bng/01-que-es-un-bng.html#01-diagrama-4))

Lo que inclina la balanza suele ser el tráfico. Cuando casi todo era navegación y correo, mandar todo al centro tenía sentido. Hoy el video de las plataformas de series y películas por Internet (*streaming*) es la mayor parte del tráfico de un hogar, y esas plataformas ponen cachés dentro de las redes de los operadores. Si el BNG está lejos de la caché, el video viaja de más. Por eso muchos operadores grandes acercan sus BNG a los clientes, y los chicos prefieren uno o dos BNG centrales bien duplicados.

Hay una tercera respuesta, más reciente, que no obliga a elegir: separar el BNG en dos piezas, la que piensa y la que despacha, y poner cada una donde le conviene. Es el tema del capítulo 2.

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región empezó con un solo BNG en su central principal, que atendía a todas sus ciudades. Funcionó mientras era chico. Cuando creció, la agregación hacia la central se llenaba cada noche con el tráfico de video, y un corte de energía en esa central dejó a todas las ciudades sin Internet al mismo tiempo, aunque la fibra de cada una estaba intacta. La solución fue gradual: primero un segundo BNG en otra central, con los clientes repartidos entre los dos; después, un BNG en cada ciudad grande, con las cachés de video al lado. La lección que repiten: el BNG concentra a los clientes, y dónde se lo pone decide cuánto tráfico viaja y cuántos clientes caen juntos.

## Lo que no hace el BNG

Saber qué no le toca al BNG ahorra horas de buscar un problema en el lugar equivocado.

**La luz no es del BNG.** Que la luz llegue a la casa, con la potencia correcta, depende de la fibra, los **splitters** (divisores ópticos) y la OLT. El BNG no sabe si una ONT tiene buena señal ni si la fibra está doblada. Si la ONT no está en línea en la OLT, el BNG ni siquiera la ve: no hay sesión que mirar. Esa parte está en el curso de [GPON](https://aaramirez.github.io/gpon/temario.html).

**La activación de la ONT y la VLAN de acceso son de la OLT.** Antes de que exista una sesión, la OLT tiene que reconocer la ONT por su número de serie, asignarle sus perfiles y unir cada servicio a su VLAN. Si la OLT pone el Internet de Elena en la VLAN equivocada, los pedidos de sesión no llegan al BNG o llegan por donde el BNG no los espera. El BNG solo recibe lo que la OLT le entrega. Todo eso está en el curso de [OLT](https://aaramirez.github.io/olt/temario.html).

**El Wi-Fi y la configuración del equipo de la casa no son del BNG.** El **Wi-Fi**, nombre comercial de las redes inalámbricas IEEE 802.11, es la red sin cables de la casa. El nombre de la red, su clave, el canal o el usuario PPPoE cargado en la ONT se configuran desde la OLT o desde el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), en el curso de [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html). El equipo de la casa está en el curso de [ONT](https://aaramirez.github.io/ont/temario.html).

**La lista de clientes no vive en el BNG.** Quién es cliente, qué plan compró y si pagó lo deciden los sistemas del negocio, en el curso de [BSS](https://aaramirez.github.io/bss/temario.html), y lo publica RADIUS. Si un cliente que pagó sigue suspendido, el BNG casi nunca es el culpable: hizo lo que RADIUS le dijo.

*Diagrama: **Quién sabe qué.** Una tabla con cuatro columnas, una por equipo: la ONT, la OLT, la agregación y el BNG. Cada fila es una pregunta que alguien de soporte se hace ante un reclamo: ¿le llega luz?, ¿está autorizada la ONT?, ¿en qué VLAN viaja?, ¿quién es el cliente?, ¿qué dirección tiene?, ¿qué plan le aplica?, ¿está suspendido? Las celdas marcadas dicen qué equipo conoce la respuesta. La frontera es nítida: hasta la agregación se responden las preguntas de la luz y las etiquetas; las del cliente, solo en el BNG.* ([ver el diagrama](https://aaramirez.github.io/bng/01-que-es-un-bng.html#01-diagrama-5))

> **En la práctica.** Ante un «no tengo Internet», la primera pregunta divide el problema en dos. ¿La OLT ve la ONT en línea? Si no, el problema es óptico o de activación, y lo atiende quien cuida la fibra y la OLT. Si sí, la segunda pregunta es para el BNG: ¿hay sesión para ese cliente? Si no hay sesión, el problema está en la clave, en la VLAN o en RADIUS. Si hay sesión pero el cliente no navega, el problema está en la dirección, en los DNS o en la política, por ejemplo un cliente que quedó en el portal de pago. En la casa 14, la OLT veía la ONT y el BNG no tenía sesión: RADIUS no reconocía la línea `0/5/3:1` porque faltaba asociarla al contrato, y se resolvió sin mover a nadie.

Si las ideas de este capítulo (dirección IP, VLAN, Ethernet) son nuevas para ti, el curso de [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html) las explica desde cero, y el capítulo 20 de [Cómo funciona un telco](https://aaramirez.github.io/telco/20-aaa-y-radius.html) presenta RADIUS en una página.

La regla con la que Fibra Ejemplo arma su red, y con la que cierra este capítulo, es esta: **el BNG es el primer equipo que sabe quién es el cliente; antes de él solo hay puertos y etiquetas.**

### Pruébate

- **¿Cuáles son las cuatro tareas del BNG, en orden?**
  Respuesta: Abrir la sesión, preguntar a RADIUS, dar la dirección IP y aplicar la política del plan. En paralelo, lleva la cuenta: avisa a RADIUS cuándo empieza y termina cada sesión y cuántos datos se movieron.
- **En la analogía de la urbanización, ¿qué es la reja, qué es la caseta y qué es la lista de la administración?**
  Respuesta: La reja es la OLT, que deja pasar a las ONT autorizadas; la caseta es el BNG, que reconoce a cada cliente; la lista es el servidor RADIUS, alimentado por los sistemas del negocio.
- **¿Por qué el equipo cambió de nombre de BRAS a BNG?**
  Respuesta: Porque en 2006 la norma TR-101 pasó la red de agregación de ATM a Ethernet y adoptó un nombre nuevo para no confundir el equipo nuevo, que hace más cosas, con el BRAS de la era DSL sobre ATM. En la práctica se usan como sinónimos.
- **¿Qué se gana y qué se paga con un BNG centralizado?**
  Respuesta: Se gana en simplicidad y costo de operación: pocos equipos y pocos sitios. Se paga con más tráfico por la agregación, que lleva todo hasta el centro, y con más clientes afectados si ese sitio falla.
- **La OLT ve la ONT de un cliente en línea, pero el BNG no tiene sesión para él. ¿Dónde conviene buscar el problema?**
  Respuesta: En la apertura de la sesión: la clave o el usuario cargados en la ONT (con PPPoE), la línea que RADIUS no reconoce (con IPoE), la VLAN por la que llega el pedido o la respuesta de RADIUS. No es un problema de luz.
- **¿Por qué el BNG es uno de los equipos más grandes y caros de la red?**
  Respuesta: Porque además de reconocer a cada cliente al conectarse, está en el medio de todo su tráfico, todo el tiempo: cada paquete pasa por él y por las reglas de su plan.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué era ATM, por qué usaba celdas de 53 bytes y por qué las redes de agregación lo abandonaron por Ethernet?
   Pista: busca «ATM celdas 53 bytes historia» y «TR-101 migration to Ethernet».
2. ¿Qué es un número de sistema autónomo (ASN) como los que muestra bgp.he.net, y quién los reparte en tu región?
   Pista: busca «ASN LACNIC» o el registro regional de tu continente.
3. ¿Cómo funcionan las cachés que las plataformas de video instalan dentro de las redes de los operadores, y quién las paga?
   Pista: busca «Netflix Open Connect» o «Google Global Cache».
4. ¿Qué es MPLS y por qué muchas redes de agregación modernas lo usan en lugar de solo VLAN?
   Pista: el capítulo 21 de Cómo funciona un telco lo presenta; busca también «MPLS en la agregación de banda ancha».
5. Además de la fibra, ¿qué otras tecnologías de acceso (cable coaxial, redes móviles) tienen un equipo que cumple el papel del BNG, y cómo se llama en cada una?
   Pista: busca «CMTS cable» y «PGW UPF red móvil».

### Para saber más

- [De la casa al core, capítulo 19 de Cómo funciona un telco](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html) · lectura
- [TR-101: Migration to Ethernet-Based Broadband Aggregation (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-101-2-0-0.pdf) · norma
- [TR-178: Multi-service Broadband Network Architecture and Nodal Requirements (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-178-2-0-0.pdf) · norma
- [Broadband network gateway (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Broadband_network_gateway) · lectura
