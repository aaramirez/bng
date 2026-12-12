# BNG: la puerta de banda ancha

> El equipo que reconoce a cada cliente, le abre su sesión y le aplica lo que pagó: sesiones PPPoE e IPoE, AAA con RADIUS, asignación de direcciones IPv4 e IPv6, políticas de velocidad, CGNAT, escala y alta disponibilidad.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/bng/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/temario.html.

## Parte 1 · La puerta

Qué es el BNG, dónde está y qué hay dentro.

### 01. Qué es un BNG: la puerta entre el cliente e Internet

El equipo que convierte el tráfico de la OLT en clientes con nombre, dirección y plan, y dónde se ubica en la red.

- El mapa en un minuto: de la OLT al BNG y del BNG al core (resumen de «Cómo funciona un telco», capítulo 19)
- La analogía de la caseta de una urbanización: verifica, entrega el pase y dice por qué vías circular
- Las cuatro tareas del BNG: abrir la sesión, preguntar a RADIUS, dar la dirección y aplicar la política
- BRAS y BNG: el nombre viejo y el nuevo
- Dónde se ubica: centralizado o cerca de los clientes
- Lo que no hace el BNG: la luz y la VLAN de acceso son de la OLT (en «OLT»)

**Laboratorios**

- El recorrido del cliente: sigue un paquete desde la ONT, por la OLT y la agregación, hasta el BNG, y mira qué agrega o quita cada equipo

**Lo que te llevas:** El BNG es el primer equipo que sabe quién es el cliente; antes de él solo hay puertos y etiquetas.

### 02. El BNG por dentro: control, datos y BNG virtual

La parte que piensa y la parte que despacha, el BNG en hardware y en software, y la separación que permite crecer por partes.

- Plano de control y plano de datos: la recepción y los ascensores
- El BNG en un router de chasis
- El BNG virtual: software en servidores comunes
- Separar control y datos (CUPS, TR-459 del Broadband Forum)
- Fabricantes del mercado, como ejemplos
- Qué elegir según el tamaño del operador

**Laboratorios**

- Separa las piezas: mueve el control a la nube y deja los datos cerca de los clientes, y mira qué pasa con la latencia y con la capacidad

**Lo que te llevas:** Pensar y despachar son trabajos distintos; separarlos permite crecer en cada uno por su lado.

## Parte 2 · Las sesiones

Las dos formas de abrir la conexión de un cliente: PPPoE con usuario y clave, o IPoE identificando la línea.

### 03. PPPoE: la sesión con usuario y clave, paso a paso

Descubrir el BNG, negociar el enlace, autenticarse y recibir la dirección: cada mensaje de la sesión PPPoE y dónde puede fallar.

- La analogía de la llamada a una central: buscar quién atiende, presentarse, acordar las reglas y empezar a hablar
- El descubrimiento: PADI, PADO, PADR y PADS
- LCP: ponerse de acuerdo en las reglas del enlace
- La autenticación: PAP y CHAP
- IPCP e IPv6CP: recibir la dirección
- Mantener la sesión viva y cerrarla (PADT)
- El tamaño de paquete de 1492 y los sitios que no cargan
- Los errores más comunes: clave equivocada, sin respuesta del BNG y usuario duplicado

**Laboratorios**

- Sesión PPPoE paso a paso: avanza mensaje por mensaje desde el PADI hasta la dirección asignada, y mira el contenido de cada uno
- Rompe la sesión: equivoca la clave, apaga el BNG o duplica el usuario, y mira en qué mensaje se detiene y qué error queda

**Lo que te llevas:** Una sesión PPPoE avanza por etapas fijas; el mensaje donde se detiene dice cuál es la falla.

### 04. IPoE: la sesión sin usuario ni clave

El cliente pide dirección por DHCP y el BNG lo reconoce por la línea de donde viene: más simple para el cliente, distinto para el operador.

- Lo básico de DHCP está en «Cómo funciona un telco», capítulo 8: aquí, cómo lo usa el BNG
- Reconocer al cliente por la línea: la identificación que agrega la OLT
- La sesión IPoE: del primer pedido DHCP a la política aplicada
- Renovar la dirección y detectar que el cliente se fue
- PPPoE frente a IPoE: qué cambia para el cliente, el técnico y la red
- Migrar de PPPoE a IPoE sin cortar a nadie

**Laboratorios**

- Sesión IPoE paso a paso: mira el pedido DHCP con la identificación de línea, la consulta a RADIUS y la dirección asignada
- PPPoE o IPoE: compara las dos sesiones lado a lado en mensajes, tiempo de conexión y lo que hay que configurar en la ONT

**Lo que te llevas:** Con IPoE la identidad del cliente es su línea, no una clave: el equipo de la casa se vuelve intercambiable.

## Parte 3 · AAA: quién es, qué puede y cuánto usó

El BNG pregunta y RADIUS responde: así se aplican el plan, el corte y la reconexión en segundos.

### 05. RADIUS a fondo: pedidos, respuestas, atributos y contabilidad

La conversación entre el BNG y el servidor RADIUS, los atributos que llevan el plan del cliente y los registros que dicen cuánto usó.

- Autenticación, autorización y contabilidad: repaso en una línea (en «Cómo funciona un telco», capítulo 20)
- El pedido y la respuesta: Access-Request, Access-Accept y Access-Reject
- Atributos: lo que viaja en la respuesta (dirección, perfil, tiempos)
- Atributos propios de cada fabricante y por qué complican tener varias marcas
- Contabilidad: inicio, avisos intermedios y fin de sesión
- De dónde saca RADIUS los datos: la base de clientes y los sistemas del negocio (en «BSS»)
- Servidores RADIUS del mercado: FreeRADIUS y plataformas comerciales, como ejemplos

**Laboratorios**

- Responde como RADIUS: llegan pedidos de cinco clientes; acepta, rechaza o asigna un perfil según su estado de cuenta y mira qué recibe cada uno
- Lee la contabilidad: recorre los registros de inicio, intermedios y fin de una semana de un cliente y calcula su consumo

**Lo que te llevas:** El BNG no decide solo: pregunta a RADIUS, y la respuesta trae el plan escrito en atributos.

### 06. Cambiar en caliente: CoA, corte, portal de pago y reconexión

Cómo se cambia el plan, se suspende por mora y se reconecta al pagar sin que el cliente tenga que reiniciar nada.

- CoA: la orden que cambia una sesión que ya está abierta
- Desconectar a pedido: cuándo hay que cerrar la sesión
- El portal cautivo (*walled garden*): solo se puede entrar a pagar
- Cambio de plan de 200 a 500 Mbps sin reiniciar el equipo
- Prepago y postpago vistos desde el BNG
- El proceso completo de corte y reconexión está en «Cómo funciona un telco», capítulos 43 y 44

**Laboratorios**

- Corte y reconexión: deja vencer la factura de un cliente, mira cómo queda en el portal de pago, registra el pago y mira cuántos segundos tarda en volver a navegar
- Cambio de plan en caliente: sube un cliente de 200 a 500 Mbps con CoA y con desconexión, y compara lo que siente el cliente en cada caso

**Lo que te llevas:** La red obedece al negocio en segundos: el corte, la reconexión y el cambio de plan son órdenes a una sesión abierta.

## Parte 4 · Direcciones y velocidades

Lo que el BNG le entrega a cada sesión: su dirección, su velocidad y, cuando no alcanzan las direcciones, una parte de una compartida.

### 07. Asignación de direcciones: pools, IP fija e IPv6

De dónde sale la dirección de cada cliente, cómo se reparten los bloques, qué es una IP fija y cómo entra IPv6.

- Los pools de direcciones: el BNG reparte de un bloque
- Pool local o dirección que manda RADIUS
- La IP fija como producto
- El pool que se llena: qué pasa con el cliente número mil uno
- IPv6 en la sesión: un prefijo para toda la casa
- Doble pila: IPv4 e IPv6 en la misma sesión

**Laboratorios**

- Llena el pool: conecta clientes hasta agotar un bloque y mira qué pasa con el siguiente; luego agrega un bloque o activa CGNAT
- IPv6 en la casa: asigna un prefijo a una sesión y mira cómo se reparte entre los equipos de la casa

**Lo que te llevas:** Cada sesión recibe su dirección de un pool que hay que planificar; IPv6 resuelve la escasez, pero convive años con IPv4.

### 08. Políticas de velocidad: el plan que pagó cada cliente

Cómo el BNG hace que un plan de 200 Mbps sea de 200 y uno de 500 sea de 500, y cómo prioriza lo que no puede esperar.

- La analogía del peaje: limitar el paso de cada auto sin cerrar la autopista
- Recortar o encolar: policing y shaping
- Colas por cliente y colas jerárquicas (H-QoS)
- Ráfagas: por qué una descarga empieza más rápido
- Prioridades: voz y gestión antes que el resto (la QoS en general está en «Cómo funciona un telco», capítulo 26)
- Lo que se configura en la PON está en «OLT»; aquí, el límite por cliente
- Medir que el cliente recibe lo que paga

**Laboratorios**

- El peaje del plan: aplica a un cliente de 500 Mbps un límite por recorte y otro por cola, y mira la velocidad y la experiencia de una videollamada en cada caso
- La hora pico: llena el enlace del BNG con clientes de 200 y 500 Mbps y mira cómo las colas jerárquicas reparten lo que hay

**Lo que te llevas:** El plan comercial se vuelve una cola por cliente en el BNG: limitar con cola es más amable que recortar.

### 09. CGNAT: compartir direcciones públicas entre clientes

Cómo cientos de clientes salen a Internet por la misma dirección pública, qué servicios se rompen y qué registros exige la ley.

- Por qué hace falta: no quedan direcciones IPv4 (lo básico está en «Cómo funciona un telco», capítulo 5)
- Dos traducciones: la de la casa y la del operador
- Bloques de puertos por cliente: cuántos clientes por dirección pública
- Lo que se rompe: cámaras, juegos, servidores en casa y acceso remoto
- Registros para la justicia: saber quién usaba una dirección y un puerto a una hora
- La IP pública como producto y IPv6 como salida

**Laboratorios**

- Reparte los puertos: mueve el número de clientes por dirección y los puertos de cada uno, y mira cuántas direcciones públicas ahorras y cuándo un cliente se queda sin puertos
- ¿Quién era?: con una dirección pública, un puerto y una hora, busca en los registros qué cliente era

**Lo que te llevas:** CGNAT compra tiempo frente a la falta de direcciones, a cambio de servicios que se rompen y registros que hay que guardar.

## Parte 5 · Escala y continuidad

Un BNG atiende a decenas de miles de clientes: se dimensiona para el peor momento, se duplica y se vigila sesión por sesión.

### 10. Escala y alta disponibilidad: la noche en que vuelve la luz

Cuántas sesiones aguanta un BNG, qué pasa cuando todos se conectan a la vez y cómo se duplica para que una falla no tumbe a una ciudad.

- Dimensionar: sesiones totales, sesiones por segundo y tráfico
- La tormenta de sesiones cuando vuelve la luz en una zona
- Si RADIUS no responde: nadie entra, o entran con una regla de respaldo
- Dos BNG en espejo: sesiones sincronizadas y paso al de respaldo
- Repartir clientes entre varios BNG
- Actualizar el BNG sin cortar sesiones

**Laboratorios**

- Vuelve la luz: restablece la energía de una zona con 20 000 clientes y mira las sesiones por segundo, cuántos quedan esperando y cuánto tardan con y sin límite de tasa
- Falla el BNG: apaga el principal con y sin espejo, y mira cuántos clientes pierden la sesión y cuánto tardan en volver

**Lo que te llevas:** Un BNG se dimensiona para el peor minuto, no para el promedio, y siempre tiene a quién pasarle sus sesiones.

### 11. Operar el BNG: sesiones, diagnóstico y «conecta pero no navega»

Lo que el BNG sabe de cada sesión, cómo se diagnostica a un cliente que no navega y qué indicadores se vigilan todos los días.

- Buscar a un cliente: su sesión, su dirección, su perfil y desde cuándo está conectado
- Los motivos de cierre de sesión y lo que dice cada uno
- «Conecta pero no navega»: dirección, DNS, perfil de portal o CGNAT
- Indicadores diarios: sesiones activas, rechazos, pools y uso de CGNAT
- Las alarmas y el monitoreo de toda la red están en «NMS»
- La intercepción legal, en una línea: una obligación regulatoria que pasa por el BNG

**Laboratorios**

- Diagnostica la sesión: busca a cinco clientes que reclaman, lee su sesión y su motivo de cierre, y decide si es la clave, la cuenta, el pool o el equipo
- Tablero del BNG: mira un día de sesiones, rechazos y uso de pools, y encuentra la hora en que algo empezó a fallar

**Lo que te llevas:** Todo lo que le pasó a la sesión de un cliente queda en el BNG y en RADIUS: leerlo antes de mandar a nadie.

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

---

# El BNG por dentro: control, datos y BNG virtual

*Un BNG hace dos trabajos muy distintos: pensar, una vez por cliente, y despachar, millones de veces por segundo. Este capítulo abre el equipo, muestra cada parte en un router de chasis y en software, y explica por qué separarlas cambia la forma de crecer.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/02-el-bng-por-dentro.html.

Es martes por la tarde en la central Norte de Fibra Ejemplo, el operador ficticio de este curso. En una sala de reuniones están la gerente de finanzas, el jefe de red y una analista de planificación. Hay un problema bueno: Las Acacias se llena más rápido de lo previsto, se vende otro barrio al otro lado de la ciudad, y `BNG-NORTE-1` y `BNG-NORTE-2`, con unos cincuenta mil clientes cada uno, se acercan a la mitad de su capacidad, el límite que les permite tomar los clientes del otro si uno cae.

La gerente pregunta lo obvio: «¿Compramos un tercer equipo igual?». El jefe de red contesta con otra pregunta: «Depende de qué se nos está acabando. Si es la capacidad de abrir sesiones, una cosa; si es el tráfico, otra». La analista agrega una tercera opción que la gerente no conocía: «O separamos el BNG en dos: dejamos aquí la parte que mueve el tráfico y llevamos la que piensa a un centro de datos».

Para entender esa conversación hay que abrir el BNG: por dentro son dos trabajos distintos que se pueden comprar, ubicar y hacer crecer por separado.

*Diagrama: **Los dos pisos del BNG.** El equipo dibujado como un edificio de dos pisos. Arriba, el plano de control (rosado): la tabla de sesiones, los protocolos que abren la sesión (PPPoE y DHCP), el cliente RADIUS que pregunta por cada cliente y los protocolos de enrutamiento que le cuentan al resto de la red dónde están las direcciones. Abajo, el plano de datos (azul): la tabla de reenvío, las colas de cada plan, los filtros, los contadores y el CGNAT. Al costado, el plano de gestión (gris), por donde entran la configuración y el monitoreo. La flecha que sube lleva solo los paquetes de control, unos pocos por cliente; la que baja lleva las reglas que el control escribe. La flecha gruesa que cruza el piso de abajo es el tráfico de los clientes: más del 99,9 % de los paquetes nunca sube.* ([ver el diagrama](https://aaramirez.github.io/bng/02-el-bng-por-dentro.html#02-diagrama-1))

## Plano de control y plano de datos: la recepción y los ascensores

> **Imagínalo así.** Piensa en un hotel grande. En la recepción, una persona atiende a cada huésped que llega: busca su reserva, llama a la agencia si hay dudas, le entrega una tarjeta que abre su habitación y ciertos pisos, y anota la hora de llegada. Lo hace una vez por huésped, con calma, y cada caso puede ser distinto. Los ascensores, en cambio, no preguntan nada: leen la tarjeta y llevan a la persona al piso que la tarjeta permite, cientos de veces por hora, todo el día, siempre igual y muy rápido. Si la recepción se cae diez minutos, los huéspedes que ya tienen tarjeta siguen subiendo y bajando; solo los que llegan tienen que esperar.

Un **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo que reconoce a cada cliente y le abre su conexión, tiene esos mismos dos trabajos, y la industria les da nombre.

El **plano de control** (*control plane*) es la recepción. Atiende los mensajes con los que una casa pide conexión: los de **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet, la norma de las redes locales cableadas), con usuario y clave, o los de **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), con los que la casa pide una dirección en una sesión **IPoE** (*IP over Ethernet*, IP, el protocolo de Internet, sobre Ethernet), como en Las Acacias. Pregunta al servidor **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios por marcación) si el cliente existe y qué plan tiene, elige su dirección y guarda todo en la **tabla de sesiones** (*session table*). También habla con el resto de la red por **protocolos de enrutamiento** (*routing protocols*), como **BGP** (*Border Gateway Protocol*, protocolo de pasarela de frontera), para avisar «las direcciones de estos clientes se alcanzan por mí».

El **plano de datos** (*data plane*), también llamado **plano de usuario** (*user plane*) o **de reenvío** (*forwarding plane*), son los ascensores. Recibe cada paquete de cada cliente, mira a qué sesión pertenece, lo pasa por las reglas de su plan (la cola de 200 Mbps, los filtros y, si corresponde, el **CGNAT**, *Carrier-Grade NAT*, la traducción que comparte direcciones públicas entre clientes) y lo despacha hacia Internet o hacia la casa. No decide nada nuevo: obedece las reglas que el control escribió. Pero lo hace millones de veces por segundo.

Hay un tercer plano, el **plano de gestión** (*management plane*), por donde el personal y los sistemas configuran el equipo y leen sus contadores: la gerencia del hotel.

La diferencia de escala entre los dos primeros es enorme. Elena Paredes, la clienta de la casa 14 de Las Acacias, abre su sesión una vez y la mantiene días o semanas: unos pocos mensajes de control. Una sola noche de series de su casa, en cambio, son millones de paquetes. Por eso los dos planos se miden con unidades distintas: el control, en **sesiones por segundo** que puede abrir y en sesiones totales que puede recordar; los datos, en **Gbps** (gigabits por segundo) y en **Mpps** (millones de paquetes por segundo).

### Cómo se reparten el trabajo en una sesión

El plano de datos es el que recibe todo, porque está conectado a los puertos. Cuando la **ONT** (*Optical Network Terminal*, terminal de red óptica) de la casa 14 pide conexión, su pedido llega con la opción 82 que le agregó la **OLT** (*Optical Line Terminal*, terminal de línea óptica): el puerto de la casa. El plano de datos ve que no es tráfico común, sino un pedido de conexión y lo **sube** al plano de control. En la jerga a eso se le llama ***punt*** (patear hacia arriba). El control lo procesa, conversa con RADIUS y, cuando decide, **programa** el plano de datos: le instala la sesión de Elena con su dirección, su cola y sus filtros. Desde ese momento, el tráfico de la casa 14 ya no sube: se resuelve abajo.

*Diagrama: **Una sesión IPoE vista por dentro del BNG.** Cuatro participantes: la ONT de la casa 14, el plano de datos y el plano de control del BNG, y el servidor RADIUS; el tiempo corre hacia abajo. ① La ONT manda su pedido DHCP con la opción 82 de la OLT. ② El plano de datos lo reconoce como control y lo sube. ③ y ④ El control pregunta a RADIUS por la línea `OLT-NORTE-1 xpon 0/5/3:1` y recibe la política `PLAN-200`. ⑤ El control responde a la ONT con la dirección `100.64.12.37`, pasando por el plano de datos. ⑥ El control programa el plano de datos: sesión, cola de 200 Mbps y filtros. ⑦ El tráfico de Elena va y viene solo por el plano de datos. A la derecha, qué plano trabaja en cada fase. En la práctica DHCP son cuatro mensajes (capítulo 4); aquí se juntan en dos flechas.* ([ver el diagrama](https://aaramirez.github.io/bng/02-el-bng-por-dentro.html#02-diagrama-2))

Esta separación decide qué pasa cuando algo falla. Si el plano de control se satura, por ejemplo cuando vuelve la luz en una zona y miles de casas piden sesión a la vez, los clientes que ya estaban conectados siguen navegando, porque sus reglas están abajo. Si se satura el plano de datos, todos lo sienten, aunque nadie esté pidiendo sesión.

## El BNG en un router de chasis

La forma clásica del BNG, y la de Fibra Ejemplo en la central Norte, es un **router de chasis** (*chassis router*): un armario metálico con ranuras donde se insertan tarjetas, como libros en una biblioteca. Cada pieza tiene su plano.

- **Las tarjetas procesadoras de ruta** (*route processor*, RP; algunos fabricantes las llaman *routing engine* o tarjeta supervisora) son el cerebro: corren el sistema operativo, el plano de control y el de gestión. Siempre van de a dos: una trabaja y la otra espera, lista para tomar el control en segundos si la primera falla.
- **Las tarjetas de línea** (*line cards*) tienen los puertos, de 10, 100 o 400 Gbps, y el plano de datos. Cada una lleva uno o varios **procesadores de red** (*network processors*, NPU), chips diseñados para hacer una sola cosa muy rápido: leer un paquete, buscar su regla y despacharlo.
- **La fábrica de conmutación** (*switch fabric*) une todas las tarjetas de línea entre sí, para que un paquete que entra por una tarjeta salga por otra.
- **Las fuentes de energía y los ventiladores**, también duplicados: un chasis lleno consume varios kilovatios.

*Diagrama: **Un BNG de chasis, abierto.** El frente de un chasis con diez ranuras. En el centro, dos tarjetas procesadoras de ruta (RP 0, activa, y RP 1, en espera), con el plano de control. A los lados, ocho tarjetas de línea con sus puertos y sus procesadores de red, que son el plano de datos; abajo de cada una, cuántas sesiones tiene ancladas, unas cincuenta mil en total. Detrás, la fábrica de conmutación que une las tarjetas. Abajo, fuentes y ventiladores duplicados. Las flechas muestran el camino de un pedido de sesión (sube de la tarjeta de línea a la RP) y el de un paquete de video (entra por una tarjeta de línea, cruza la fábrica y sale por otra, sin tocar la RP).* ([ver el diagrama](https://aaramirez.github.io/bng/02-el-bng-por-dentro.html#02-diagrama-3))

Un detalle importa al diagnosticar: cada sesión queda **anclada** en una tarjeta de línea, la que tiene sus colas y sus contadores. Si esa tarjeta se reinicia, sus sesiones se caen, aunque el resto del chasis siga funcionando.

¿Cuánto aguanta un chasis? Depende del fabricante, del modelo y de las tarjetas, pero los grandes atienden del orden de cientos de miles de sesiones y varios terabits por segundo. Los de Fibra Ejemplo admiten 128 000 sesiones y 600 Gbps, con varios puertos de 100 Gbps, y trabajan cerca de la mitad. Con planes de 500 Mbps se agota antes el tráfico; con muchos clientes de planes chicos, la memoria de sesiones.

La ventaja del chasis es que todo viene probado de fábrica, con el reenvío en chips especializados, y es muy estable. La desventaja es que crece **en bloques**: si se llena el control, hay que comprar otro chasis entero, aunque sobre capacidad de tráfico, y al revés. Y todo lo del chasis, las tarjetas, el software y el soporte, viene de un solo fabricante.

## El BNG virtual: software en servidores comunes

La otra forma es un **BNG virtual** (*virtual BNG*, vBNG): el mismo trabajo hecho por un programa que corre en **servidores** (*servers*) comunes, los mismos que se usan en cualquier **centro de datos** (*data center*). Aplica la **NFV** (*Network Functions Virtualization*, virtualización de funciones de red), la idea de convertir equipos dedicados en software, que el organismo europeo de normas **ETSI** (*European Telecommunications Standards Institute*, Instituto Europeo de Normas de Telecomunicaciones) impulsó desde 2012. El capítulo 49 de [Cómo funciona un telco](https://aaramirez.github.io/telco/49-hacia-donde-va.html) presenta la idea en general; aquí, lo que significa para el BNG.

El software del BNG puede correr como **máquina virtual** (*virtual machine*), un computador simulado dentro de otro, o como **contenedores** (*containers*), paquetes más livianos que comparten el sistema operativo, administrados con herramientas como **Kubernetes**, la plataforma de código abierto que arranca, reparte y repara contenedores. A los diseñados así desde el principio se les llama ***cloud-native*** (nativos de la nube).

Para el plano de control, el software es una gran noticia: abrir sesiones, hablar con RADIUS y guardar tablas es trabajo de procesador común. Crecer es agregar servidores, sin esperar que llegue una caja.

Para el plano de datos, el software tiene que esforzarse. Un procesador común no fue diseñado para despachar millones de paquetes por segundo. Los vBNG usan técnicas para acercarse: **DPDK** (*Data Plane Development Kit*, kit de desarrollo del plano de datos), un conjunto de bibliotecas de código abierto que deja que el programa lea los paquetes directo de la tarjeta de red, sin pasar por el sistema operativo, dedicando núcleos del procesador solo a eso; y **SR-IOV** (*Single Root I/O Virtualization*, virtualización de entrada y salida de raíz única), que permite que una tarjeta de red física se presente como varias, una para cada máquina virtual. Con eso, un servidor bien configurado mueve decenas de Gbps, o más de cien con tarjetas modernas, pero gasta muchos núcleos y energía por cada gigabit, y su rendimiento depende del tamaño de los paquetes, de las colas y del CGNAT.

La conclusión práctica la resume una frase que repiten los operadores: **el control se lleva bien con el software; los datos, no siempre.** Para pocos clientes o planes chicos, un vBNG entero en un par de servidores es una solución barata y flexible. Para cien mil clientes con planes de 500 Mbps, mover todo ese tráfico en servidores comunes puede salir más caro que en chips especializados.

### Práctica (en el navegador): Cómo se prueba un BNG sin clientes de verdad

Antes de poner un BNG en servicio, los operadores lo prueban con un simulador que se hace pasar por miles de casas. Vas a mirar la configuración de uno de código abierto y gratuito, BNG Blaster, sin instalar nada.

1. Abre la página de [configuración de sesiones de BNG Blaster](https://rtbrick.github.io/bngblaster/configuration/sessions.html).
2. Busca el parámetro `count` (cuántas casas simula) y el parámetro `start-rate`, con su valor por defecto.
3. Busca `max-outstanding` y `iterate-vlan-outer`, y lee qué hace cada uno.
4. Abre después la página de [flujos de tráfico](https://rtbrick.github.io/bngblaster/streams.html) (*traffic streams*) y mira qué mide para cada flujo.

**Qué observar:** el simulador prueba los dos planos por separado. `start-rate` son **sesiones por segundo**, el número que mide al plano de control (por defecto, 400), y `max-outstanding` cuántas sesiones pueden estar a medio abrir a la vez. Los flujos de tráfico, en cambio, miden velocidad, pérdida y demora: el plano de datos. `iterate-vlan-outer` dice en qué orden recorre las dos etiquetas de VLAN de cada casa, como la pareja 2010/1301 de Elena. Es una herramienta de laboratorio: nunca se apunta a la red de otro.

## Separar control y datos: CUPS y TR-459

Si el control se lleva bien con el software y los datos prefieren chips especializados, ¿por qué tienen que estar en la misma caja? Esa pregunta dio origen a la **separación de control y datos**, conocida por su sigla en inglés: **CUPS** (*Control and User Plane Separation*, separación de los planos de control y de usuario).

Nació en las redes móviles. El **3GPP** (*3rd Generation Partnership Project*, proyecto de asociación de tercera generación), el consorcio que escribe las normas de la telefonía celular, la incorporó en 2017 (*Release* 14) a los equipos que hacen en la red móvil un trabajo parecido al del BNG. Para eso creó un protocolo con el que el control le dicta las reglas a los equipos de datos: el **PFCP** (*Packet Forwarding Control Protocol*, protocolo de control del reenvío de paquetes), definido en la especificación TS 29.244.

En 2020, el **Broadband Forum**, el consorcio de fabricantes y operadores que escribe las normas de banda ancha, publicó **TR-459** (*Technical Report 459*, informe técnico 459), que aplica la misma idea a la banda ancha fija y la llama **BNG desagregado** (*Disaggregated BNG*, DBNG). Hay una pieza de control, el **BNG-CP** (*Control Plane*), y una o varias piezas de datos, los **BNG-UP** (*User Plane*). Entre ellas, TR-459 define tres interfaces:

- **SCi** (*State Control Interface*, interfaz de control de estado): por ella el control instala, cambia y borra las reglas de cada sesión en el plano de datos. Usa PFCP, al que el Broadband Forum le agregó los datos propios de la banda ancha fija, como las etiquetas de **VLAN** (*Virtual Local Area Network*, red de área local virtual) o la información de línea.
- **CPRi** (*Control Packet Redirection Interface*, interfaz de redirección de paquetes de control): por ella el plano de datos le reenvía al control los pedidos de las casas (el **PADI**, *PPPoE Active Discovery Initiation*, el primer mensaje de PPPoE, o el pedido DHCP de IPoE), metidos en túneles **GTP-U** (*GPRS Tunnelling Protocol – User plane*, protocolo de túneles de GPRS, el servicio de datos de la telefonía celular, para el plano de usuario), el mismo tipo de túnel que usan las redes móviles. Es el *punt*, pero a distancia.
- **Mi** (*Management Interface*, interfaz de gestión): para la configuración que no es de una sesión, como puertos o direcciones de la propia pieza. La norma la nombra pero deja su detalle a cada implementación.

*Diagrama: **El BNG desagregado de TR-459.** A la derecha, un centro de datos regional con el BNG-CP. A la izquierda, tres centrales, cada una con sus OLT y un BNG-UP; una de ellas es la central Norte, con Las Acacias y los servidores `radius-1` y `radius-2`, a los que el control consulta a distancia. Del BNG-CP salen tres líneas hacia cada BNG-UP: SCi (PFCP, las reglas de cada sesión), CPRi (túneles GTP-U con los pedidos de las casas) y Mi (gestión). La línea gruesa del tráfico de los clientes sale de cada BNG-UP directo al **core** (núcleo de la red) y a Internet, sin pasar por el centro de datos. Abajo a la derecha, la regla de la norma: un control para muchos planos de datos.* ([ver el diagrama](https://aaramirez.github.io/bng/02-el-bng-por-dentro.html#02-diagrama-4))

Separar trae tres beneficios. **Crecer por partes**: si faltan sesiones por segundo, se agregan servidores al control; si falta tráfico, un plano de datos en la central que lo necesita. **Un solo cerebro para muchas centrales**: un BNG-CP maneja varios BNG-UP, así que planes, **pools** (conjuntos de direcciones) y políticas se configuran en un lugar. Y **elegir cada pieza por su trabajo**: el control en servidores, los datos en chips especializados cerca de los clientes.

Tiene también un costo, y conviene verlo antes de decidir: **la distancia entre las dos piezas se suma a cada pedido de control**. Cada mensaje de la casa que tiene que subir al control cruza ahora una red hasta el centro de datos, ida y vuelta. Una sesión IPoE tiene pocos cruces; una PPPoE, con su descubrimiento, su negociación, su autenticación y la entrega de dirección, tiene varios más. Con el control a 2 milisegundos no se nota; con el control en una nube a 80 milisegundos, abrir una sesión PPPoE puede tardar casi un segundo. El tráfico de los clientes, en cambio, no se entera, porque nunca sube.

Y una falla nueva: **el enlace entre las piezas**. Si se corta, en la mayoría de las implementaciones las sesiones que ya estaban abiertas siguen navegando, porque sus reglas están en el plano de datos, pero no se pueden abrir sesiones nuevas ni cambiar las existentes: ni un cambio de plan, ni un corte por mora, ni una reconexión. Es la recepción del hotel caída: los huéspedes con tarjeta suben y bajan; los que llegan esperan en el lobby.

Pruébalo: mueve el control lejos de los clientes y mira qué cambia y qué no.

> **Laboratorio interactivo: Separa las piezas**
>
> Elige cómo está armado el BNG: todo junto en la central, separado con el control en un centro de datos, o entero en un centro de datos. Mueve la distancia hasta el centro de datos y el número de clientes, cambia entre IPoE y PPPoE, y corta el enlace entre la central y el centro de datos. Mira cuánto tarda en abrirse una sesión, cuánto se demora cada paquete de una videollamada, cuántos equipos hay que operar y qué les pasa a los clientes cuando se corta el enlace.
>
> Valores de ejemplo: cada plano de datos o chasis atiende 50 000 clientes; en la hora pico cada cliente usa en promedio 3 Mbps; un servidor de vBNG mueve 80 Gbps. Una sesión IPoE cruza 4 veces entre las piezas separadas y una PPPoE, 10. Con el BNG virtual entero lejos, control y datos están juntos en el centro de datos: no hay que programar un plano de datos remoto por SCi, así que cada sesión cruza una vez menos (3 y 9), pero por el enlace pasa todo el tráfico.
>
> Se usa en la página: https://aaramirez.github.io/bng/02-el-bng-por-dentro.html#02-lab-1

### Práctica (en la terminal): ¿A cuántos milisegundos está la nube?

Si el control de un BNG se fuera a una nube pública, cada pedido de sesión tendría que ir y volver hasta allá. Vas a medir esa distancia desde tu casa con `curl`, que en Windows 10 y 11 ya viene instalado. El comando solo abre una conexión cifrada a un punto de acceso público de una nube y la cierra: no descarga nada ni necesita cuenta.

```
# Windows
curl.exe -s -o NUL -w "%{time_connect}\n" https://dynamodb.sa-east-1.amazonaws.com
curl.exe -s -o NUL -w "%{time_connect}\n" https://dynamodb.us-east-1.amazonaws.com
curl.exe -s -o NUL -w "%{time_connect}\n" https://dynamodb.eu-west-1.amazonaws.com

# macOS y Linux
curl -s -o /dev/null -w "%{time_connect}\n" https://dynamodb.sa-east-1.amazonaws.com
curl -s -o /dev/null -w "%{time_connect}\n" https://dynamodb.us-east-1.amazonaws.com
curl -s -o /dev/null -w "%{time_connect}\n" https://dynamodb.eu-west-1.amazonaws.com
```

1. Cada línea imprime un número en segundos: lo que tardó en abrirse la conexión, que es aproximadamente una ida y vuelta. Las tres regiones son São Paulo, el norte de Virginia en Estados Unidos e Irlanda.
2. Repite cada comando tres veces y quédate con el menor valor de cada región.
3. Multiplica ese valor por 10, unas diez idas y vueltas entre las dos piezas para abrir una sesión PPPoE, y por 4 para una IPoE.

**Qué observar:** el número depende de dónde vives y de tu operador; desde muchas ciudades de Latinoamérica va de unos 20 a más de 150 milisegundos. Si el control de un BNG estuviera ahí, abrir una sesión PPPoE sumaría ese valor diez veces, mientras que un control en la misma ciudad suma uno o dos milisegundos por cruce. Por eso los operadores ponen el BNG-CP en sus propios centros de datos regionales, no al otro lado del continente. La medida incluye el tramo de tu casa a tu operador: tómala como una cota alta.

## Fabricantes del mercado, como ejemplos

Los grandes fabricantes de equipos de red venden BNG en las tres formas. Como **ejemplos públicos del mercado**, no como recomendación ni como lo que usa un operador en particular:

- **De chasis**: Cisco con la familia ASR 9000, Juniper con la serie MX, Nokia con la familia 7750 SR, Huawei con las familias NetEngine 8000 y ME60, y ZTE con la familia ZXR10 M6000-S.
- **Virtuales y desagregados**: Cisco ofrece cnBNG, con el control en contenedores; Juniper, su BNG con CUPS; Nokia, un control llamado MAG-c; y hay empresas que nacieron con el software, como RtBrick, que corre el BNG sobre switches de marca blanca (*white box*), equipos de hardware genérico, o 6WIND, con un vBNG para servidores.
- **Para operadores chicos**: equipos como los de MikroTik, cuyo sistema RouterOS trae servidor PPPoE, o programas de código abierto para Linux como accel-ppp, que atienden de cientos a algunos miles de clientes en un servidor.

Dos cosas cambian de una marca a otra. La primera, la **forma de configurar**: cada fabricante tiene su propia línea de comandos y su propio modelo de datos, aunque cada vez más ofrecen **NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red) con modelos **YANG** (*Yet Another Next Generation*, el lenguaje con que se describen esos modelos), que permiten configurarlos desde programas; el curso [Automatizar el BNG](https://aaramirez.github.io/automatizacion-del-bng/temario.html) lo trata a fondo. La segunda, los **atributos propios** que cada marca espera recibir de RADIUS para aplicar un plan, que el capítulo 5 explica.

TR-459 permite, en teoría, mezclar un control de una marca con planos de datos de otra; en la práctica, casi todos los despliegues usan las dos piezas del mismo fabricante.

## Qué elegir según el tamaño del operador

No hay una respuesta única: deciden los clientes, el tráfico, las centrales y cuánto sabe el operador manejar software.

*Diagrama: **Tres formas de tener un BNG.** Una tabla con tres columnas: router de chasis, BNG virtual entero y BNG desagregado (CUPS). Cada fila es un criterio: para cuántos clientes suele convenir, cómo crece, dónde corre el reenvío, qué pasa si se corta el enlace con el centro de datos, cuántas cajas se configuran y qué hay que saber para operarlo. Las celdas resaltadas marcan dónde es más fuerte cada forma. Abajo, una flecha de tamaño de operador, de unos pocos miles a varios cientos de miles de clientes, con la forma que más se ve en cada tramo.* ([ver el diagrama](https://aaramirez.github.io/bng/02-el-bng-por-dentro.html#02-diagrama-5))

**Un operador chico**, con unos pocos miles de clientes en una ciudad, suele empezar con un BNG integrado en un router mediano o con un BNG en software sobre un par de servidores. Lo importante es tener dos, para que uno tome los clientes del otro; un control separado aporta poco con una sola central.

**Un operador mediano**, de decenas de miles a unos doscientos mil clientes en pocas centrales, como Fibra Ejemplo, suele tener pares de chasis por central: estables, conocidos y con el reenvío en chips especializados. Su desafío es la repetición: un plan nuevo hay que cargarlo en cada par.

**Un operador grande**, con cientos de miles o millones de clientes en muchas centrales, es el que más gana con CUPS: un control central, en sus centros de datos, y planos de datos en cada central, cerca de los clientes y de las **cachés** (*caches*), los servidores con copias del video más visto. A cambio, opera la red que une las piezas y maneja software como un centro de datos.

Volvamos a la sala de reuniones de la central Norte. Con los números en la mano, el jefe de red explica que en `BNG-NORTE-1` y `BNG-NORTE-2` se está acabando el tráfico, por los planes de 500 Mbps, y no la capacidad de abrir sesiones. Para el otro barrio, en otra central, la analista propone un tercer camino: un plano de datos allá y, cuando se renueven los chasis, un control común en un centro de datos regional para las dos centrales. La gerente lo resume: «Compramos tráfico donde falta tráfico, y cerebro una sola vez». Cómo encaja ese control con RADIUS, los sistemas del negocio y el resto de las plataformas es tema del curso [Arquitectura de los sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html).

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región virtualizó su BNG en servidores para un piloto. El control funcionó desde el primer día. El tráfico no: en la hora pico, con los primeros clientes de planes altos, los servidores llegaban al límite de sus núcleos y la velocidad medida quedaba por debajo de lo contratado. La salida fue separar: el control quedó en los servidores y el reenvío pasó a un equipo con chips especializados. La lección: medir por separado sesiones por segundo y gigabits, porque no se resuelven con lo mismo.

> **En la práctica.** Cuando el **NOC** (*Network Operations Center*, centro de operaciones de red) lee «el BNG está con carga alta», la primera pregunta es en qué plano. Si es el control, los conectados navegan bien, pero los que reinician el router tardan en volver: hay que mirar las sesiones por segundo y la respuesta de RADIUS. Si es el plano de datos, todos sienten lentitud a la vez, sobre todo en la hora pico: hay que mirar el tráfico de los puertos y de las tarjetas de línea. Con un BNG desagregado hay una tercera pregunta: ¿está bien el enlace entre control y datos?

La regla que Fibra Ejemplo usa para decidir, y con la que cierra este capítulo: **pensar y despachar son trabajos distintos; separarlos permite crecer en cada uno por su lado.**

### Pruébate

- **¿Qué hace el plano de control de un BNG y qué hace el plano de datos?**
  Respuesta: El control abre las sesiones, pregunta a RADIUS, elige la dirección, guarda la tabla de sesiones y habla con el resto de la red; los datos reciben cada paquete, le aplican las reglas de su sesión (cola, filtros, CGNAT) y lo despachan.
- **En la analogía del hotel, ¿qué pasa con los huéspedes si la recepción se cae diez minutos, y qué equivale en el BNG?**
  Respuesta: Los que ya tienen tarjeta siguen usando los ascensores; los que llegan esperan. En el BNG, los clientes con sesión abierta siguen navegando y los que piden sesión nueva no la consiguen.
- **¿Con qué unidades se mide cada plano?**
  Respuesta: El control, en sesiones por segundo y sesiones totales; los datos, en Gbps y en millones de paquetes por segundo.
- **¿Qué significa que una sesión está «anclada» en una tarjeta de línea?**
  Respuesta: Que sus colas y contadores viven en esa tarjeta; si la tarjeta se reinicia, esas sesiones se caen aunque el resto del chasis siga funcionando.
- **¿Qué son SCi y CPRi en TR-459?**
  Respuesta: SCi es la interfaz por la que el control instala las reglas de cada sesión en el plano de datos, con PFCP; CPRi es la que lleva los pedidos de las casas del plano de datos al control, en túneles GTP-U.
- **¿Por qué alejar el control de los clientes alarga la apertura de una sesión pero no la videollamada?**
  Respuesta: Porque cada mensaje de control cruza la distancia entre las piezas, y una sesión tiene varios; el tráfico del cliente se resuelve en el plano de datos, cerca de la casa, y nunca sube al control.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una TCAM y por qué los routers la usan para buscar reglas en un solo paso?
   Pista: busca «TCAM memoria direccionable por contenido router».
2. ¿Qué hace la técnica de *polling* de DPDK y por qué un núcleo dedicado a ella aparece siempre al 100 % de uso?
   Pista: busca «DPDK poll mode driver».
3. ¿Qué es un switch de marca blanca y qué papel juegan sistemas operativos abiertos como SONiC?
   Pista: busca «white box switch SONiC».
4. ¿Cómo funciona el túnel GTP-U en una red móvil y qué es un TEID?
   Pista: busca «GTP-U TEID 3GPP TS 29.281».
5. ¿En qué se diferencia anunciar los pools del BNG por iBGP de redistribuirlos en el protocolo interno de la red, y por qué conviene resumirlos en pocos prefijos?
   Pista: busca «iBGP vs IGP redistribution subscriber pools» y «route summarization».

### Para saber más

- [TR-459: Control and User Plane Separation for a disaggregated BNG (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-459-1-0-0.pdf) · norma
- [CUPS en las redes móviles (3GPP, inglés)](https://www.3gpp.org/technologies/cups) · lectura
- [Virtualización de funciones de red (ETSI, inglés)](https://www.etsi.org/technologies/nfv) · lectura
- [RFC 7426: los planos de una red definida por software (inglés)](https://www.rfc-editor.org/rfc/rfc7426) · norma
- [Hacia dónde va, capítulo 49 de Cómo funciona un telco](https://aaramirez.github.io/telco/49-hacia-donde-va.html) · lectura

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

---

# Cambiar en caliente: CoA, corte, portal de pago y reconexión

*Un cliente sube de plan, otro deja de pagar, un tercero paga a medianoche. En los tres casos la sesión ya está abierta y nadie va a reiniciar nada. Este capítulo muestra cómo se le da una orden nueva a una sesión viva, cuándo hay que cerrarla y cómo funciona el portal de pago desde el BNG.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/06-cambiar-en-caliente.html.

Domingo, 20:30. Elena Paredes está en una videollamada con su hermana cuando decide, por fin, subir su plan de 200 a 500 Mbps. Lo hace desde la aplicación de Fibra Ejemplo, en el celular, sin cortar la llamada. Aprieta «Confirmar». La aplicación dice «¡Listo! Ya tienes 500 Mbps». Y la videollamada se congela.

Un minuto después vuelve todo, y la prueba de velocidad marca 500. Elena queda contenta con la velocidad, pero no con el corte. El lunes, su vecina de la casa 52, Ana Torres, hace lo mismo y no nota nada: ni un congelamiento, ni un segundo sin Internet.

La diferencia es el tema de este capítulo. Con Elena, el cambio llegó como un cierre de sesión; con su vecina, como una orden que cambió la sesión abierta sin tocarla. Las mismas dos herramientas sirven para suspender a quien no pagó y reconectarlo cuando paga.

> **Imagínalo así.** Vuelve a la caseta de la urbanización. Hasta ahora, la caseta llamaba a la administración cuando llegaba un auto. Pero a veces es la administración la que necesita llamar a la caseta: «al auto de la casa 14, que ya está adentro, cámbiale el pase verde por uno dorado». El guardia busca el auto, le cambia el pase sin hacerlo salir y confirma: «hecho». Si no encuentra el auto o no tiene pases dorados, contesta «no pude», y la administración decide otra cosa: pedirle al guardia que haga salir al auto para que vuelva a entrar, y esta vez reciba el pase nuevo en la puerta.

## CoA: la orden que cambia una sesión abierta

En el capítulo 5, el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo por el que entra a Internet cada casa del barrio, le pregunta a **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios por marcación), el sistema que guarda la ficha de cada cliente, solo cuando abre una sesión. Si el plan cambia con la sesión abierta, nadie pregunta nada.

Para eso existe **CoA** (*Change of Authorization*, cambio de autorización), definido en la **[RFC 5176](https://www.rfc-editor.org/rfc/rfc5176)**. Con CoA la conversación se invierte: otro sistema le habla al BNG sin que el BNG haya preguntado, y le dice «a esta sesión, cámbiale estas condiciones». La norma usa nombres propios para los dos lados: el que manda la orden es el **cliente de autorización dinámica** (*Dynamic Authorization Client*, DAC) y el BNG, que la recibe, es el **servidor de autorización dinámica** (*Dynamic Authorization Server*, DAS). Los papeles quedan al revés que en la autenticación: aquí el BNG es el que escucha, en el puerto 3799 de **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario), el transporte sin saludo previo.

El mensaje se llama **CoA-Request** (pedido de cambio de autorización) y tiene dos partes:

- **A quién**: los atributos que identifican la sesión. Lo más seguro es `Acct-Session-Id`, el identificador que el BNG mandó en el Start; también se usan el `User-Name`, el `NAS-Port-Id` o la `Framed-IP-Address`. La sesión tiene que quedar identificada sin ambigüedad: una y solo una.
- **Qué cambiar**: los atributos nuevos, los mismos que vendrían en un Access-Accept. Para subir a Elena, `Perfil-Plan = "PLAN-500"`, el atributo de perfil de la marca del BNG (capítulo 5).

El BNG busca la sesión, aplica el cambio y contesta con uno de dos mensajes. **CoA-ACK** (confirmación): «hecho». **CoA-NAK** (rechazo): «no pude», casi siempre con un atributo `Error-Cause` que dice por qué. Los motivos que más aparecen en la operación:

| Código | Nombre en la norma | Qué quiere decir en la práctica |
|---|---|---|
| 503 | *Session Context Not Found* | No hay ninguna sesión con esos datos: el cliente se desconectó, o la orden fue al BNG equivocado. |
| 401 | *Unsupported Attribute* | El BNG no sabe cambiar ese atributo en caliente. |
| 407 | *Invalid Attribute Value* | El valor no sirve, por ejemplo un perfil que no existe en ese BNG. |
| 404 | *Invalid Request* | Al pedido le falta algo o está mal armado. |
| 506 | *Resources Unavailable* | El BNG está demasiado ocupado para atenderlo ahora. |

*Diagrama: **Un cambio de plan con CoA, y su plan B.** Tres participantes: el servicio de órdenes, que hace de cliente de autorización dinámica, `BNG-NORTE-1` y la casa 14; el tiempo corre hacia abajo. ① El servicio de órdenes manda un CoA-Request al puerto 3799 con el identificador de la sesión de Elena y el perfil `PLAN-500`. ② El BNG busca la sesión y cambia sus colas, sin mandarle nada a la casa: la casa solo nota que va más rápido. ③ El BNG contesta CoA-ACK. Debajo, separado por una línea, el camino del rechazo: ④ CoA-NAK con `Error-Cause = 401`, ⑤ un Disconnect-Request, ⑥ Disconnect-ACK, y la casa pierde la sesión hasta volver a abrirla, ahora con el plan nuevo. A la derecha, cuánto tarda cada camino: un segundo arriba, desde segundos hasta un minuto abajo.* ([ver el diagrama](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html#06-diagrama-1))

¿Quién manda el CoA? En los ejemplos de libro, el servidor RADIUS. En la operación real, muchas veces es el **servicio de órdenes**, el sistema que traduce las decisiones del negocio en cambios de la red (capítulo 5): escribe la ficha nueva en la base de suscriptores y, enseguida, manda el CoA para que la sesión abierta se entere. Cómo se arma y se manda un CoA desde un programa, y cómo se organiza ese servicio con sus colas y reintentos, es tema de [Automatizar el BNG](https://aaramirez.github.io/automatizacion-del-bng/temario.html); el formato del mensaje en bytes, de [RADIUS y AAA](https://aaramirez.github.io/radius-y-aaa/temario.html).

Una precaución de seguridad: un CoA puede suspender a un cliente o regalarle 500 Mbps, así que el BNG no acepta órdenes de cualquiera. Tiene una lista corta de sistemas autorizados a mandarle CoA, cada uno con su secreto compartido, y descarta todo lo demás.

### Práctica (en la terminal): Busca los puertos de RADIUS en el registro oficial

La **IANA** (*Internet Assigned Numbers Authority*, autoridad de números asignados de Internet) publica la lista oficial de puertos como un archivo de texto con columnas separadas por comas. Vas a descargarla y buscar los tres puertos de este capítulo y del anterior. Solo lees un archivo público.

```
# Windows (PowerShell)
curl.exe -s https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.csv | Select-String ',1812,udp|,1813,udp|,3799,udp'

# macOS y Linux
curl -s https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.csv | grep -E ',(1812|1813|3799),udp'
```

1. Anota el nombre de servicio de cada puerto (la primera columna) y el documento que lo respalda (la que dice `RFC`).
2. Fíjate cuál de los tres es el que escucha el BNG y cuáles escucha el servidor RADIUS.

**Qué observar:** aparecen `radius` (1812), `radius-acct` (1813) y `radius-dynauth` (3799), «autorización dinámica», el nombre técnico del CoA. Los dos primeros los escucha el servidor; el tercero, el BNG. El 3799 cita la [RFC 3576](https://www.rfc-editor.org/rfc/rfc3576), la primera versión de CoA, que la [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176) reemplazó en 2008. Algunos fabricantes usan por defecto otro puerto para recibir CoA, y hay que configurarlo igual en los dos lados.

## Desconectar a pedido: cuándo hay que cerrar la sesión

La misma [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176) define una segunda orden, más drástica: el **Disconnect-Request** (pedido de desconexión). No cambia nada: cierra la sesión. El BNG contesta **Disconnect-ACK** o **Disconnect-NAK**, y manda a la contabilidad un Stop con el motivo `Admin-Reset`, que dice «la cerró el operador a propósito».

Cerrar una sesión deja al cliente sin Internet hasta que abre otra, así que se usa solo en cuatro situaciones:

- **El cambio no se puede hacer en caliente.** Es el plan B del CoA: si el BNG contesta NAK porque no sabe cambiar ese atributo, se cierra la sesión y la nueva entra con las condiciones nuevas. Pasa sobre todo con la dirección: cambiar la dirección de una sesión abierta, por ejemplo al activar una IP fija, casi siempre exige una sesión nueva.
- **La relación terminó.** Una baja definitiva, un fraude o un equipo que no es de nadie: no hay nada que mantener.
- **La sesión quedó colgada.** El BNG cree que la casa sigue ahí, pero la casa ya abrió otra por otro camino, o la sesión quedó en un estado raro. Cerrarla limpia el lugar.
- **Mantenimiento.** Para mover clientes de un BNG a otro antes de una ventana de trabajo, se cierran sus sesiones de a poco y cada una se vuelve a abrir en el otro equipo.

Lo que vive el cliente depende del tipo de sesión. Con **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet), el BNG le avisa al router de la casa (la HGU, la ONT con router) con un **PADT** (*PPPoE Active Discovery Terminate*, fin de la sesión PPPoE) y el router vuelve a marcar en pocos segundos; si no tiene IP fija, puede volver con otra dirección. Con **IPoE** (*IP over Ethernet*, IP sobre Ethernet) no hay ningún mensaje que avisarle a la casa: el router no se entera y sigue usando su dirección. Muchos BNG vuelven a crear la sesión en cuanto llega el siguiente pedido **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos) o el primer paquete de la casa, y eso puede tardar de segundos a un minuto. Si el BNG no está configurado para eso, la casa queda sin servicio hasta que renueve su dirección: con la concesión de una hora de Fibra Ejemplo, que se renueva a los 30 minutos, hasta media hora.

*Diagrama: **El mismo Disconnect, dos sesiones distintas.** Dos columnas, cada una con el servicio de órdenes, el BNG y el router de la casa (la HGU). A la izquierda, PPPoE: el BNG cierra la sesión, le manda un PADT al router y el router vuelve a abrir una sesión nueva en unos segundos, quizás con otra dirección. A la derecha, IPoE: el BNG cierra la sesión pero no tiene cómo avisarle a la casa; el router sigue mandando tráfico, que se descarta, hasta que su siguiente pedido DHCP o su primer paquete hace que el BNG cree una sesión nueva. Debajo de cada columna, una barra de tiempo con el hueco sin servicio que vive el cliente: corto y con posible cambio de dirección en PPPoE, más largo y con la misma dirección en IPoE (hasta media hora si el BNG espera la renovación).* ([ver el diagrama](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html#06-diagrama-2))

Eso es lo que le pasó a Elena el domingo. El servicio de órdenes mandó un CoA con `PLAN-500` y `BNG-NORTE-1`, que tenía una versión de software vieja, contestó NAK con el código 401: no sabía cambiar ese perfil en caliente. El servicio de órdenes pasó al plan B, la desconexión, y la sesión IPoE de Elena tardó un minuto en volver. Esa misma noche el área de red actualizó el equipo, y el lunes Ana, la vecina de la casa 52, subió de plan con un CoA limpio.

## El portal de pago: solo se puede entrar a pagar

Cuando un cliente no paga, el BNG no lo corta: le cambia el perfil. Recibe, por CoA o en su próximo Access-Accept, el perfil `SUSPENDIDO`, que arma lo que se conoce como **portal cautivo** (*captive portal*) o **jardín amurallado** (*walled garden*): la sesión sigue abierta, la casa tiene dirección, pero solo puede llegar a unos pocos lugares, y todo lo demás la lleva a la página de pago. Por qué esto conviene más que cortar está en el capítulo 44 de [Cómo funciona un telco](https://aaramirez.github.io/telco/44-corte-y-reconexion.html); aquí importa cómo lo hace el BNG.

El perfil `SUSPENDIDO` de Fibra Ejemplo, definido en los dos BNG, tiene cuatro piezas:

1. **Una lista de destinos permitidos.** Los servidores **DNS** (*Domain Name System*, sistema de nombres de dominio), sin los cuales no se encuentra ni el portal; el portal de pago; las pasarelas de pago y los bancos con los que se puede pagar; y, por regulación, los servicios de emergencia.
2. **Una regla de redirección.** Todo pedido web sin cifrar (**HTTP**, *Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto, en el puerto 80) a un destino que no está en la lista se intercepta.
3. **Un descarte para el resto.** Lo que no está permitido ni es web sin cifrar, simplemente no pasa.
4. **Una velocidad baja**, por ejemplo 1 Mbps: suficiente para pagar, no para otra cosa.

La redirección es un pequeño engaño. Cuando el navegador de una casa suspendida pide `http://www.example.com`, el BNG no deja que el pedido salga: lo contesta él mismo, haciéndose pasar por ese sitio, con un código **302** («lo que buscas está en otra dirección») que apunta al portal. El navegador obedece, pide el portal, y el portal sí está en la lista. Muchos BNG agregan a la dirección del portal datos de la sesión, como la línea o la dirección, para que el portal sepa quién llegó sin pedirle que inicie sesión.

*Diagrama: **La redirección al portal, paso a paso.** Cuatro participantes: el navegador de la casa 37, suspendida; `BNG-NORTE-1`; el sitio que la casa quería ver; y el portal de pago. ① La casa pregunta al DNS por el sitio, y el BNG lo deja pasar: el DNS está permitido. ② La casa pide la página por HTTP. ③ El BNG retiene el pedido y contesta en nombre del sitio con un 302 que apunta al portal; el sitio nunca se entera. ④ El navegador pide el portal y esta vez el BNG lo deja pasar. ⑤ El portal muestra la deuda y el botón de pago. Abajo, en gris, el caso que no funciona: un pedido cifrado (HTTPS) que el BNG no puede contestar sin que el navegador detecte el engaño, y que simplemente se descarta.* ([ver el diagrama](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html#06-diagrama-3))

### Por qué la redirección ya casi nunca funciona sola

El truco tiene un problema que crece cada año: hoy casi toda la web va cifrada con **HTTPS** (HTTP seguro, con **TLS**, *Transport Layer Security*, seguridad de la capa de transporte). Si el BNG intenta contestar un pedido cifrado en nombre de otro sitio, el navegador nota que el certificado no corresponde y muestra un error de seguridad, no el portal. Y muchos sitios le avisan al navegador, con un encabezado llamado **HSTS** (*HTTP Strict Transport Security*, seguridad de transporte estricta), que nunca los pida sin cifrar: para esos sitios el navegador ni siquiera intenta el HTTP que el BNG podría redirigir.

Por eso el portal cautivo de hoy se apoya en tres cosas más:

- **La prueba de los sistemas operativos.** Celulares y computadoras piden, cada vez que se conectan, una página de prueba sin cifrar cuya respuesta conocen. Si reciben otra cosa, abren solos una ventana con lo que llegó, que es el portal.
- **El anuncio del portal.** La **[RFC 8910](https://www.rfc-editor.org/rfc/rfc8910)** permite que la red anuncie la dirección del portal dentro del mismo DHCP con que la casa pide su dirección, y la **[RFC 8908](https://www.rfc-editor.org/rfc/rfc8908)** define cómo el equipo consulta si está detrás de un portal. Los sistemas recientes de celulares ya lo entienden; los routers de las casas, todavía poco.
- **Los otros canales.** El mensaje al celular, la notificación de la aplicación y el correo avisan de la suspensión aunque el navegador no muestre nada. El capítulo 44 de Cómo funciona un telco los compara.

Hay una variante suave del mismo mecanismo: la **redirección de una sola vez**. Antes de suspender, el BNG puede mostrar una única vez una página de aviso («tu factura vence mañana») y después dejar navegar normal. Algunos fabricantes tienen un atributo propio para eso.

*Diagrama: **El perfil SUSPENDIDO por dentro.** En el centro, la sesión de la casa 37 dentro de `BNG-NORTE-1`, con una velocidad de 1 Mbps. Alrededor, el tráfico que sale de la casa se reparte en tres caminos, cada uno con su color. En verde, lo que pasa: DNS, portal de pago, bancos y pasarelas de pago, emergencias. En naranja, lo que se redirige: cualquier página web sin cifrar, que vuelve como un 302 al portal. En gris, lo que se descarta: el resto, incluidas las páginas cifradas, el video y los juegos. Abajo, una nota: el perfil vive en el BNG; RADIUS solo manda su nombre.* ([ver el diagrama](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html#06-diagrama-4))

### Práctica (en la terminal): Mira por qué un portal no puede redirigir cualquier sitio

Vas a pedir dos páginas: una que todavía se sirve sin cifrar y otra que exige cifrado. Solo miras los encabezados de la respuesta.

```
# Windows (PowerShell)
curl.exe -sI http://example.com
curl.exe -sI http://es.wikipedia.org
curl.exe -sI https://es.wikipedia.org | Select-String strict

# macOS y Linux
curl -sI http://example.com
curl -sI http://es.wikipedia.org
curl -sI https://es.wikipedia.org | grep -i strict
```

1. En la primera, mira el código de la primera línea.
2. En la segunda, mira el código y la línea `location:`.
3. En la tercera, lee el encabezado `strict-transport-security` y su `max-age`, en segundos.

**Qué observar:** `example.com` contesta `200` sin cifrar: un BNG podría interceptar ese pedido y redirigirlo al portal. Wikipedia contesta al pedido sin cifrar con un `301` que manda a `https://`, y al cifrado con HSTS: le pide al navegador que durante más de tres años no vuelva a pedirla sin cifrar, y con `preload` figura además en una lista que traen los navegadores. Con ese sitio, el BNG ya no tiene ningún pedido sin cifrar que redirigir. Por eso los celulares abren el portal con su propia página de prueba, y no con el sitio que el cliente quería ver.

### Corte y reconexión de punta a punta

Junta las piezas. La casa 37, de Marcos Ibáñez, tiene una factura vencida. El sistema de facturación decide suspenderlo el día que vence el plazo de gracia; el servicio de órdenes cambia su ficha a `SUSPENDIDO` y manda un CoA; `BNG-NORTE-1` cambia el perfil sin cortar la sesión. Marcos abre una página y ve el portal. Paga con su tarjeta en el portal: el pago llega al sistema de facturación, el servicio de órdenes vuelve la ficha a `PLAN-500` y manda otro CoA. En unos segundos navega.

Cuánto tarda en volver depende menos del BNG que del canal de pago: el portal se entera en segundos; una agencia que manda un archivo diario, al día hábil siguiente.

> **Laboratorio interactivo: Corte y reconexión**
>
> Avanza el mes de la casa 37 día por día: la factura, el vencimiento, la gracia y la suspensión. Mira qué ve Marcos en cada etapa. Luego elige por dónde paga y cómo se le avisa al BNG, registra el pago y mira cuánto tarda en volver a navegar y qué mensajes viajan.
>
> Se usa en la página: https://aaramirez.github.io/bng/06-cambiar-en-caliente.html#06-lab-1

## Cambio de plan de 200 a 500 Mbps sin reiniciar el equipo

El recorrido completo para la casa 52, la de Ana Torres, la vecina de Elena:

1. Ana confirma la subida en la aplicación. El sistema comercial registra el plan nuevo y la fecha.
2. El servicio de órdenes cambia la ficha en la base de suscriptores: `PLAN-500`. También cambia el perfil de la línea en la OLT, como se ve más abajo.
3. Manda un CoA a `BNG-NORTE-1` con el identificador de la sesión y el perfil nuevo.
4. El BNG cambia las colas de esa sesión de 200 a 500 Mbps y contesta CoA-ACK.
5. El servicio de órdenes le confirma a la aplicación, y la aplicación al cliente.

El orden de los pasos 2 y 3 no es casual. Primero se cambia la ficha y después se manda el CoA, para que, si la sesión se cae y vuelve a abrirse justo en ese momento, el Access-Accept ya traiga el plan nuevo. Al revés, la casa podría volver con el plan viejo y quedarse así hasta el próximo cambio.

La **ONT** (*Optical Network Terminal*, terminal de red óptica) de la casa no se reinicia, la dirección es la misma y las conexiones abiertas siguen abiertas. Lo único que cambia además del BNG es la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende las fibras del barrio: el servicio de órdenes le cambia a la línea el perfil `LINEA-200` por `LINEA-500`, y el techo de la casa en la **PON** (*Passive Optical Network*, red óptica pasiva, la fibra compartida del barrio) sube de 220 a 550 Mbps. Ese cambio tampoco corta nada. Los dos equipos hacen trabajos distintos: el BNG aplica el plan; la OLT solo pone la baranda, un techo algo más alto para que la fibra compartida nunca sea el cuello de botella. El curso de [OLT](https://aaramirez.github.io/olt/04-gem-y-t-cont.html) explica esos techos. El capítulo 43 de [Cómo funciona un telco](https://aaramirez.github.io/telco/43-cambio-de-plan.html) cuenta el resto del proceso: la factura prorrateada, los servicios adicionales y las promociones.

Si el CoA falla, el servicio de órdenes tiene tres caminos, y conviene que estén escritos antes de que pase. Con un 506 (BNG ocupado), **reintentar** en unos segundos. Con un 503 (sesión no encontrada), **no hacer nada**: la casa no está conectada, y cuando vuelva recibirá el plan nuevo en su Access-Accept. Con un 401 o un 407 (el BNG no puede), **desconectar** como plan B o **dejar el cambio para la próxima sesión** y avisar al área de red, según cuánto moleste al cliente un corte.

> **Laboratorio interactivo: Cambio de plan en caliente**
>
> Sube a un cliente de 200 a 500 Mbps. Elige si su sesión es IPoE o PPPoE y si el cambio llega por CoA, por desconexión o por un CoA rechazado que termina en desconexión. Mueve el reloj y mira la velocidad, la videollamada, la descarga que estaba en curso y la dirección del cliente en cada segundo.
>
> Se usa en la página: https://aaramirez.github.io/bng/06-cambiar-en-caliente.html#06-lab-2

## Prepago y postpago vistos desde el BNG

Para el BNG, prepago y postpago son casi lo mismo: dos perfiles, `PLAN-200` o `PLAN-500` cuando el cliente puede navegar y `SUSPENDIDO` cuando no, y órdenes que pasan de uno a otro. Lo que cambia es **quién decide el momento**.

En el **postpago** (*postpaid*), el cliente usa y paga después. El momento de suspender lo decide el sistema de facturación según sus fechas: vencimiento, días de gracia, suspensión. El BNG no sabe nada de fechas: recibe un CoA cuando hay que suspender y otro cuando hay que reconectar.

En el **prepago** (*prepaid*), el cliente compra días por adelantado y el servicio vence a una hora exacta. Ahí hay dos formas de hacerlo:

- **Con una orden al vencer.** Un reloj en los sistemas del negocio dispara, a la hora exacta, el mismo CoA de suspensión que en el postpago. Es simple, pero depende de que ese reloj y el servicio de órdenes estén funcionando a esa hora.
- **Con un tiempo de sesión.** Al abrir la sesión, RADIUS manda `Session-Timeout` con los segundos que le quedan al cliente. Cuando se cumplen, el BNG cierra la sesión o, en algunos equipos, vuelve a preguntar; la casa vuelve a entrar y RADIUS, que ve la vigencia vencida, contesta con `SUSPENDIDO`. El vencimiento ocurre aunque los otros sistemas estén caídos. Cada recarga, a su vez, necesita un CoA que actualice el tiempo de la sesión abierta.

En los dos casos, la recarga o el pago terminan igual: la ficha vuelve al plan y un CoA devuelve la sesión a la normalidad, sin que el cliente reinicie nada.

*Diagrama: **Postpago y prepago, mirados desde el BNG.** Dos filas sobre una misma línea de tiempo. Arriba, postpago: la sesión navega con `PLAN-200` todo el mes; el día de la suspensión llega un CoA con `SUSPENDIDO` y la sesión pasa al portal; el día del pago llega otro CoA y vuelve el plan. Abajo, prepago: la sesión empieza con `Session-Timeout` igual a los segundos que quedan de vigencia; al cumplirse, la sesión se cierra, vuelve a abrirse y RADIUS contesta `SUSPENDIDO`; con la recarga llega un CoA con el plan y el tiempo nuevo. Debajo de cada fila, quién decide el momento: el sistema de facturación en el postpago, el reloj de la sesión en el prepago.* ([ver el diagrama](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html#06-diagrama-5))

## El proceso completo de corte y reconexión

Este capítulo mira el corte y la reconexión desde el BNG, que es el último eslabón. El proceso completo, con el ciclo de facturación, los días de gracia, los avisos antes de cortar, los modelos mixtos de cobro y la diferencia entre cortar en la sesión y cortar en la fibra, está en los capítulos [43](https://aaramirez.github.io/telco/43-cambio-de-plan.html) y [44](https://aaramirez.github.io/telco/44-corte-y-reconexion.html) de Cómo funciona un telco. Desde el BNG, todo eso se resume en una cadena de cinco eslabones, y cualquiera puede romperse.

*Diagrama: **Corte y reconexión, del sistema de facturación al BNG.** Cinco participantes: el sistema de facturación, que forma parte del **BSS** (*Business Support Systems*, sistemas de soporte al negocio), el servicio de órdenes, la base de suscriptores, `BNG-NORTE-1` y la casa 37; el tiempo corre hacia abajo. Arriba, el corte: ① el BSS marca la cuenta en mora; ② el servicio de órdenes cambia la ficha a `SUSPENDIDO`; ③ manda el CoA; ④ el BNG contesta ACK y la casa queda en el portal. Abajo, la reconexión: ⑤ el pago llega al BSS; ⑥ el BSS avisa al servicio de órdenes; ⑦ la ficha vuelve a `PLAN-500`; ⑧ CoA; ⑨ ACK, y la casa navega. A la derecha, el tiempo de cada tramo: los tramos de la red se miden en segundos; el tramo del pago, según el canal, en segundos o en días.* ([ver el diagrama](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html#06-diagrama-6))

Un día de suspensiones masivas pone a prueba la cadena. Si el sistema de facturación decide suspender a varios miles de clientes a las ocho de la mañana y el servicio de órdenes manda todos los CoA a la vez, el BNG puede contestar NAK 506 a una parte, y esos clientes quedan sin suspender o, peor, sin reconectar cuando pagan. Por eso los CoA masivos se mandan con un ritmo controlado, en tandas, y cada NAK se reintenta.

> **Un caso real.** Un operador FTTH de la región tenía un servicio de órdenes que mandaba un CoA y daba la tarea por cumplida sin mirar la respuesta. Durante meses funcionó, porque casi todas las respuestas eran ACK. Después de una actualización de sus BNG, los perfiles de suspensión quedaron con otro nombre en uno de los equipos, y los CoA a ese equipo empezaron a volver con NAK. Nadie los leía. Los clientes de esa zona que no pagaban seguían navegando, y los sistemas los mostraban como suspendidos. Lo descubrió el área de finanzas, semanas después, al ver que la cobranza de esa zona había caído. La corrección fue doble: registrar cada respuesta y tratar cada NAK como una alarma, y comparar cada noche el perfil que dice la ficha con el perfil que tiene de verdad cada sesión en el BNG.

> **En la práctica.** Ante un «pagué y sigo sin Internet», el orden de las preguntas ahorra tiempo. ¿El pago llegó al sistema de facturación? Si no, es un tema del canal de pago, y la conversación es sobre cuándo se acredita. ¿La ficha ya dice el plan? Si no, la orden no salió. ¿El CoA volvió con ACK? Si volvió con NAK, el problema está en el BNG o en la orden. ¿Qué perfil tiene la sesión en el BNG ahora? Esa es la verdad final. Reiniciar la ONT abre una sesión nueva que toma la ficha vigente, así que a veces lo resuelve, pero esconde el problema: el próximo cliente vivirá lo mismo.

Lo que Fibra Ejemplo repite a cada equipo nuevo: **la red obedece al negocio en segundos: el corte, la reconexión y el cambio de plan son órdenes a una sesión abierta.**

### Pruébate

- **¿Qué diferencia hay entre un CoA y un Disconnect-Request?**
  Respuesta: El CoA cambia las condiciones de una sesión abierta sin cerrarla; el Disconnect-Request la cierra, y el cliente queda sin servicio hasta que abre una sesión nueva, que toma la ficha vigente.
- **En una orden de CoA, ¿quién es el servidor y en qué puerto escucha?**
  Respuesta: El BNG, que la norma llama servidor de autorización dinámica (DAS), en el puerto UDP 3799. El que manda la orden es el cliente (DAC): el servidor RADIUS o el servicio de órdenes.
- **Un CoA vuelve con NAK y `Error-Cause = 503`. ¿Qué pasó y qué conviene hacer?**
  Respuesta: No hay ninguna sesión con esos datos: el cliente no está conectado o la orden fue al BNG equivocado. Si la ficha ya está actualizada, no hace falta más: cuando la casa se conecte, recibirá el perfil correcto en su Access-Accept.
- **¿Por qué se cambia primero la ficha en la base y después se manda el CoA?**
  Respuesta: Para que, si la sesión se cae y vuelve a abrirse en ese momento, el Access-Accept ya traiga el plan nuevo. Al revés, la sesión podría volver con el plan viejo y quedarse así.
- **¿Por qué la redirección al portal no funciona con páginas cifradas?**
  Respuesta: Porque el BNG tendría que contestar en nombre del sitio, y el navegador detecta que el certificado no corresponde y muestra un error. Por eso los equipos detectan el portal con una página de prueba sin cifrar.
- **¿Por qué un Disconnect molesta más a una sesión IPoE que a una PPPoE?**
  Respuesta: Porque en PPPoE el BNG avisa al router con un PADT y el router vuelve a marcar en segundos; en IPoE no hay cómo avisar, y la casa queda sin servicio hasta que su siguiente pedido DHCP o su primer paquete hacen que el BNG cree una sesión nueva.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un certificado digital y cómo detecta el navegador que quien contesta no es el sitio que pidió?
   Pista: busca «certificado TLS autoridad de certificación cadena de confianza».
2. ¿Qué es DNS sobre HTTPS y qué problema le trae a un perfil de suspensión que solo deja pasar los DNS del operador?
   Pista: busca «DNS over HTTPS captive portal».
3. ¿Qué es DHCP FORCERENEW y por qué casi ningún equipo lo usa para avisarle a una casa que su sesión cambió?
   Pista: busca «[RFC 3203](https://www.rfc-editor.org/rfc/rfc3203) FORCERENEW».
4. ¿Qué obligaciones tiene un operador de tu país antes de suspender un servicio por falta de pago: avisos, plazos o servicios que no se pueden cortar?
   Pista: busca el reglamento de usuarios de tu regulador de telecomunicaciones.
5. ¿Cómo hacen las redes móviles el equivalente del CoA, y qué es el protocolo Diameter Gx?
   Pista: busca «PCRF Gx re-authorization request».

### Para saber más

- [Automatizar el BNG: CoA desde el código y el servicio de órdenes](https://aaramirez.github.io/automatizacion-del-bng/temario.html) · curso
- [RFC 5176: extensiones de autorización dinámica de RADIUS, CoA y Disconnect (inglés)](https://www.rfc-editor.org/rfc/rfc5176) · norma
- [RFC 8910: identificación del portal cautivo en DHCP y en los anuncios de router (inglés)](https://www.rfc-editor.org/rfc/rfc8910) · norma
- [Corte y reconexión, capítulo 44 de Cómo funciona un telco](https://aaramirez.github.io/telco/44-corte-y-reconexion.html) · lectura
- [Captive portal (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Captive_portal) · lectura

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

---

# Políticas de velocidad: el plan que pagó cada cliente

*Ventas vende 200 o 500 Mbps; el BNG es quien lo hace cierto, paquete por paquete. Este capítulo muestra cómo un plan se convierte en una cola por cliente, por qué limitar con cola es más amable que recortar y cómo se reparte el enlace cuando a la noche todos quieren a la vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/08-politicas-de-velocidad.html.

Elena Paredes subió su plan de 200 a 500 Mbps el domingo a las 20:30. Como contó el capítulo 6, el equipo que abre su sesión rechazó la orden de cambio, la sesión se cerró y volvió en cerca de un minuto, ya con el plan nuevo. El lunes a la noche llama a atención con dos quejas. La primera: «la prueba de velocidad me marca 478, no 500». La segunda, más rara: «cuando mi hijo descarga un juego, mi videollamada se congela, y eso que pagamos el plan más rápido».

Las dos quejas tienen la misma raíz, y no es la fibra. Es la forma en que el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo que abre la sesión de cada cliente, convierte el número del contrato en una regla que se aplica a cada paquete de la casa. Este capítulo abre esa regla: cómo se limita la velocidad, las dos maneras de hacerlo y por qué una es mucho más amable que la otra, cómo se reparte el enlace cuando todo el barrio quiere a la vez, por qué una descarga empieza más rápido de lo que dice el plan y cómo se mide que el cliente recibe lo que paga.

## La analogía del peaje

> **Imagínalo así.** Piensa en una autopista de diez carriles, casi vacía de madrugada y llena a la noche. En la entrada de cada barrio hay una caseta de peaje que deja pasar, como mucho, cierta cantidad de autos por minuto: la que ese barrio pagó. La caseta no cierra la autopista ni frena a los demás barrios; solo controla cuántos autos de **ese** barrio entran por minuto. Si llegan más, el guardia tiene dos opciones: mandar de vuelta a los que sobran o hacerlos esperar en una fila al costado y soltarlos de a uno, al ritmo permitido.

En la red de Fibra Ejemplo, la autopista es cada uno de los puertos de 100 Gbps que salen de `BNG-NORTE-1` hacia las **OLT** (*Optical Line Terminal*, terminal de línea óptica), los equipos de la central que atienden las fibras de los barrios. Cada casa tiene su caseta: una **política** (*policy*) dentro del BNG, con el ritmo de su plan. Mandar de vuelta a los autos que sobran es **recortar**; hacerlos esperar en una fila es **encolar**. Las dos cosas limitan la velocidad al mismo número, pero el cliente las siente muy distinto, como se verá en la sección siguiente.

¿De dónde saca el BNG el ritmo de cada caseta? De RADIUS. Cuando se abre la sesión de Elena, la respuesta de **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) no trae «500 Mbps» escrito en números, sino un nombre: `PLAN-500`. El BNG tiene definidas de antemano tres plantillas, `PLAN-200`, `PLAN-500` y `SUSPENDIDO`, y al recibir el nombre crea para esa sesión sus límites de bajada y de subida. Así, cambiar un plan para todos los clientes es cambiar una plantilla, y cambiar el plan de un cliente es mandarle otro nombre. Qué atributo lleva ese nombre es tema del capítulo 5, y cómo se cambia con la sesión abierta, del capítulo 6.

*Diagrama: **Del plan comercial a la cola de la casa 14.** Cuatro participantes: el router de la casa 14, el BNG, RADIUS y, a la derecha, los sistemas del negocio que guardan el plan vendido; el tiempo corre hacia abajo. Antes de todo, en gris, RADIUS ya tiene copiado el plan del cliente: no lo pregunta en cada sesión. ① El router abre la sesión. ② El BNG pregunta a RADIUS. ③ RADIUS responde con el nombre `PLAN-500`, no con un número. ④ El BNG busca esa plantilla y crea, sin mandar mensajes, dos reglas para la sesión: una cola de 500 Mbps de bajada y un recorte de 500 Mbps de subida. ⑤ Avisa a RADIUS que la sesión empezó. ⑥ Desde ahí, cada paquete de la casa pasa por esas reglas. Abajo, si el plan cambia, una orden de cambio, el **CoA** (*Change of Authorization*, cambio de autorización), manda otro nombre con la sesión abierta. Rosado: RADIUS; azul: la sesión y el tráfico de la casa.* ([ver el diagrama](https://aaramirez.github.io/bng/08-politicas-de-velocidad.html#08-diagrama-1))

## Recortar o encolar: policing y shaping

### Recortar

La primera manera se llama **policing** (vigilancia o recorte): el BNG mide el tráfico de la sesión y, si en un momento pasa del plan, **descarta** los paquetes que sobran. No los guarda: desaparecen. Es simple, no necesita memoria y no agrega demora.

El problema es cómo reacciona el tráfico. Casi todo lo que baja de Internet viaja sobre **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión), el protocolo que garantiza que los datos lleguen completos. TCP interpreta un paquete perdido como señal de que la red está saturada, y responde frenando fuerte, a la mitad de su ritmo o algo más arriba según la variante, para después volver a acelerar de a poco. Con un recortador, la descarga del hijo de Elena acelera hasta pasar los 500, pierde paquetes, frena de golpe, vuelve a subir, pierde otra vez. La velocidad dibuja un serrucho, y el promedio queda por debajo del plan. Peor: el recortador no distingue, y en cada pico también descarta paquetes de la videollamada, que no tenía la culpa.

### Encolar

La segunda manera se llama **shaping** (moldeado): cuando el tráfico pasa del plan, el BNG no descarta, sino que **guarda** los paquetes que sobran en una **cola** (*queue*) y los suelta al ritmo del plan. TCP casi no pierde paquetes, no frena de golpe y la descarga corre pareja, pegada al techo del plan. Por eso el patrón de este capítulo dice que limitar con cola es más amable que recortar.

Encolar tiene su propio costo: la espera. Si la cola es muy larga, los paquetes pasan horas, en términos de red, haciendo fila. Una cola de 50 milisegundos agrega 50 milisegundos a todo lo que pasa por ella, también a la videollamada. Ese exceso de espera por colas demasiado grandes tiene nombre propio: **bufferbloat** («hinchazón de memoria»). La salida es doble: colas de tamaño razonable, y que la videollamada no haga la misma fila que la descarga, que es el tema de las prioridades.

### Cuál se usa dónde

Hay una regla física que decide mucho: **solo se puede encolar lo que sale**. Un equipo puede guardar un paquete antes de mandarlo, pero no puede hacer esperar a uno que ya le llegó por un cable. Por eso, en el BNG:

- **La bajada de Elena** (de Internet hacia la casa) sale del BNG, y ahí el BNG **encola**: shaping de 500 Mbps.
- **La subida de Elena** (de la casa hacia Internet) entra al BNG, y ahí solo puede **recortar**: policing de 500 Mbps. Quien puede encolar la subida es el router de la casa, antes de mandarla, y en la fibra, el reparto de turnos de la OLT.

*Diagrama: **Recortar o encolar, en el tiempo.** Tres gráficos de velocidad contra tiempo, uno debajo del otro, con una línea punteada en 500 Mbps, el plan. Arriba, lo que llega: una descarga que quiere ir a 800 Mbps, con picos. En el medio, con recorte: todo lo que pasa de 500 se descarta (zona tachada) y la velocidad que queda dibuja un serrucho, porque TCP frena fuerte con cada pérdida; el promedio queda cerca de 400. Abajo, con cola: lo que pasa de 500 se guarda (zona sombreada) y sale después; la velocidad queda pareja en 500, a cambio de unos milisegundos de espera.* ([ver el diagrama](https://aaramirez.github.io/bng/08-politicas-de-velocidad.html#08-diagrama-2))

Ponlo a prueba con Elena, su hijo y la videollamada.

> **Laboratorio interactivo: El peaje del plan**
>
> Elena tiene un plan de 500 Mbps y está en una videollamada. Enciende la descarga del juego de su hijo, elige si el BNG limita recortando o encolando y mueve el tamaño de la ráfaga o de la cola. Mira la velocidad de la descarga, cuántos paquetes se pierden y cuánto se demora la videollamada. Después dale a la videollamada su propia cola y compara.
>
> Un modelo para enseñar: la forma de las curvas es la real, los números son aproximados. La videollamada usa unos 4 Mbps; la descarga quiere ir a 800 Mbps.
>
> Se usa en la página: https://aaramirez.github.io/bng/08-politicas-de-velocidad.html#08-lab-1

## Colas por cliente y colas jerárquicas (H-QoS)

Cada sesión tiene su propia cola de bajada. Eso ya es mucho: `BNG-NORTE-1`, con unos cincuenta mil suscriptores, administra cincuenta mil colas, y más si cada cliente tiene varias clases. No lo hace un procesador común, sino un chip especializado, el **administrador de tráfico** (*traffic manager*), que existe justamente para eso. Es una de las razones por las que un BNG cuesta lo que cuesta.

Pero una cola por cliente no alcanza. Supón que a las nueve de la noche cien casas de Las Acacias quieren bajar a la vez a todo lo que da su plan. Cada una respeta su límite, pero la suma puede ser más grande que lo que entra por el camino hacia el barrio. Los puertos **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits) de la OLT bajan 2,5 Gbps cada uno, compartidos por 64 casas, y la OLT sube con dos enlaces de 10 Gbps para todos sus barrios. Si el BNG manda más de lo que cabe, los paquetes se pierden más adelante, en la OLT o en la agregación, en colas que no saben quién es quién ni qué plan pagó.

La solución es que el BNG **modele** el camino hacia el cliente con colas encadenadas en forma de árbol. Eso se llama **H-QoS** (*Hierarchical Quality of Service*, calidad de servicio jerárquica), y la norma **TR-101** (*Technical Report 101*, informe técnico 101) del **Broadband Forum**, el consorcio que escribe las normas de banda ancha, la de la agregación Ethernet, le dedica una sección entera, la de la programación jerárquica (*hierarchical scheduling*). En Fibra Ejemplo el árbol tiene cuatro niveles:

1. **El puerto** del BNG hacia la agregación: cada uno de 100 Gbps.
2. **El grupo**: una cola por zona, que no deja pasar más de lo que cabe hacia ella. Para Las Acacias, la **S-VLAN** (*Service VLAN*, VLAN de servicio) 2010, la etiqueta que la OLT pone a todo el tráfico del barrio; una **VLAN** (*Virtual Local Area Network*, red de área local virtual) es una etiqueta que separa el tráfico en la red. Si se quiere, un nivel más fino por puerto GPON, a 2,5 Gbps.
3. **El cliente**: la cola de su plan, 200 o 500 Mbps.
4. **La clase**: dentro de cada cliente, una cola para lo urgente y otra para el resto.

Cuando el grupo se llena, su programador reparte lo que hay entre los clientes, de forma pareja o con más peso a los planes más caros, según lo que defina el operador. Lo importante es que el reparto lo hace un equipo que **sabe quién es cada cliente**. Sin jerarquía, el reparto lo hace una cola ciega más adelante, y ahí gana quien abre más conexiones a la vez: la consola que descarga con cuarenta flujos le saca su parte al vecino que mira una serie.

*Diagrama: **El árbol de colas de BNG-NORTE-1.** De izquierda a derecha, cuatro niveles. A la izquierda, uno de sus puertos de 100 Gbps hacia la agregación. De él salen las colas de grupo, una por zona: la de Las Acacias (S-VLAN 2010) y otras dos zonas en gris. De la de Las Acacias salen las colas de cliente: la casa 14, de Elena, con `PLAN-500`, y dos vecinas con `PLAN-200`. Cada cola de cliente tiene, a la derecha, dos colas de clase: una pequeña para lo urgente y una grande para el resto. Debajo de cada nivel, quién decide su tamaño: la capacidad del enlace, la capacidad hacia la zona, el plan que mandó RADIUS y la regla del operador para las clases.* ([ver el diagrama](https://aaramirez.github.io/bng/08-politicas-de-velocidad.html#08-diagrama-3))

> **Laboratorio interactivo: La hora pico**
>
> Llena el enlace hacia Las Acacias con clientes de 200 y de 500 Mbps. Agrega a un cliente que descarga con cuarenta conexiones a la vez. Compara qué recibe cada uno con una sola cola compartida y con colas jerárquicas, y mira qué le pasa a la videollamada de Elena en cada caso.
>
> Cada cliente común abre unas 4 conexiones a la vez. En la cola compartida, el reparto sigue a las conexiones; en las jerárquicas, el BNG reparte por cliente, con peso según su plan. Nadie pasa de su plan en ningún caso.
>
> Se usa en la página: https://aaramirez.github.io/bng/08-politicas-de-velocidad.html#08-lab-2

## Ráfagas: por qué una descarga empieza más rápido

Si alguna vez miraste de cerca una prueba de velocidad, quizás notaste que el primer instante marca más que el plan, y luego baja. No es un error: es la **ráfaga** (*burst*), y es parte del diseño.

El BNG mide la velocidad con un mecanismo que se llama **cubeta de fichas** (*token bucket*). Imagina una cubeta que se llena de fichas a un ritmo fijo, el del plan: 500 millones de bits por segundo. Para dejar pasar un paquete, el BNG saca de la cubeta tantas fichas como bits tiene. Si hay fichas, el paquete pasa; si no hay, se recorta o se encola. La cubeta tiene un tamaño máximo, y cuando el cliente no usa su conexión, se llena hasta el borde y deja de juntar.

La consecuencia está en el borde. Cuando la descarga empieza, la cubeta está llena, y todo ese ahorro puede salir de golpe, a la velocidad del enlace, hasta vaciarla. Después, el tráfico ya no puede ir más rápido que el ritmo al que caen las fichas: el plan. Una cubeta de 2 MB, por ejemplo, deja salir 2 MB extra al principio de cada descarga. Para una página web, que pesa eso o menos, la diferencia se nota: carga casi al instante.

El tamaño de la cubeta es una decisión de ingeniería con dos lados. **Muy chica**, y el recortador descarta paquetes en cuanto TCP acelera un poco, y aparece el serrucho de la sección anterior. **Muy grande**, y un cliente puede pasar del plan durante demasiado tiempo, o llenar las colas de más adelante. Una regla práctica es que la cubeta guarde varios milisegundos de tráfico al ritmo del plan, más en los planes rápidos. Algunos operadores, además, venden la ráfaga como producto: una cubeta enorme que da, por ejemplo, el doble de velocidad durante los primeros segundos de cada descarga.

Las normas que describen estas cubetas son públicas: la [RFC 2697](https://www.rfc-editor.org/rfc/rfc2697) define un medidor con una sola tasa y la [RFC 2698](https://www.rfc-editor.org/rfc/rfc2698), uno con dos, la tasa asegurada y la máxima. Los BNG del mercado usan variantes de las dos.

*Diagrama: **La cubeta de fichas.** A la izquierda, un grifo que deja caer fichas a ritmo fijo, el del plan (500 Mbps), en una cubeta con un borde: su tamaño (2 MB). Las fichas que caen con la cubeta llena se derraman y se pierden. Abajo, una fila de paquetes que llega; cada uno toma fichas de la cubeta para pasar. Si hay fichas, pasa (flecha verde); si no, se recorta o espera en la cola (flecha naranja). A la derecha, la velocidad de una descarga contra el tiempo: un pico al principio, mientras se vacía la cubeta, y luego plana, en 500.* ([ver el diagrama](https://aaramirez.github.io/bng/08-politicas-de-velocidad.html#08-diagrama-4))

### Práctica (en la terminal): Simula una cubeta de fichas

Este programa de Python simula, milisegundo a milisegundo, una descarga que quiere ir a 1 Gbps y pasa por la cubeta de un plan de 500 Mbps. Guárdalo como `cubeta.py` y ejecútalo con `python cubeta.py` en Windows o `python3 cubeta.py` en macOS y Linux. Solo calcula: no toca la red.

```
# cubeta.py: una descarga de 1 Gbps pasa por la cubeta de un plan de 500 Mbps
plan = 500e6 / 8 / 1000        # bytes por milisegundo que permite el plan
llega = 1000e6 / 8 / 1000      # bytes por milisegundo que quiere la descarga
for cubeta in (2_000_000, 200_000):
    fichas = cubeta            # la cubeta empieza llena: el cliente no usaba nada
    print(f"Cubeta de {cubeta / 1e6:.1f} MB")
    for ms in range(1, 61):
        fichas = min(cubeta, fichas + plan)
        pasa = min(llega, fichas)
        fichas -= pasa
        if ms in (1, 2, 3, 4, 10, 20, 30, 31, 32, 33, 40, 60):
            print(f"  ms {ms:>2}: pasan {pasa * 8 * 1000 / 1e6:6.0f} Mbps")
```

1. Mira los primeros milisegundos de la cubeta de 2 MB: pasa todo lo que llega.
2. Busca el milisegundo en que la velocidad cae al plan y deja de cambiar.
3. Compara con la cubeta de 0,2 MB: ¿cuánto dura la ráfaga?

**Qué observar:** con la cubeta de 2 MB, la descarga pasa a 1.000 Mbps durante 31 milisegundos, el tiempo que tarda en vaciarse lo ahorrado, y desde el 32 queda fija en 500: el plan. Con la cubeta de 0,2 MB, la ráfaga dura apenas 2 milisegundos, más un tercero a 600 Mbps. En la vida real, TCP no manda a 1 Gbps parejo, y lo que no pasa se recorta o se encola, pero la forma es la misma: un pico corto al principio y luego el plan. Esa es la ráfaga que ves en el primer segundo de una prueba de velocidad.

## Prioridades: voz y gestión antes que el resto

La idea general de la **QoS** (*Quality of Service*, calidad de servicio), clasificar, marcar, encolar y despachar para que lo urgente pase primero, está en el capítulo 26 de [Cómo funciona un telco](https://aaramirez.github.io/telco/26-calidad-de-servicio.html). Aquí importa lo que hace el BNG, y empieza por una sorpresa: en Fibra Ejemplo, **la voz y la gestión de las casas no pasan por el BNG.** Viajan en sus propias VLAN, la 30 y la 50, desde la OLT directo a la plataforma de voz y al servidor de gestión remota. La prioridad de la voz en la fibra la da la OLT, con un turno de subida asegurado.

Entonces, ¿qué prioriza el BNG? Tres cosas.

**Su propio control.** Por el mismo enlace que lleva el tráfico de los clientes viajan los mensajes que mantienen viva la red: las renovaciones de **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), los mensajes de eco que confirman que una sesión **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet) sigue arriba, las consultas a RADIUS y los protocolos con los que el BNG intercambia rutas con el **core** (núcleo de la red). Si una hora pico los descarta, las sesiones empiezan a caerse por «falta de respuesta» y los clientes se reconectan todos juntos, lo que empeora la congestión. Por eso viajan en la clase más alta, en una cola chica que nunca espera.

**Lo urgente dentro de cada cliente.** Dentro de la cola de Elena hay dos clases: una pequeña para lo que no puede esperar y una grande para el resto. El operador decide qué entra en la pequeña. No confía en las marcas que pone la casa: si confiara, cualquiera marcaría su descarga como urgente. En el borde, el BNG **borra o reescribe** las marcas **DSCP** (*Differentiated Services Code Point*, punto de código de servicios diferenciados), la etiqueta de prioridad de cada paquete IP, según sus propias reglas. Para un cliente residencial, casi todo queda como «mejor esfuerzo»; un cliente de empresa puede tener en su contrato que su telefonía por Internet, marcada como **EF** (*Expedited Forwarding*, reenvío acelerado), vaya en la clase urgente.

**La voz donde sí pasa por el BNG.** Hay operadores que llevan Internet y voz por la misma VLAN y la misma sesión. En ese caso el BNG es quien separa la voz del resto y le da la cola urgente, y la regla de este capítulo se aplica igual: la voz primero, con una cola chica; el resto después.

## Lo que se configura en la PON está en «OLT»; aquí, el límite por cliente

El curso de [OLT](https://aaramirez.github.io/olt/temario.html) cuenta, en su capítulo sobre perfiles, por qué el límite comercial de Fibra Ejemplo vive en el BNG y no en la OLT, y qué se configura en la PON. En una frase: la OLT reparte los turnos de subida en la **PON** (*Passive Optical Network*, red óptica pasiva), la fibra compartida del barrio, con el **DBA** (*Dynamic Bandwidth Allocation*, asignación dinámica de ancho de banda) y les pone un techo un 10 % por encima del plan, 220 Mbps para el de 200 y 550 para el de 500, para que la PON nunca sea la que frena al cliente; el que corta exacto es el BNG. Por eso, cuando Elena subió de plan, el servicio de órdenes cambió dos cosas: el plan en RADIUS, que aplica el BNG, y el perfil de su línea en la OLT, de `LINEA-200` a `LINEA-500`, que subió el techo de 220 a 550.

Desde el lado del BNG, eso deja un reparto claro:

| Dónde | Qué limita | Para el plan de 500 |
|---|---|---|
| **ONT** (*Optical Network Terminal*, terminal de red óptica) y router de la casa | nada comercial; el Wi-Fi limita por su cuenta | sin límite del plan |
| OLT, subida | el techo del turno de Internet en la fibra (baranda de seguridad) | 550 Mbps |
| BNG, subida | recorte por cliente (*policing*) | 500 Mbps |
| BNG, bajada | cola por cliente (*shaping*), dentro del árbol de H-QoS | 500 Mbps |

La regla sana es que el número del contrato aparezca **en un solo lugar**, `PLAN-500` en el BNG, y que todos los demás límites queden por encima. Si un día alguien pone 450 en la OLT por error, el cliente mide 450, el **NOC** (*Network Operations Center*, centro de operaciones de la red) mira el BNG, ve 500 y no encuentra nada.

Hay un punto de contacto entre los dos cursos que vale la pena notar: el nivel de grupo del árbol de colas puede ser, justamente, el puerto GPON. Si el BNG sabe que hacia ese puerto caben 2,5 Gbps y no manda más, las pérdidas por congestión ocurren en el BNG, que sabe quién es cada cliente, y no en la OLT, que no lo sabe.

## Medir que el cliente recibe lo que paga

Volvamos a las dos quejas de Elena. La segunda ya tiene respuesta: si la videollamada se congela cuando el hijo descarga, la cola de la casa está mezclando las dos cosas, y la solución es una clase urgente o una cola más corta. La primera, «me marca 478 y no 500», tiene una respuesta que conviene que atención sepa de memoria.

### Por qué 500 no se ve como 500

El plan se mide en el BNG contando **todos** los bytes de cada trama: las cabeceras de Ethernet, de IP y de TCP, además de los datos. Una prueba de velocidad cuenta solo los datos. En un paquete grande, de cada 1.518 bytes que viajan, unos 1.448 a 1.460 son datos: entre el 95 % y el 96 %. Un plan de 500 Mbps exactos se ve, entonces, como unos 475 a 480 Mbps en la prueba. Con PPPoE, que agrega su propia cabecera, un poco menos.

Por eso muchos operadores configuran la plantilla un poco por encima del número comercial, un 5 % o un 10 %, para que la prueba muestre lo que dice el contrato. Es una decisión del operador, y cuando se toma conviene que sea la misma para todos los planes.

### Qué más se mete en el medio

Antes de culpar al BNG, hay que descartar lo que está del lado de la casa: el **Wi-Fi**, que casi nunca entrega 500 Mbps a un celular en otra habitación; la **computadora**, con una tarjeta de red de 100 Mbps o un procesador lento; el **servidor** de la prueba, que puede estar lejos o saturado; y las otras personas de la casa que usan la conexión al mismo tiempo. La prueba que vale es por cable, con el resto de la casa en silencio, contra un servidor cercano.

### Cómo mide el operador

El operador no depende solo de lo que dice el cliente. Tiene tres fuentes propias:

- **Los contadores del BNG.** Cada sesión lleva la cuenta de lo que pasó, lo que se encoló y lo que se recortó. Si Elena usa 500 sostenidos y los recortes suben, está en su techo: el plan funciona. Si nunca pasa de 300, el límite no es el BNG.
- **Pruebas desde el equipo de la casa.** Con la norma **TR-143** (*Technical Report 143*, informe técnico 143) del Broadband Forum, el router de la casa puede hacer una prueba de velocidad contra un servidor del operador, ordenada a distancia, sin que intervenga el Wi-Fi ni la computadora del cliente. Cómo se ordena está en el curso de [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).
- **Servidores de prueba dentro de la red.** Muchos operadores instalan servidores de las plataformas públicas de medición dentro de su red, para que las pruebas de sus clientes no dependan del tránsito internacional.

Algunos reguladores de la región, además, fijan cómo se mide la velocidad y qué porcentaje del plan hay que entregar, y publican mediciones por operador. Las alarmas y los tableros que vigilan todo esto, día a día, están en el curso de [NMS](https://aaramirez.github.io/nms/temario.html) y en el capítulo 11 de este curso.

*Diagrama: **De 500 en el contrato a lo que marca la prueba.** Cinco barras horizontales, de arriba abajo, cada una más corta. La primera, 500 Mbps: la plantilla del plan en el BNG, que cuenta tramas completas. La segunda, unos 478: los datos de TCP que caben en esas tramas, después de las cabeceras. La tercera, unos 470: con PPPoE, que agrega su cabecera. La cuarta, unos 300: la misma prueba por Wi-Fi desde otra habitación. La quinta, unos 90: una computadora con tarjeta de red de 100 Mbps. A la derecha de cada barra, qué se comió la diferencia. Abajo, una nota: si el operador configura la plantilla en 525, la segunda barra llega a 500.* ([ver el diagrama](https://aaramirez.github.io/bng/08-politicas-de-velocidad.html#08-diagrama-5))

### Práctica (en el navegador): Mide la velocidad y la espera con carga

Las pruebas de velocidad comunes muestran un solo número. La de Cloudflare muestra también cuánto se demoran los paquetes **mientras** la conexión está llena, que es lo que siente una videollamada. Necesitas solo el navegador; si puedes, conecta la computadora al router con un cable.

1. Abre [speed.cloudflare.com](https://speed.cloudflare.com/) y espera a que termine la prueba (dura menos de un minuto).
2. Anota la velocidad de bajada y de subida y compáralas con tu plan.
3. Busca la latencia sin carga (*Latency* o *Unloaded latency*) y la latencia durante la bajada y durante la subida (*loaded latency*).
4. Si puedes, repite la prueba por Wi-Fi desde otra habitación.

**Qué observar:** por cable, la bajada suele quedar cerca del plan, un poco por debajo, por las cabeceras que cuenta el BNG y no la prueba; si queda justo en el plan o encima, tu operador configuró su plantilla con margen. Compara las latencias: si la latencia con carga es decenas o cientos de milisegundos más alta que sin carga, hay una cola demasiado grande en algún punto, en tu router o en el operador, y eso es lo que congela una videollamada cuando alguien descarga. Por Wi-Fi verás menos velocidad y más espera, y ahí el límite es la radio de tu casa. Con una **VPN** (*Virtual Private Network*, red privada virtual, un túnel cifrado hacia otra red) encendida, mides la VPN.

> **Un caso real.** Un operador FTTH de la región limitaba sus planes residenciales con recorte, sin colas, porque era la configuración más simple de su BNG. Las pruebas de velocidad daban bien, pero los reclamos por videollamadas que se cortaban y juegos con saltos crecían cada noche. Al mirar los contadores, los recortes eran constantes en los clientes que descargaban: cada pérdida hacía frenar a TCP y, de paso, se llevaba paquetes de la videollamada. El cambio fue pasar la bajada a colas por cliente, con una clase pequeña para el tráfico interactivo y colas de tamaño moderado, y agrandar la cubeta del recorte de subida. Los reclamos de «se congela cuando alguien descarga» bajaron en pocas semanas, sin cambiar ni un plan ni un metro de fibra.

> **En la práctica.** Cuando un cliente dice «no me llega la velocidad», el orden de preguntas ahorra visitas. Primero: ¿la prueba fue por cable y con la casa en silencio? Si no, el Wi-Fi o la computadora explican casi todo. Segundo: ¿qué plantilla tiene su sesión en el BNG? Si dice `PLAN-200` y el cliente pagó 500, el cambio de plan no llegó. Tercero: ¿qué dicen los contadores de su sesión? Si hay recortes y usa el plan completo, el plan funciona y la diferencia son las cabeceras. Si nunca llega al plan y no hay recortes, el freno está antes del BNG: la OLT, la agregación o la casa. Y si la queja es «se congela cuando alguien descarga», no es velocidad: es la cola.

La regla con la que Fibra Ejemplo arma sus políticas, y con la que cierra este capítulo, es esta: **el plan comercial se vuelve una cola por cliente en el BNG: limitar con cola es más amable que recortar.**

### Pruébate

- **¿Cuál es la diferencia entre recortar (*policing*) y encolar (*shaping*)?**
  Respuesta: Recortar descarta los paquetes que pasan del plan; encolar los guarda en una cola y los suelta al ritmo del plan. Los dos limitan al mismo número, pero recortar hace que TCP frene en serrucho, mientras que encolar deja la velocidad pareja a cambio de algo de espera.
- **¿Por qué el BNG encola la bajada del cliente pero solo puede recortar la subida?**
  Respuesta: Porque solo se puede encolar lo que sale de un equipo. La bajada sale del BNG hacia la casa; la subida le llega por un cable y ya no se puede hacer esperar. La subida la puede encolar el router de la casa.
- **¿Para qué sirve el nivel de grupo en las colas jerárquicas?**
  Respuesta: Para que el BNG no mande hacia una zona más de lo que cabe en el camino (la OLT, la agregación, el puerto GPON). Así, si hay congestión, el reparto lo hace el BNG, que sabe quién es cada cliente y qué plan pagó, y no una cola ciega más adelante.
- **¿Por qué una descarga puede empezar más rápido que el plan?**
  Respuesta: Porque la cubeta de fichas se llena mientras el cliente no usa la conexión, y al empezar la descarga ese ahorro sale de golpe. Cuando la cubeta se vacía, la velocidad queda en el plan.
- **Un cliente con plan de 500 Mbps mide 478 por cable. ¿Hay un problema?**
  Respuesta: No necesariamente: el BNG cuenta las tramas completas, con sus cabeceras, y la prueba cuenta solo los datos, que son un 95 % o 96 % de cada trama. 478 es lo esperable para 500 exactos.
- **¿Por qué el BNG no respeta las marcas de prioridad que vienen de la casa?**
  Respuesta: Porque cualquiera podría marcar su descarga como urgente y colarse. El operador borra o reescribe las marcas en el borde según sus propias reglas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo de control de congestión de TCP, y en qué se diferencian Reno, CUBIC y BBR al enfrentar un recortador?
   Pista: busca «TCP CUBIC vs BBR policer».
2. ¿Qué son los algoritmos de gestión activa de colas como CoDel y FQ-CoDel, y cómo atacan el bufferbloat?
   Pista: busca «FQ-CoDel [RFC 8290](https://www.rfc-editor.org/rfc/rfc8290)».
3. ¿Qué es un programador de colas con pesos, como WFQ o DRR, y cómo decide de qué cola sale el próximo paquete?
   Pista: busca «weighted fair queuing deficit round robin».
4. ¿Qué mide exactamente una prueba de velocidad como la de M-Lab (NDT) y por qué dos pruebas distintas dan números distintos en la misma conexión?
   Pista: busca «M-Lab NDT metodología».
5. ¿Qué dice el regulador de telecomunicaciones de tu país sobre la velocidad mínima que un operador debe entregar?
   Pista: busca el sitio del regulador y «velocidad contratada medición».

### Para saber más

- [Calidad de servicio: latencia, jitter y pérdida, capítulo 26 de Cómo funciona un telco](https://aaramirez.github.io/telco/26-calidad-de-servicio.html) · lectura
- [RFC 2698: A Two Rate Three Color Marker (inglés)](https://www.rfc-editor.org/rfc/rfc2698) · norma
- [Token bucket (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Token_bucket) · lectura
- [Bufferbloat.net: el proyecto que estudia las colas demasiado grandes (inglés)](https://www.bufferbloat.net/projects/) · lectura
- [TR-101: Migration to Ethernet-Based Broadband Aggregation (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-101-2-0-0.pdf) · norma

---

# CGNAT: compartir direcciones públicas entre clientes

*Ya no quedan direcciones IPv4 para darle una a cada casa. Este capítulo muestra cómo el BNG hace que decenas de clientes salgan a Internet por la misma dirección pública, cuántos caben, qué servicios se rompen y qué registros hay que guardar para saber, meses después, quién era quién.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/09-cgnat.html.

Es martes en el centro de atención de Fibra Ejemplo. Elena Paredes, la clienta de la casa 14 de Las Acacias, compró dos cámaras para el patio, abrió un puerto en su router como decía el manual y desde afuera no las ve. «Mi Internet anda perfecto», dice, «pero las cámaras no aparecen».

El agente abre la sesión de Elena en el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo que abre la sesión de cada cliente, y ve la causa en una línea: el BNG le dio al router de la casa, la HGU (la ONT con router incluido), la dirección `100.64.12.37`, que no es pública. Elena sale a Internet por `203.0.113.45`, la misma dirección que usan en ese momento decenas de vecinos. Lo que llega desde Internet se queda un piso más arriba, en el BNG, que no sabe a cuál de esas casas mandarlo.

Ese piso de más se llama **CGNAT** (*Carrier-Grade NAT*, traducción de direcciones de nivel de operador). Este capítulo cuenta por qué existe, cuántos clientes caben detrás de una dirección, qué se rompe, qué registros obliga a guardar y cómo se sale de él.

## Por qué hace falta: no quedan direcciones IPv4

El capítulo 5 de [Cómo funciona un telco](https://aaramirez.github.io/telco/05-ip.html) explica las direcciones IP desde cero. En un párrafo: una dirección **IPv4** (*Internet Protocol version 4*, protocolo de Internet versión 4) tiene 32 bits, lo que da unos 4 300 millones de direcciones. Parecían infinitas en 1981; hoy hay más celulares que personas. Para estirarlas se inventaron las direcciones privadas, que se repiten en millones de casas, y el **NAT** (*Network Address Translation*, traducción de direcciones de red), el truco con el que el router de la casa saca a todos sus equipos por una sola dirección pública, distinguiendo cada conversación por su **puerto** (*port*), un número de 0 a 65 535 que identifica cada conexión dentro de una misma dirección.

El NAT de la casa no resolvió el problema del operador: cada router todavía necesita **una** dirección pública, y se acabaron. La **IANA** (*Internet Assigned Numbers Authority*, autoridad de números asignados de Internet), que reparte los bloques a los registros de cada región, entregó los últimos en febrero de 2011. **LACNIC** (*Latin America and Caribbean Network Information Centre*), el registro de direcciones de América Latina y el Caribe, entregó lo último de su reserva en 2020; desde entonces solo reparte direcciones recuperadas, en bloques chicos. Quien necesita más las compra en un mercado donde cada dirección cuesta decenas de dólares.

Fibra Ejemplo tiene unos cincuenta mil clientes en cada uno de sus dos BNG, `BNG-NORTE-1` y `BNG-NORTE-2`. Darle una dirección pública a cada uno significaría comprar decenas de miles. CGNAT le permite atenderlos con unas 1 600, unas 800 por BNG, como se calcula más abajo.

> **Imagínalo así.** Piensa en la central telefónica de un hotel grande. El hotel tiene seiscientas habitaciones, pero solo diez líneas hacia afuera. Cuando alguien quiere llamar a la calle, la central le presta una línea por un rato; quien contesta ve el número del hotel, no el de la habitación. Para no pelearse, a cada piso le reservan un grupo fijo de líneas. Si alguien de afuera llama al hotel sin decir a qué habitación, la telefonista no tiene a quién pasarle la llamada. Y la central anota en un cuaderno qué habitación usó cada línea y a qué hora, por si mañana alguien pregunta quién hizo una llamada.

En la red, las líneas son las direcciones públicas, las habitaciones son las casas, el grupo de líneas de cada piso es el **bloque de puertos** de cada cliente, la llamada sin habitación es la conexión que no puede entrar y el cuaderno es el **registro** (*log*) del CGNAT.

## Dos traducciones: la de la casa y la del operador

Con CGNAT, el paquete que sale del celular de Elena cambia de dirección de origen **dos veces** antes de llegar a Internet.

**La primera, en el router de la casa.** El router cambia la dirección privada del celular, `192.168.1.20`, por la de su lado **WAN** (*Wide Area Network*, red de área amplia, el lado que mira al operador). Sin CGNAT sería pública; con CGNAT, es `100.64.12.37`.

**La segunda, en la red del operador.** Ese `100.64.12.37` solo existe dentro de Fibra Ejemplo. Al salir a Internet, el CGNAT lo cambia por `203.0.113.45` y un puerto del bloque de Elena. A la vuelta se deshacen las dos en orden inverso.

Como el paquete pasa por tres «reinos» de direcciones IPv4, a esta arquitectura también se le dice **NAT444**.

*Diagrama: **Las dos traducciones.** Tres franjas: la casa de Elena, la red de Fibra Ejemplo e Internet. El router (la HGU, que en Las Acacias es ONT y router en un solo equipo) hace la primera traducción y `BNG-NORTE-1`, con su CGNAT, la segunda. En la fila de flechas, el origen del paquete en cada tramo. Abajo, los tres reinos de direcciones, con su rango y quién lo maneja.* ([ver el diagrama](https://aaramirez.github.io/bng/09-cgnat.html#09-diagrama-1))

### Por qué 100.64.0.0/10 y no una dirección privada cualquiera

El rango del medio no es casual. En 2012, la **[RFC 6598](https://www.rfc-editor.org/rfc/rfc6598)** (*Request for Comments*, el formato de las normas de Internet que publica la **IETF**, *Internet Engineering Task Force*, el grupo que las escribe) reservó `100.64.0.0/10`, unos cuatro millones de direcciones, como **espacio de direcciones compartido** (*Shared Address Space*) para el CGNAT de los operadores. Va de `100.64.0.0` a `100.127.255.255`.

¿Por qué no usar las privadas de siempre, como `10.0.0.0/8`? Porque esas ya las usan los clientes en sus casas y oficinas. Si el router recibiera la dirección WAN `10.1.2.3` y la red de la casa fuera también `10.0.0.0/8`, no sabría si un paquete a `10.1.2.3` es para un equipo de adentro o para el operador. Ningún router doméstico usa `100.64.x.x` para su red interna, así que ese choque no ocurre.

### Dónde vive el CGNAT

Los fabricantes del mercado ofrecen dos lugares:

- **Dentro del BNG**, en una tarjeta de servicios o en su software. Es lo que hace Fibra Ejemplo: `BNG-NORTE-1` abre la sesión de Elena, le da `100.64.12.37` y él mismo la traduce a la salida. El equipo que conoce la sesión es el mismo que traduce.
- **En un equipo aparte**, después del BNG. Sirve a varios BNG y crece por separado, a cambio de un equipo más que dimensionar, duplicar y vigilar.

La **[RFC 6888](https://www.rfc-editor.org/rfc/rfc6888)**, que reúne los requisitos de un CGNAT, pide entre otras cosas que cada cliente salga **siempre por la misma dirección pública** mientras tenga conexiones abiertas (*paired pooling*, agrupación emparejada): un banco en línea que ve cambiar la dirección a mitad de la sesión puede creer que es un ataque. También pide que dos clientes del mismo CGNAT puedan hablarse por sus direcciones públicas, dando la vuelta en el mismo equipo (*hairpinning*, horquilla).

Así se ve una conexión completa a través del CGNAT, de ida, de vuelta y desde afuera.

*Diagrama: **Una conexión a través del CGNAT.** Cinco participantes; el tiempo corre hacia abajo. De ida (① a ④): el router hace la primera traducción; como es la primera conexión de Elena, el CGNAT le asigna un bloque de `203.0.113.45`, manda una sola línea al colector de registros (③, punteada) y hace la segunda traducción. De vuelta (⑤ a ⑦), cada equipo busca el puerto en su tabla y deshace su cambio. Desde afuera (⑧), una conexión que nadie pidió muere en el CGNAT. Las flechas azules son paquetes IP; la rosada, el registro.* ([ver el diagrama](https://aaramirez.github.io/bng/09-cgnat.html#09-diagrama-2))

## Bloques de puertos por cliente: cuántos clientes por dirección pública

Una dirección pública tiene 65 536 puertos. El CGNAT los reparte entre los clientes que la comparten, y la forma más común de hacerlo es la **asignación por bloques de puertos** (*Port Block Allocation*, PBA): en la primera conexión de un cliente, el CGNAT le presta un bloque fijo de puertos consecutivos, y todas las conexiones de ese cliente salen por puertos de su bloque.

En Fibra Ejemplo, el bloque es de **1 024 puertos**. Los primeros 1 024 de cada dirección, del 0 al 1023, no se prestan: son los **puertos bien conocidos** (*well-known ports*) de servicios como la web o el correo, y muchas aplicaciones desconfían de una conexión que sale de uno de ellos. Quedan 64 512 puertos, del 1024 al 65535, que divididos en bloques de 1 024 dan **63 bloques**. Es decir: **hasta 63 clientes por dirección pública.**

A Elena le tocó el bloque que va del puerto 12288 al 13311 de `203.0.113.45`. Mientras lo tenga, cada conexión de su casa (el celular, la computadora, el televisor, las cámaras) sale por uno de esos 1 024 puertos.

*Diagrama: **Los puertos de una dirección pública.** Una cuadrícula de 64 casillas, cada una de 1 024 puertos; el número de cada casilla es su primer puerto. La primera, del 0 al 1023, queda reservada (gris). Las otras 63 son bloques que el CGNAT presta, uno por cliente: en verde, los de los vecinos; en azul, el de Elena, del 12288 al 13311; en blanco, los libres. A la derecha, la cuenta de los 63 clientes por dirección y cómo cambia con otro tamaño de bloque.* ([ver el diagrama](https://aaramirez.github.io/bng/09-cgnat.html#09-diagrama-3))

Con esos números se ve el ahorro. Las Acacias tiene 512 casas; con el 60 % de ellas conectadas, son unos 307 clientes. A 63 por dirección, **todo el barrio sale a Internet por cinco direcciones públicas**. `BNG-NORTE-1`, con sus cincuenta mil clientes, necesita unas 800, poco más de tres bloques `/24` como `203.0.113.0/24`, en lugar de cincuenta mil.

### El tamaño del bloque es un equilibrio

Elegir el tamaño del bloque es decidir entre dos costos.

**Un bloque chico** ahorra direcciones: con 512 puertos caben 126 clientes por dirección. Pero cada conexión abierta ocupa un puerto, y una casa abre más de las que parece: cada pestaña, cada aplicación que se actualiza, cada televisor que pide video. Si el bloque se llena, la conexión siguiente no se abre, y el cliente ve una página que carga a medias o una videollamada que se corta, aunque su plan de 500 Mbps esté libre. Es el **agotamiento de puertos** (*port exhaustion*).

**Un bloque grande** casi nunca se llena, pero gasta direcciones: con 4 096 puertos caben solo 15 clientes por dirección.

Muchos CGNAT prestan un **segundo bloque** al cliente que llena el primero, a costa de dejar bloques libres en cada dirección. Y conviene vigilar cuántos clientes topan con su bloque: un aumento brusco suele ser un equipo infectado que abre miles de conexiones.

Mueve los números y mira las dos caras.

> **Laboratorio interactivo: Reparte los puertos**
>
> Elige cuántos clientes hay detrás del CGNAT y cuántos puertos recibe cada uno. Mira cuántos clientes caben por dirección pública, cuántas direcciones necesitas y cuántas ahorras. Después cambia lo que hace la casa de Elena en su peor minuto y mira si su bloque alcanza o si se queda sin puertos.
>
> Los perfiles de uso y el precio de 40 dólares por dirección son valores de ejemplo. Los puertos del 0 al 1023 no se prestan. Muchos CGNAT prestan un segundo bloque al cliente que llena el primero, a costa de dejar libres algunos bloques en cada dirección. El bloque de Elena es siempre el que contiene el puerto 12288.
>
> Se usa en la página: https://aaramirez.github.io/bng/09-cgnat.html#09-lab-1

### Práctica (en la terminal): ¿Cuántos puertos usa tu computadora?

Vas a contar las conexiones que tu computadora tiene abiertas en este momento. Cada una ocupa un puerto en el router de tu casa y, si estás detrás de CGNAT, otro del bloque que te prestó tu operador. Solo cuenta: no cambia nada.

```
# Windows (PowerShell)
(Get-NetTCPConnection -State Established).Count

# macOS
netstat -an -p tcp | grep -c ESTABLISHED

# Linux
ss -tn state established | tail -n +2 | wc -l
```

1. Ejecuta el comando con el navegador cerrado y anota el número.
2. Abre diez pestañas de sitios distintos y ejecútalo otra vez.
3. Multiplica el segundo número por los equipos encendidos en tu casa en la hora de más uso.

**Qué observar:** una computadora en reposo tiene unas decenas de conexiones **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión, el que garantiza que los datos lleguen completos); con el navegador cargado, puede pasar de cien. El comando cuenta solo TCP, y las videollamadas y el video también usan **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario, el que manda sin esperar confirmación), que también gasta puertos. Multiplicado por los equipos de una familia, son varios cientos: por eso un bloque de 1 024 puertos es razonable y uno de 256 se queda corto.

## Lo que se rompe: cámaras, juegos, servidores en casa y acceso remoto

Para navegar, ver series o hacer videollamadas, el cliente no nota nada: esas conexiones **empiezan desde adentro**. Se rompe todo lo que necesita que **alguien de afuera empiece la conexión** hacia la casa.

**Cámaras y grabadores de video.** Es el reclamo de Elena. El manual le pidió un **reenvío de puertos** (*port forwarding*) en su router: «lo que llegue al puerto 8080 de mi dirección pública, mándalo a la cámara». Pero la dirección pública es del CGNAT, que no tiene esa regla, y la conexión muere en el BNG (la flecha ⑧ del diagrama de flujo). Las cámaras con aplicación del fabricante sí funcionan: la cámara abre una conexión de salida hacia un servidor en la nube, y el celular la encuentra ahí.

**Juegos en línea.** Las consolas muestran un «NAT estricto» o «moderado» cuando detectan dos traducciones. Jugar suele funcionar, porque casi todo pasa por los servidores del juego, pero el chat de voz o ser anfitrión de una partida pueden fallar.

**Servidores en casa.** Una página propia, el servidor de un juego para los amigos o un disco de red (*NAS*, *Network Attached Storage*, almacenamiento conectado a la red) esperan conexiones que llegan, y ninguna llega.

**Acceso remoto.** Entrar desde la oficina a la computadora de la casa falla por la misma razón, salvo con aplicaciones que pasan por un servidor intermedio.

Compartir trae dos efectos más. Si uno de los 63 vecinos de `203.0.113.45` manda correo basura, un sitio puede **bloquear la dirección**, y los otros 62 pagan con él: ven pruebas **CAPTCHA** (las de «no soy un robot», con las que un sitio distingue personas de programas) o no entran. Y los sitios que limitan los pedidos por dirección cuentan a todos los vecinos como uno solo.

*Diagrama: **Qué funciona y qué se rompe.** Una fila por servicio y tres columnas: detrás de CGNAT, con IP pública y con IPv6. Verde funciona, naranja funciona con límites, rojo no funciona. Lo que se rompe detrás de CGNAT tiene algo en común: la conexión empieza afuera.* ([ver el diagrama](https://aaramirez.github.io/bng/09-cgnat.html#09-diagrama-4))

Existe un protocolo pensado para abrir puertos en el CGNAT a pedido del cliente, el **PCP** (*Port Control Protocol*, protocolo de control de puertos, [RFC 6887](https://www.rfc-editor.org/rfc/rfc6887)), pero pocos routers domésticos y pocos operadores lo usan. En la práctica, al cliente que necesita recibir conexiones se le ofrece salir del CGNAT, como muestra la última sección.

> **En la práctica.** Ante «no veo mis cámaras desde afuera», «mi consola dice NAT estricto» o «no entro a mi computadora desde la oficina», la primera pregunta es si el cliente está detrás de CGNAT. La sesión del BNG lo dice en un segundo: si la dirección empieza con `100.` y el segundo número va de 64 a 127, lo está, y no sirve pedirle que revise su router. Las salidas son tres: la aplicación en la nube del fabricante, IPv6 si su equipo lo soporta, o una IP pública. Si en cambio se queja de páginas que cargan a medias, conviene mirar si su bloque de puertos se llenó.

## Registros para la justicia: saber quién usaba una dirección y un puerto a una hora

Cuando cada casa tenía su dirección pública, responder «¿quién usaba esta dirección el martes a las 21:47?» era simple: se buscaba en la contabilidad de **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios, el servidor que autoriza cada sesión y guarda sus registros) qué sesión la tenía. Con CGNAT, a esa hora hay hasta 63 casas detrás de la misma dirección, y la dirección sola ya no identifica a nadie.

Por eso los operadores guardan un registro de las traducciones, y en muchos países la ley lo exige: cuando una fiscalía investiga un fraude o una amenaza, pide identificar al titular de la línea que usaba cierta dirección a cierta hora. El plazo de guarda, los datos que se entregan y el tipo de orden los fija la regulación de cada país.

### Los tres datos que hacen falta

Para encontrar a un cliente detrás de CGNAT hacen falta **tres datos juntos**: la **dirección pública**, el **puerto de origen** y la **hora exacta**, con su zona horaria. Si falta el puerto, el operador solo puede decir «era una de estas 63 casas», y no debe adivinar. Si la hora viene en **UTC** (*Coordinated Universal Time*, tiempo universal coordinado, la hora de referencia mundial) y los registros están en hora local, olvidar la conversión lleva a la fila equivocada, y a una persona inocente.

Con esos tres datos, la búsqueda tiene **dos uniones**:

1. **Del registro del CGNAT a la dirección compartida.** Se busca el bloque de esa dirección pública que contiene el puerto y que estaba prestado a esa hora. La fila dice a qué dirección compartida, por ejemplo `100.64.12.90`, se le prestó.
2. **De la contabilidad de RADIUS a la línea.** Se busca qué sesión tenía esa dirección compartida a esa hora. Los registros de inicio y fin de sesión de la **contabilidad** (*accounting*) de RADIUS dicen la cuenta y la línea, gracias a la identificación que agrega la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende las fibras del barrio. En las sesiones **IPoE** (*IP over Ethernet*, IP sobre Ethernet) de Las Acacias, esa identificación es la opción 82 con el circuito, por ejemplo `OLT-NORTE-1 xpon 0/5/4:11`. El capítulo 5 muestra esos registros por dentro.

Con la cuenta, los sistemas del negocio dan el titular. La hora se mira en las dos uniones: la misma `100.64.x.x` pudo ser de una casa a las nueve y de otra a las nueve y diez.

*Diagrama: **Un pedido judicial con CGNAT.** El pedido llega con dirección, puerto y hora en UTC (①); el área legal convierte la hora, busca el bloque en el registro del CGNAT (② y ③) y obtiene la dirección compartida; con ella busca la sesión en la contabilidad de RADIUS (④ y ⑤) y obtiene la línea y la cuenta; los sistemas del negocio dan el titular (⑥ y ⑦), y la respuesta lleva solo lo que la orden pide (⑧). Abajo, el aviso: sin el puerto hay hasta 63 candidatos.* ([ver el diagrama](https://aaramirez.github.io/bng/09-cgnat.html#09-diagrama-5))

### Cuánto se registra: por conexión, por bloque o con una fórmula

Anotar **cada conexión** (quién, a qué destino, por qué puerto, cuándo) sería lo más directo, pero cincuenta mil casas abren cientos de millones de conexiones por día. Guardarlas meses es caro, y se anota mucho más de lo necesario sobre cada cliente, incluidos los destinos.

Por eso casi todos los operadores registran **por bloque**. El CGNAT escribe una línea cuando presta un bloque y otra cuando lo libera: «`100.64.12.37` recibió `203.0.113.45`, puertos 12288 a 13311, a las 06:12» y «lo devolvió a las 23:58». Dos líneas al día, sin destinos. Es la flecha ③ del diagrama de flujo: el CGNAT de Fibra Ejemplo manda cada línea a un **colector de registros** (*log collector*) central, con **syslog** o con **IPFIX** (*IP Flow Information Export*, exportación de información de flujos IP), dos formatos estándar para enviar eventos de red a un servidor que los guarda.

Un tercer camino elimina casi todo el registro: el **NAT determinista** (*deterministic NAT*) de la **[RFC 7422](https://www.rfc-editor.org/rfc/rfc7422)**. El CGNAT asigna los bloques con una **fórmula fija**: a cada dirección compartida le corresponde siempre la misma dirección pública y el mismo bloque. Para saber quién usaba un puerto basta con hacer la cuenta al revés. El costo es la rigidez: cada bloque queda reservado aunque no se use, y no hay segundo bloque.

Con cualquier método, todo depende de **los relojes**. Si el del CGNAT, el de RADIUS y el del sitio que reportó el caso no coinciden, la hora cae en la fila equivocada. Por eso los equipos se sincronizan con servidores de hora y los registros guardan su zona horaria.

> **Laboratorio interactivo: ¿Quién era?**
>
> Elige un pedido de la fiscalía. Con la dirección pública, el puerto y la hora, busca en el registro del CGNAT la fila correcta y, con la dirección compartida que encuentres, la sesión en la contabilidad de RADIUS. Cuidado con la zona horaria, con las direcciones que se reasignan y con el pedido que no trae puerto.
>
> Registros inventados y recortados: un CGNAT real escribe millones de líneas por día. Las cuentas son números de ejemplo; el nombre del titular lo daría después el sistema de clientes.
>
> Se usa en la página: https://aaramirez.github.io/bng/09-cgnat.html#09-lab-2

### Práctica (en la terminal): La cuenta del NAT determinista

Vas a calcular con Python el bloque que una fórmula determinista le daría a Elena, y la cuenta al revés. Supón que Las Acacias usara NAT determinista: las direcciones de `100.64.12.0` a `100.64.12.255` se reparten desde `203.0.113.40`, 63 clientes por dirección, en bloques de 1 024 puertos a partir del 1024.

```
# Windows
python -c "i=37; print(f'203.0.113.{40+i//63} puertos {1024+(i%63)*1024}-{2047+(i%63)*1024}')"
python -c "ip=40; p=39000; print(f'100.64.12.{(ip-40)*63+(p-1024)//1024}')"

# macOS y Linux
python3 -c "i=37; print(f'203.0.113.{40+i//63} puertos {1024+(i%63)*1024}-{2047+(i%63)*1024}')"
python3 -c "ip=40; p=39000; print(f'100.64.12.{(ip-40)*63+(p-1024)//1024}')"
```

1. El primer comando toma la dirección de Elena, `100.64.12.37` (la número 37 del bloque), y calcula su dirección pública y su bloque de puertos.
2. El segundo hace la cuenta al revés: con la dirección pública `203.0.113.40` y el puerto `39000`, calcula qué dirección compartida era.
3. Cambia `i=37` por `i=100` en el primero, y `p=39000` por otro puerto en el segundo, y mira cómo cambia el resultado.

**Qué observar:** el primer comando imprime `203.0.113.40 puertos 38912-39935` y el segundo, `100.64.12.37`: la ida y la vuelta coinciden sin ningún registro de traducciones. Es otro bloque que el que Elena tiene hoy (12288 a 13311 de `203.0.113.45`), porque la fórmula no depende de quién llegó primero. La vuelta todavía necesita un paso que la fórmula no resuelve: averiguar en la contabilidad de RADIUS qué casa tenía `100.64.12.37` a esa hora.

## La IP pública como producto y IPv6 como salida

CGNAT compra tiempo, pero tiene dos salidas: una que se vende y otra que se construye.

### La IP pública como producto

Al cliente que necesita recibir conexiones, el operador le ofrece salir del CGNAT con una **IP pública**, casi siempre con un cargo mensual:

- **IP pública dinámica.** La sesión recibe una dirección pública de un pool, sin CGNAT, que puede cambiar al reabrirse la sesión. Alcanza para un juego, o para las cámaras con un servicio de **DNS dinámico** (*dynamic DNS*; el **DNS**, *Domain Name System*, es la guía que traduce nombres en direcciones), que mantiene un nombre fijo apuntando a la dirección del momento.
- **IP fija.** Siempre la misma dirección, por ejemplo `198.51.100.25`. La necesitan un servidor, una central telefónica o una empresa con acceso remoto.

Para el BNG es una orden más de RADIUS. Cuando Elena contrata la IP pública, el sistema de clientes ([BSS](https://aaramirez.github.io/bss/temario.html)) la marca en su cuenta, y en la próxima sesión la respuesta de RADIUS trae la dirección pública o un pool público en lugar del pool `100.64`. Una dirección no se cambia con la sesión abierta: como cuenta el capítulo 6, el sistema manda un Disconnect y la sesión vuelve a abrirse, ya con la dirección nueva, en cerca de un minuto. El capítulo 7 cuenta cómo se arman esos pools. Los atributos de RADIUS por dentro están en el curso [RADIUS y AAA](https://aaramirez.github.io/radius-y-aaa/temario.html).

### IPv6: la salida de fondo

La solución definitiva es no necesitar NAT. **IPv6** (*Internet Protocol version 6*, protocolo de Internet versión 6) tiene direcciones de 128 bits, tantas que cada casa recibe un bloque enorme sin compartir nada. El BNG le delega a cada casa un prefijo `/56` por **DHCPv6-PD** (*DHCPv6 Prefix Delegation*, delegación de prefijos por DHCP para IPv6): el de Elena es `2001:db8:1200:3100::/56`, que el router reparte en hasta 256 redes `/64`. Cada equipo tiene su propia dirección pública IPv6.

Lo que va por IPv6 **no pasa por el CGNAT**: sale directo, sin ocupar puertos del bloque ni dejar línea en el registro. Según las estadísticas públicas de Google, alrededor de la mitad de sus usuarios ya llegan por IPv6, y los grandes sitios de video y redes sociales responden por los dos protocolos. Cuanto más tráfico va por IPv6, menos carga tiene el CGNAT.

IPv6 también devuelve lo que el CGNAT rompe: una cámara con dirección IPv6 se alcanza desde afuera si el cortafuegos del router lo permite. Ese cortafuegos sigue protegiendo la casa: bloquea lo que llega sin ser pedido, y el cliente abre solo lo que quiere.

La salida es lenta. Mientras quede un sitio o un equipo que solo hable IPv4, el operador sigue dando IPv4, y la **doble pila** (*dual stack*), la convivencia de los dos protocolos, dura años. El CGNAT no se apaga cuando llega IPv6: se va achicando.

### Práctica (en el navegador): ¿Tu conexión tiene IPv6?

Vas a comprobar si tu operador te da IPv6 y qué dirección IPv4 pública ves. Necesitas solo el navegador. Si puedes, hazlo dos veces: con el Wi-Fi de tu casa y con los datos móviles del celular.

1. Abre [test-ipv6.com](https://test-ipv6.com/), un sitio público y gratuito que prueba tu conexión, y espera a que termine.
2. Anota tu dirección IPv4, tu dirección IPv6 (si aparece) y la nota final, de 0 a 10.
3. Abre el [registro de direcciones de uso especial de IANA](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry.xhtml) y busca la fila de `100.64.0.0/10`: mira qué RFC la define y qué dice la columna *Globally Reachable* (alcanzable desde todo Internet).

**Qué observar:** si aparece una dirección IPv6 que empieza con `2`, tu operador ya te da IPv6, y el tráfico a sitios que lo soportan no pasa por ningún CGNAT. Muchas redes móviles dan IPv6 aunque el Wi-Fi de la casa no lo tenga. En el registro de IANA, `100.64.0.0/10` figura con la [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598) y como no alcanzable desde Internet: por eso una conexión que llega desde afuera no puede encontrar a una casa que solo tiene esa dirección. Si usas una **VPN** (*Virtual Private Network*, red privada virtual, un túnel cifrado hacia otra red), verás las direcciones de la VPN.

> **Un caso real.** Un operador FTTH de la región que crecía rápido puso a sus clientes residenciales nuevos detrás de CGNAT, con bloques chicos para estirar sus direcciones. Meses después llegaron los reclamos de páginas que cargaban a medias en horas pico, siempre de casas con muchos equipos: el CGNAT mostraba miles de clientes topando con su bloque cada noche. Agrandaron el bloque y activaron el segundo bloque a pedido. Luego llegó un pedido judicial con solo la dirección y la hora: no pudieron identificar a nadie y tuvieron que explicar por qué hacía falta el puerto. Desde entonces acuerdan con el área legal el formato de los pedidos, registran por bloque con la hora sincronizada y empujan IPv6, que cada año le quita tráfico al CGNAT.

La regla con la que Fibra Ejemplo decide cuánto CGNAT usar, y con la que cierra este capítulo, es esta: **CGNAT compra tiempo frente a la falta de direcciones, a cambio de servicios que se rompen y registros que hay que guardar.**

### Pruébate

- **¿Por qué un operador pone a sus clientes detrás de CGNAT?**
  Respuesta: Porque las direcciones IPv4 públicas se agotaron y comprarlas es caro. Con CGNAT, decenas de clientes comparten una misma dirección pública, cada uno con su bloque de puertos.
- **¿Por qué el CGNAT usa el rango 100.64.0.0/10 y no una dirección privada como 10.0.0.0/8?**
  Respuesta: Porque las privadas ya las usan los clientes dentro de sus casas y oficinas; si la dirección WAN del router fuera del mismo rango que su red interna, el router no sabría hacia dónde mandar los paquetes. El rango 100.64.0.0/10 está reservado solo para operadores ([RFC 6598](https://www.rfc-editor.org/rfc/rfc6598)).
- **Con bloques de 1 024 puertos y los puertos del 0 al 1023 reservados, ¿cuántos clientes caben por dirección pública? ¿Y con bloques de 2 048?**
  Respuesta: 64 512 ÷ 1 024 = 63 clientes. Con bloques de 2 048, 64 512 ÷ 2 048 = 31,5, es decir 31 clientes.
- **Un cliente dice que abrió un puerto en su router y no puede ver sus cámaras desde afuera. Su sesión tiene la dirección 100.64.12.37. ¿Qué pasa y qué le ofreces?**
  Respuesta: Está detrás de CGNAT: la conexión que viene de Internet muere en el CGNAT, que no tiene ninguna regla para esa casa. Se le ofrece usar la aplicación en la nube del fabricante, usar IPv6 si su equipo lo soporta o contratar una IP pública.
- **Llega un pedido judicial con una dirección pública y una hora, sin puerto. ¿Se puede identificar al cliente?**
  Respuesta: No con certeza: a esa hora pudo haber hasta 63 clientes detrás de esa dirección. Hay que pedir el puerto de origen; contestar con uno solo sería adivinar.
- **¿Qué ventaja tiene registrar por bloque y no por conexión?**
  Respuesta: Se escriben dos líneas por cliente cuando recibe y devuelve un bloque, en lugar de una por cada una de sus miles de conexiones diarias; el registro es muchísimo más chico y no guarda los destinos que visitó.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona el mercado de transferencias de direcciones IPv4 y qué reglas pone LACNIC para vender o comprar un bloque?
   Pista: busca «política de transferencias LACNIC IPv4».
2. ¿Qué mensajes intercambian un router y un CGNAT con PCP para abrir un puerto, y por qué el protocolo no se popularizó?
   Pista: busca «Port Control Protocol [RFC 6887](https://www.rfc-editor.org/rfc/rfc6887)».
3. ¿Qué son DS-Lite y 464XLAT, y en qué se diferencian del NAT444 de este capítulo?
   Pista: busca «DS-Lite [RFC 6333](https://www.rfc-editor.org/rfc/rfc6333)» y «464XLAT [RFC 6877](https://www.rfc-editor.org/rfc/rfc6877)».
4. ¿Qué campos lleva un registro IPFIX de un evento de NAT y en qué se diferencia de un mensaje syslog?
   Pista: busca «IPFIX NAT logging [RFC 8158](https://www.rfc-editor.org/rfc/rfc8158)».
5. ¿Cuánto tiempo mantiene abierta un CGNAT una conexión TCP o UDP que no tiene tráfico, y quién decide ese valor?
   Pista: busca «NAT timeout [RFC 4787](https://www.rfc-editor.org/rfc/rfc4787) [RFC 5382](https://www.rfc-editor.org/rfc/rfc5382)».
6. ¿Cómo sincronizan la hora los equipos de una red con NTP, y qué precisión se consigue?
   Pista: busca «Network Time Protocol estratos».

### Para saber más

- [IP: direcciones, subredes, ARP, NAT e IPv6, capítulo 5 de Cómo funciona un telco](https://aaramirez.github.io/telco/05-ip.html) · lectura
- [RFC 6598: IANA-Reserved IPv4 Prefix for Shared Address Space (inglés)](https://www.rfc-editor.org/rfc/rfc6598) · norma
- [RFC 6888: Common Requirements for Carrier-Grade NATs (inglés)](https://www.rfc-editor.org/rfc/rfc6888) · norma
- [RFC 7422: Deterministic Address Mapping to Reduce Logging in Carrier-Grade NAT Deployments (inglés)](https://www.rfc-editor.org/rfc/rfc7422) · norma
- [RFC 6269: Issues with IP Address Sharing (inglés)](https://www.rfc-editor.org/rfc/rfc6269) · norma
- [Estadísticas de IPv6 de Google (inglés)](https://www.google.com/intl/en/ipv6/statistics.html) · datos

---

# Escala y alta disponibilidad: la noche en que vuelve la luz

*Un BNG pasa el día entero tranquilo, con unas pocas sesiones nuevas por segundo, hasta que vuelve la luz en una zona y veinte mil casas tocan la puerta en el mismo minuto. Este capítulo cuenta cómo se dimensiona para ese minuto, qué pasa si RADIUS no contesta y cómo se duplica el BNG para que una falla no deje a oscuras a media ciudad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/10-escala-y-alta-disponibilidad.html.

Son las once y cuarenta de la noche de un martes. Una falla en una subestación eléctrica deja sin energía a la zona norte de la ciudad: Las Acacias y una docena de barrios más, unas veinte mil casas con fibra de Fibra Ejemplo. La central Norte tiene baterías y generador, y sigue funcionando. Las **ONT** (*Optical Network Terminal*, terminal de red óptica), las cajas de fibra de las casas, en cambio, se apagan todas a la vez, porque casi nadie tiene una batería en casa.

En el centro de operaciones, la cuenta de sesiones de `BNG-NORTE-1`, uno de sus dos **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), los equipos que abren la conexión de cada cliente, cae de cincuenta mil a treinta mil en un par de minutos. El BNG está perfecto: solo se quedó sin clientes al otro lado. El operador de turno sabe que lo difícil no es el apagón, sino lo que viene después.

A la una y cuarto vuelve la luz. En menos de dos minutos, veinte mil ONT arrancan y piden sesión casi en el mismo segundo; entre ellas, la de Elena Paredes, en la casa 14. Si la red está bien diseñada, a la una y veinte todos navegan. Si no, medio barrio pasa la madrugada con el router intentando conectarse. Este capítulo cuenta la diferencia.

## Dimensionar: sesiones totales, sesiones por segundo y tráfico

**Dimensionar** (*dimensioning*) es decidir qué tamaño necesita un equipo para la carga que va a recibir. En un BNG no hay un solo número que lo diga todo, sino tres, y cada uno se agota por un motivo distinto.

**Sesiones totales.** Cuántos clientes puede tener conectados a la vez. Cada sesión ocupa memoria en el BNG: su dirección, su plan, sus contadores, su cola de velocidad (capítulo 8) y, si hay **CGNAT** (*Carrier-Grade NAT*, traducción de direcciones de nivel de operador), su bloque de puertos (capítulo 9). Los fabricantes publican un máximo por equipo y por tarjeta, y conviene no pasar de un porcentaje de ese máximo. `BNG-NORTE-1` tiene unos 50 000 suscriptores en un día normal.

**Sesiones por segundo.** Cuántas sesiones nuevas puede abrir en un segundo. Abrir una sesión es trabajo del **plano de control** (*control plane*), la parte del BNG que piensa (capítulo 2): conversar con la ONT por **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet) o por **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), preguntar a **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), sacar una dirección del pool y armar las reglas del plan. Es mucho más trabajo que despachar paquetes, y por eso este número es mucho más chico que el primero: un BNG que mantiene decenas de miles de sesiones puede abrir quizás unos cientos por segundo. En un día normal le alcanza de sobra, porque las sesiones nuevas llegan de a poco.

**Tráfico.** Cuántos **gigabits por segundo** (*Gbps*) puede mover el **plano de datos** (*data plane*), la parte que despacha los paquetes. Si los 50 000 clientes de `BNG-NORTE-1` tienen planes de 200 y 500 Mbps, la suma de lo contratado pasa de diez terabits por segundo. Pero nunca navegan todos a tope al mismo tiempo: en la **hora pico** (*busy hour*), la hora del día con más tráfico, el promedio por cliente ronda unos pocos megabits por segundo. Con 4 Mbps por cliente, un número de ejemplo, el BNG necesita unos 200 Gbps, que entran por varios puertos de 100 Gbps. La relación entre lo vendido y lo que de verdad se usa se llama **sobresuscripción** (*oversubscription*), y es la que hace posible el negocio de la banda ancha.

*Diagrama: **Las tres medidas de un BNG.** Una barra por medida para `BNG-NORTE-1`: la parte llena es la carga de un día normal, la línea punteada la carga con los clientes de su gemelo y el borde derecho la capacidad (números de ejemplo). Las sesiones totales y el tráfico van holgados aun con el doble de clientes; las sesiones por segundo casi no se usan en un día normal, pero en una tormenta la demanda se sale de la barra.* ([ver el diagrama](https://aaramirez.github.io/bng/10-escala-y-alta-disponibilidad.html#10-diagrama-1))

Las tres medidas se dimensionan con una regla que cambia todo: **`BNG-NORTE-1` no se compra para sus 50 000 clientes, sino para 100 000**, porque tiene que poder tomar los de `BNG-NORTE-2` si este cae. Lo mismo vale al revés. En un día normal, cada uno trabaja a la mitad de lo que puede o menos: ese es el límite que le permite tomar los clientes del otro. No es desperdicio: es el precio de que una falla no deje a nadie afuera, y lo retoman las secciones del final.

### Práctica (en la terminal): Mide la puerta de tu operador en la hora pico

Vas a medir varias veces la demora y la pérdida en los primeros saltos hacia Internet, uno de los cuales suele ser el BNG de tu operador. Solo envía paquetes de prueba, como `ping`. En macOS instala antes `mtr` con `brew install mtr`; en Linux, con el gestor de paquetes de tu distribución (por ejemplo `sudo apt install mtr-tiny`).

```
# Windows
pathping -n -h 4 -q 30 1.1.1.1

# macOS y Linux
mtr -n -r -c 30 1.1.1.1
```

1. Corre el comando una vez a media mañana y anota, para el segundo y el tercer salto, la demora promedio y el porcentaje de pérdida. En Windows tarda menos de un minuto.
2. Córrelo otra vez entre las nueve y las diez de la noche, la hora pico típica de los hogares.
3. Compara las dos mediciones salto por salto.

**Qué observar:** si la demora del segundo o tercer salto sube mucho de noche y el destino final también empeora, la red de tu operador está cerca de su capacidad en la hora pico, en el BNG o en la agregación. Si un salto intermedio muestra pérdida pero los siguientes no, no es un problema: muchos equipos contestan las pruebas con baja prioridad. Los resultados cambian según el operador, el barrio y la hora.

## La tormenta de sesiones cuando vuelve la luz

Cuando vuelve la luz en la zona norte, las veinte mil ONT arrancan casi juntas. Cada una tarda alrededor de un minuto en encender, sincronizarse con la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende las fibras del barrio, y quedar en línea; las diferencias entre modelos las reparten en una ventana de unos cuarenta segundos. Y al quedar en línea, todas hacen lo mismo: piden sesión. A ese aluvión se le dice **tormenta de sesiones** (*session storm*, también *login storm* o avalancha).

Veinte mil pedidos en cuarenta segundos son unos quinientos por segundo. Si el BNG puede abrir cuatrocientos por segundo, no alcanza, pero eso solo debería significar que algunas casas esperan un poco más. El problema es otro, y es más traicionero.

### Por qué una tormenta puede no terminar nunca

El equipo de la casa no espera para siempre. Si manda un pedido y no recibe respuesta en unos segundos, lo repite. Las reglas de DHCP, en la [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131), dicen cómo: el primer reintento a los 4 segundos, el siguiente a los 8, luego a los 16, a los 32 y a los 64, con un poco de azar para que no todos repitan al mismo tiempo. Con PPPoE pasa algo parecido con el primer mensaje, el **PADI** (*PPPoE Active Discovery Initiation*, el aviso con que el router busca un BNG, capítulo 3).

Ahora mira lo que pasa dentro del BNG desbordado. Los pedidos que no puede atender en el momento hacen fila en su plano de control. La fila crece, y cuando un pedido llega a su turno ya pasaron más de cuatro segundos: la ONT que lo mandó ya se cansó y mandó otro. El BNG gasta su trabajo en abrir una sesión que nadie va a usar, mientras el segundo pedido espera más atrás en la misma fila. Cuanto más trabaja el BNG, más trabajo inútil hace. Es un **colapso por congestión** (*congestion collapse*): el equipo trabaja al cien por ciento y casi nadie entra.

La salida parece contraria al sentido común: **dejar entrar a menos para que entren todos**. Se llama **límite de tasa** (*rate limiting*) y forma parte de la **protección del plano de control** (*control plane protection*). El BNG acepta en su plano de control solo los pedidos que puede atender a tiempo, por ejemplo trescientos sesenta por segundo, y descarta el resto en la entrada, antes de gastar trabajo en ellos. Muchos equipos lo aplican además por **VLAN** (*Virtual Local Area Network*, red de área local virtual), la etiqueta que separa el tráfico de cada zona, o por puerto, para que un solo barrio no se quede con toda la capacidad. La ONT cuyo pedido se descartó no recibe respuesta, reintenta a los pocos segundos y, en algún reintento, entra.

*Diagrama: **La tormenta, sin límite y con límite.** Tres participantes: las ONT de la zona, el plano de control del BNG y RADIUS; el tiempo corre hacia abajo. A la izquierda, sin límite: los pedidos hacen fila, el BNG atiende uno que ya tiene seis segundos, la respuesta llega a una ONT que ya reintentó y la descarta, y el reintento vuelve a la fila (la flecha curva). A la derecha, con límite: el BNG acepta trescientos sesenta por segundo y descarta el resto en la entrada; cada pedido aceptado se responde a tiempo y los descartados entran en la vuelta siguiente. Verde: la conversación con la casa; rosado: la consulta a RADIUS.* ([ver el diagrama](https://aaramirez.github.io/bng/10-escala-y-alta-disponibilidad.html#10-diagrama-2))

El número de clientes, la capacidad del BNG y la de RADIUS deciden si la tormenta dura un minuto o media hora. Pruébalo con los números de la zona norte.

> **Laboratorio interactivo: Vuelve la luz**
>
> Restablece la energía de una zona con 20 000 clientes y mira, segundo a segundo, cuántos pedidos llegan, cuántas sesiones se abren y cuántos clientes ya navegan. Compara sin límite de tasa y con límite. Después mueve la capacidad del BNG y la de RADIUS, y busca el punto en que la tormenta deja de colapsar aunque no haya límite.
>
> Modelo simplificado con números de ejemplo: las ONT terminan de arrancar entre los 45 y los 105 segundos, la mayoría en los cuarenta del medio; cada una reintenta a los 4, 8, 16, 32 y 64 segundos, con un segundo de azar, como pide la RFC 2131; un pedido que espera más de 4 segundos ya no le sirve a la ONT. La curva gris cuenta los primeros pedidos y también los reintentos: por eso sus picos pasan con creces los 500 por segundo del texto. Con límite, el BNG acepta el 90 % de lo que puede atender.
>
> Se usa en la página: https://aaramirez.github.io/bng/10-escala-y-alta-disponibilidad.html#10-lab-1

Otras dos defensas se suman al límite: más capacidad de control, que en un BNG separado en control y datos (capítulo 2) crece en servidores comunes, y **escalonar el regreso**, con ONT que esperan un tiempo al azar antes de pedir sesión para aplanar la ola. Ninguna reemplaza al límite.

## Si RADIUS no responde: nadie entra, o entran con una regla de respaldo

El BNG no decide solo a quién deja entrar: le pregunta a RADIUS (capítulo 5). Si RADIUS no contesta, ninguna sesión nueva puede abrirse. Las que ya estaban abiertas siguen navegando, porque el BNG ya tiene sus reglas; el daño aparece cuando alguien necesita entrar, y la noche del apagón son veinte mil a la vez.

Por eso Fibra Ejemplo tiene dos servidores en la central, `radius-1` y `radius-2`, con la misma base de clientes, y los dos están configurados en cada BNG. El BNG sigue unas reglas simples que conviene conocer, porque explican las demoras que ve un cliente:

1. Manda el pedido a `radius-1` y espera la respuesta unos segundos, por ejemplo tres.
2. Si no llega, repite el mismo pedido al mismo servidor, una o dos veces.
3. Si sigue sin respuesta, lo marca como **caído** (*dead*) por un tiempo, por ejemplo un minuto, y manda el pedido a `radius-2`.
4. Mientras `radius-1` está marcado como caído, todos los pedidos nuevos van directo a `radius-2`, sin esperar.
5. Pasado ese tiempo, prueba de nuevo con `radius-1`.

Con tres segundos de espera y una repetición, el primer cliente que llegó justo cuando `radius-1` falló espera unos seis segundos; los que vienen después ya no esperan. En la tormenta hay una trampa: si `radius-1` no estaba caído sino lento por la carga, el BNG le pasa toda la carga a `radius-2`, que también se pone lento. Por eso RADIUS se dimensiona para la tormenta igual que el BNG, y el límite de tasa del BNG también lo protege.

*Diagrama: **Cuando RADIUS no contesta.** Cuatro participantes: la ONT, el BNG, `radius-1` y `radius-2`; el tiempo corre hacia abajo. ① La ONT pide sesión. ② El BNG pregunta a `radius-1` y no hay respuesta: tres segundos de espera, una repetición, otros tres. ③ Lo marca como caído y pregunta a `radius-2`. ④ `radius-2` responde con el plan. ⑤ El BNG abre la sesión. Abajo, el caso extremo: si `radius-2` tampoco contesta, el BNG rechaza o deja entrar con un perfil de respaldo. A la derecha, el tiempo de cada fase.* ([ver el diagrama](https://aaramirez.github.io/bng/10-escala-y-alta-disponibilidad.html#10-diagrama-3))

### Cuando no contesta ninguno

Si los dos servidores caen a la vez, por un error en una actualización o porque se cayó la base de datos que comparten, el BNG tiene que hacer algo con los clientes que piden entrar. Hay dos opciones, y elegir entre ellas no es una decisión técnica sino de negocio:

- **Nadie entra.** Es lo más seguro desde el punto de vista del cobro: ningún cliente suspendido navega gratis. El costo es que cualquier cliente que reinicie su router se queda sin servicio hasta que RADIUS vuelva, y si eso coincide con un apagón, la zona entera.
- **Entran con una regla de respaldo.** El BNG deja entrar a cualquier línea conocida con un perfil básico configurado en el propio equipo, por ejemplo `PLAN-200`, y lo anota. Cuando RADIUS vuelve, las sesiones se corrigen con los cambios en caliente del capítulo 6. El costo es que, durante la falla, un cliente suspendido o uno de 500 Mbps navegan como uno de 200.

Con **IPoE** (*IP over Ethernet*, IP sobre Ethernet), la sesión sin usuario ni clave de Las Acacias, algunos BNG suman una tercera vía: reutilizar por un tiempo la última respuesta de RADIUS para cada línea, así que Elena volvería a entrar con `PLAN-500`.

Un detalle que importa a finanzas: los avisos de **contabilidad** (*accounting*), los registros de inicio, avance y fin de cada sesión, tampoco llegan si RADIUS está caído. Un BNG bien configurado los guarda y los reenvía cuando el servidor vuelve. El protocolo RADIUS a fondo, sus tiempos y sus reintentos están en el curso de [RADIUS y AAA](https://aaramirez.github.io/radius-y-aaa/temario.html).

## Dos BNG en espejo: sesiones sincronizadas y paso al de respaldo

¿Y si el que falla es el BNG? Una tarjeta que se quema, una actualización que sale mal, un error de software: en un instante, 50 000 clientes pierden su puerta. La OLT tiene el mismo problema a menor escala, y el curso de [OLT](https://aaramirez.github.io/olt/temario.html) muestra cómo se duplican sus piezas por dentro. El BNG lleva la idea un paso más allá: no basta con duplicar las piezas, hay que duplicar el equipo.

> **Imagínalo así.** Piensa en dos cajeros de un banco, uno al lado del otro. Si el primero se enferma a media mañana, la fila se pasa al segundo. Lo que cambia la experiencia del cliente es si el segundo cajero sabe lo que estaba haciendo el primero. Si no lo sabe, cada cliente de la fila vuelve a empezar desde cero. Si los dos cajeros comparten una libreta donde el primero anotó todo, el segundo sigue justo donde quedó y el cliente apenas nota el cambio.

Los dos BNG de la central Norte son esos dos cajeros. Cada grupo de clientes tiene uno **activo** (*active*), que atiende sus sesiones, y otro **en espera** (*standby*), listo para tomarlas. La diferencia está en la libreta compartida.

**Sin espejo**, el BNG de respaldo no sabe nada de las sesiones del otro. Cuando el activo cae, todos sus clientes tienen que abrir sesión de nuevo, y la manera en que se enteran depende del tipo de sesión:

- Con **PPPoE**, los dos extremos se mandan **ecos** del **LCP** (*Link Control Protocol*, protocolo de control del enlace), un «¿sigues ahí?» que el capítulo 3 presentó: el BNG, cada 30 segundos, y el router de la casa, por lo general con un ritmo parecido. Tres ecos perdidos seguidos cierran la sesión. Cuando el BNG cae, el router se queda sin respuestas y, entre 60 y 90 segundos después de la falla, 50 000 routers piden sesión al BNG que queda: la tormenta de la sección anterior, ahora sin apagón.
- Con IPoE es peor. El router de la casa no tiene eco: solo vuelve a hablar con DHCP cuando le toca **renovar** su dirección, normalmente a la mitad del tiempo de su **concesión** (*lease*), el plazo por el que se le prestó la dirección (capítulo 4). El BNG de respaldo no lo conoce y descarta sus paquetes, y el cliente puede quedar sin navegar durante minutos u horas hasta que le toque renovar o alguien reinicie el router. Algunos BNG acortan la espera porque abren la sesión IPoE con el primer paquete que llega de la casa, sin esperar al DHCP (capítulo 6).

**Con espejo**, los dos BNG mantienen una conexión entre ellos por la que el activo le copia al de espera cada sesión que abre: quién es el cliente, su **S-VLAN** (*Service VLAN*, VLAN de servicio, la de su zona) y su C-VLAN (la de su casa), su dirección, su plan, sus contadores. A esto se le dice **redundancia con estado** (*stateful redundancy*). Cuando el activo cae, el de espera ya tiene todas las sesiones armadas. Solo falta que el tráfico cambie de camino.

Para eso, los dos BNG y los equipos de alrededor se vigilan con **BFD** (*Bidirectional Forwarding Detection*, detección bidireccional de fallas de reenvío, [RFC 5880](https://www.rfc-editor.org/rfc/rfc5880)), un protocolo que manda saludos muy cortos varias veces por segundo. Con tres saludos perdidos de cincuenta milisegundos cada uno, la falla se detecta en ciento cincuenta milésimas de segundo. El de espera se declara activo, avisa a la agregación que ahora él atiende esas VLAN y anuncia hacia el core que las direcciones de esos clientes se alcanzan por él. Del lado de la casa, la dirección de la puerta de enlace que usan los clientes es la misma en los dos BNG, como en **VRRP** (*Virtual Router Redundancy Protocol*, protocolo de redundancia de router virtual, [RFC 5798](https://www.rfc-editor.org/rfc/rfc5798)), así que el router de la casa no tiene que cambiar nada.

*Diagrama: **El paso al BNG de respaldo, con espejo.** Cuatro participantes: la casa de Elena, la agregación, `BNG-NORTE-1` (activo) y `BNG-NORTE-2` (en espera); el tiempo corre hacia abajo. ① Elena abre su sesión en `BNG-NORTE-1` y ② este la copia a `BNG-NORTE-2` (S-VLAN 2010, C-VLAN 1301, `100.64.12.37`, `PLAN-500`). ③ `BNG-NORTE-1` deja de responder los saludos BFD; ④ a las 150 milésimas, `BNG-NORTE-2` se declara activo y ⑤ avisa a la agregación y al core que atiende la S-VLAN 2010. ⑥ El tráfico de Elena sigue con la misma dirección y el mismo plan. A la derecha, el tiempo de cada fase.* ([ver el diagrama](https://aaramirez.github.io/bng/10-escala-y-alta-disponibilidad.html#10-diagrama-4))

Cada fabricante del mercado tiene su versión de este mecanismo, y no se entienden entre marcas: los dos BNG de un par son del mismo fabricante y la misma versión de software. Pruébalo con los números de la central Norte.

> **Laboratorio interactivo: Falla el BNG**
>
> Elige si los dos BNG están en espejo y si las sesiones son PPPoE o IPoE. Aprieta «Apagar BNG-NORTE-1» y mira, minuto a minuto, cuántos de sus 50 000 clientes navegan. Mueve el intervalo del eco LCP, la duración de la concesión de IPoE y cuántas sesiones por segundo abre el BNG que queda, y compara los minutos-cliente perdidos en cada caso.
>
> Modelo simplificado: con PPPoE el router de la casa, que también manda ecos LCP, da la sesión por muerta tras tres perdidos (con ecos cada 30 s, entre 60 y 90 s después de la falla); con IPoE vuelve a hablar con DHCP al renovar, a la mitad de su concesión; con espejo, BFD detecta la falla en 150 ms y el paso tarda en total cerca de un segundo. El BNG que queda tiene límite de tasa, así que no colapsa.
>
> Se usa en la página: https://aaramirez.github.io/bng/10-escala-y-alta-disponibilidad.html#10-lab-2

### Práctica (en la terminal): Mira la concesión de tu dirección

Tu computadora recibe su dirección por DHCP desde el router de tu casa, que en eso funciona como un BNG en miniatura. Vas a ver por cuánto tiempo se la prestaron. Los comandos solo leen la configuración; no la cambian.

```
# Windows
ipconfig /all

# macOS
ipconfig getpacket en0

# Linux
ip -4 addr show
```

1. En Windows, busca en tu adaptador activo las líneas «Concesión obtenida» y «La concesión expira» (*Lease Obtained* y *Lease Expires*) y calcula la diferencia.
2. En macOS, busca la línea `lease_time`: es el tiempo en segundos, escrito en hexadecimal (`0x15180` son 86 400 segundos, un día). Si tu Wi-Fi no es `en0`, prueba con `en1`.
3. En Linux, busca `valid_lft` en la dirección de tu interfaz: son los segundos que le quedan a la concesión. Si dice `forever`, la dirección se configuró a mano.
4. Si quieres ver la concesión que tu router recibió del operador, entra a la página de estado de tu router y busca la sección de Internet o WAN. Solo mira: no cambies nada.

**Qué observar:** el tiempo de la concesión suele ir de una hora a varios días. Un equipo con IPoE vuelve a hablar con el servidor de direcciones a la mitad de ese tiempo, así que si su BNG cayera sin espejo, el router podría pasar horas sin darse cuenta. Por eso los operadores que usan IPoE sin redundancia con estado eligen concesiones más cortas, a cambio de más mensajes DHCP todo el día. Si tu operador usa PPPoE, la página del router muestra un usuario y no una concesión.

## Repartir clientes entre varios BNG

Con dos BNG hay una pregunta más: ¿uno trabaja y el otro mira, o trabajan los dos?

La forma más simple es **activo y en espera** (*active-standby*): `BNG-NORTE-1` atiende a todos y `BNG-NORTE-2` solo espera. Funciona, pero tiene dos defectos. Medio equipo carísimo está ocioso todo el año, y nadie sabe de verdad si el de espera funciona hasta el día que hace falta.

Fibra Ejemplo hace otra cosa: **activo y activo** (*active-active*) por grupos. Los clientes se reparten por su S-VLAN, la etiqueta de zona que pone la OLT (capítulo 4 y el curso de OLT). La S-VLAN 2010, la de Las Acacias, tiene a `BNG-NORTE-1` como activo y a `BNG-NORTE-2` en espera; otras zonas, al revés. Cada BNG atiende unos 50 000 clientes y es el respaldo de los 50 000 del otro. Los dos trabajan todos los días, y cada uno está probado con tráfico real.

*Diagrama: **El par de la central Norte, repartido por zonas.** A la izquierda, unas veinte OLT, entre ellas `OLT-NORTE-1` con Las Acacias; en el medio, la agregación con enlaces dobles; a la derecha, los dos BNG unidos por el enlace de copia de sesiones, con `radius-1` y `radius-2` arriba. Las zonas azules, entre ellas la S-VLAN 2010, son activas en `BNG-NORTE-1` y están en espera en `BNG-NORTE-2`; las naranjas, al revés. Abajo, la carga de cada BNG: unos 50 000 clientes, o 100 000 si toma los del otro.* ([ver el diagrama](https://aaramirez.github.io/bng/10-escala-y-alta-disponibilidad.html#10-diagrama-5))

Cuando el operador crece, el par se vuelve un grupo. Con tres BNG que se respaldan entre todos, cada uno puede trabajar a dos tercios de su capacidad: si cae uno, sus clientes se reparten entre los otros dos. A esto se le dice **N+1**, y ahorra equipos a cambio de complicar la copia de sesiones. Otro reparto es poner los dos BNG de un par en **centrales distintas**, la **redundancia geográfica** (*geo-redundancy*), para que un incendio en un edificio no se lleve a los dos.

## Actualizar el BNG sin cortar sesiones

Actualizar el software de un BNG es la falla planificada por excelencia: si se hace mal, es un apagón que alguien eligió provocar. Hay tres maneras de hacerlo bien.

**Actualizar con el equipo en servicio** (*ISSU*, *In-Service Software Upgrade*, actualización de software en servicio). En un BNG de chasis con dos tarjetas de control (capítulo 2), se actualiza primero la que está en espera, se le pasa el mando, y después se actualiza la otra. Mientras tanto, el plano de datos sigue despachando paquetes con las reglas que ya tiene. Los clientes no se enteran. Funciona solo entre versiones que el fabricante declara compatibles, y por eso no siempre está disponible.

**Mover a los clientes al gemelo.** Con espejo, el operador pasa a mano todas las zonas activas de `BNG-NORTE-1` a `BNG-NORTE-2`, igual que en una falla pero controlado. Confirma que todas las sesiones siguen vivas en el gemelo, actualiza `BNG-NORTE-1` sin clientes, lo prueba, le devuelve sus zonas y, otra noche, repite al revés. A esto se le dice **drenar** (*drain*) un equipo.

**Actualizar por partes.** En un BNG separado en control y datos (capítulo 2), las piezas son programas en servidores y se actualizan una por una, drenando cada una antes.

*Diagrama: **Actualizar drenando, paso a paso.** Cinco recuadros con los dos BNG: ① normal; ② drenar, con las zonas de `BNG-NORTE-1` en `BNG-NORTE-2`, que queda con unos 100 000 clientes; ③ actualizar `BNG-NORTE-1` sin clientes y probarlo; ④ devolverle sus zonas; ⑤ repetir otra noche con `BNG-NORTE-2`. Debajo, el riesgo de cada paso: durante ② y ③ la central no tiene respaldo.* ([ver el diagrama](https://aaramirez.github.io/bng/10-escala-y-alta-disponibilidad.html#10-diagrama-6))

En los tres casos valen las mismas reglas de oficio: una **ventana de mantenimiento** (*maintenance window*) de madrugada, cuando hay menos tráfico; un solo BNG por noche; una prueba con unos pocos clientes antes de mover a todos; y un plan escrito para volver a la versión anterior si algo sale mal. El capítulo 31 de [Cómo funciona un telco](https://aaramirez.github.io/telco/31-el-noc.html) cuenta cómo se agendan esas ventanas y cómo se avisa a los clientes. Y como cada paso es repetible, es candidato a hacerse con programas en lugar de a mano, el tema del curso [Automatizar el BNG](https://aaramirez.github.io/automatizacion-del-bng/temario.html).

> **Un caso real.** Un operador FTTH de la región tenía dos BNG por central, sin copia de sesiones. Una madrugada, una actualización reinició el principal antes de lo previsto. Los clientes con PPPoE volvieron en minutos, tras una tormenta que el respaldo aguantó con su límite de tasa. Los de IPoE siguieron sin navegar hasta media mañana: tenían concesiones de doce horas y el respaldo no los conocía. Atención recibió cientos de llamadas por algo que se resolvía reiniciando el router. El operador activó la copia de sesiones, acortó las concesiones mientras tanto y agregó un paso a su plan de mantenimiento: mover a los clientes al gemelo antes de tocar nada.

> **En la práctica.** Cuando una zona vuelve de un apagón, la cuenta de sesiones del BNG es el mejor termómetro: debería subir rápido hasta donde estaba antes del corte. Si se estanca o baja otra vez, hay una tormenta mal contenida o un RADIUS lento. Para atención vale una regla sencilla: en la hora siguiente a un apagón zonal, un «no tengo Internet» de esa zona casi nunca necesita un técnico, sino unos minutos o reiniciar el router. El capítulo 11 muestra cómo se lee eso sesión por sesión.

La regla con la que Fibra Ejemplo dimensiona y duplica sus BNG, y con la que cierra este capítulo, es esta: **un BNG se dimensiona para el peor minuto, no para el promedio, y siempre tiene a quién pasarle sus sesiones.**

### Pruébate

- **¿Cuáles son las tres medidas con que se dimensiona un BNG y cuál suele agotarse primero en un apagón?**
  Respuesta: Sesiones totales, sesiones nuevas por segundo y tráfico. En un apagón se agotan las sesiones por segundo, porque miles de equipos piden sesión a la vez y abrir una sesión es trabajo del plano de control.
- **Si cada BNG de un par tiene 50 000 clientes, ¿para cuántos hay que dimensionarlo y por qué?**
  Respuesta: Para unos 100 000, porque si su gemelo cae tiene que tomar también sus clientes.
- **¿Por qué un BNG sin límite de tasa puede tardar más en reconectar a todos que uno con límite?**
  Respuesta: Porque sin límite los pedidos hacen fila, llegan a su turno cuando la ONT ya reintentó y el BNG gasta su trabajo en respuestas que nadie usa. Con límite descarta en la entrada lo que no puede atender a tiempo, y cada pedido aceptado se responde a tiempo.
- **Si `radius-1` no contesta, ¿qué hace el BNG?**
  Respuesta: Espera unos segundos, repite el pedido una o dos veces, lo marca como caído por un tiempo y manda el pedido a `radius-2`. Mientras esté marcado como caído, los pedidos nuevos van directo a `radius-2`.
- **¿Por qué, sin espejo, un cliente con IPoE puede tardar mucho más en volver que uno con PPPoE?**
  Respuesta: Porque el router con PPPoE detecta la falla con el eco LCP en uno o dos minutos y pide sesión, mientras que el de IPoE solo vuelve a hablar con DHCP cuando renueva su concesión, que puede ser horas después.
- **¿Qué es drenar un BNG?**
  Respuesta: Mover todas sus sesiones a su gemelo de forma controlada, con copia de sesiones, para poder actualizarlo o repararlo sin clientes.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la memoria TCAM y por qué limita cuántas reglas y sesiones puede tener un equipo de red?
   Pista: busca «TCAM router capacidad».
2. ¿Cómo funcionan las baterías que algunos operadores entregan con la ONT, y por qué casi nadie las tiene en casa?
   Pista: busca «ONT battery backup unit».
3. ¿Qué es el retroceso exponencial (*exponential backoff*) y en qué otros protocolos se usa además de DHCP?
   Pista: busca «exponential backoff Ethernet CSMA/CD».
4. ¿Qué diferencia hay entre detectar una falla con BFD y con los temporizadores propios de un protocolo de enrutamiento como OSPF o BGP?
   Pista: busca «BFD vs hello timers».
5. ¿Qué es el efecto rebaño (*thundering herd*) en sistemas informáticos y cómo se parece a la tormenta de sesiones?
   Pista: busca «thundering herd problem».

### Para saber más

- [RFC 2131: Dynamic Host Configuration Protocol (inglés)](https://www.rfc-editor.org/rfc/rfc2131) · norma (la sección 4.1 fija los reintentos de 4 a 64 segundos)
- [RFC 5880: Bidirectional Forwarding Detection (inglés)](https://www.rfc-editor.org/rfc/rfc5880) · norma
- [AAA y RADIUS, capítulo 20 de Cómo funciona un telco](https://aaramirez.github.io/telco/20-aaa-y-radius.html) · lectura
- [Energía y respaldo, capítulo 15 de Cómo funciona un telco](https://aaramirez.github.io/telco/15-energia-y-respaldo.html) · lectura

---

# Operar el BNG: sesiones, diagnóstico y «conecta pero no navega»

*Todo lo que le pasó a la conexión de un cliente queda escrito en el BNG y en RADIUS: cuándo entró, con qué dirección, con qué plan y por qué se cerró. Este capítulo enseña a leerlo, a diagnosticar el clásico «conecta pero no navega» sin mandar a nadie y a vigilar los números que dicen, cada día, si el BNG está sano.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bng/11-operar-el-bng.html.

Lunes, nueve de la mañana, en el centro de atención de Fibra Ejemplo. Entra una llamada de Elena Paredes, de la casa 14 de Las Acacias: «El router dice que está conectado, tiene todas las luces bien, pero no abre ninguna página». La agente tiene dos caminos. Uno es el de siempre: pedirle que reinicie el router, esperar, y si no funciona, agendar una visita para el jueves. El otro toma treinta segundos: buscar la sesión de Elena en el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo que abre la conexión de cada cliente, y leer lo que dice.

La sesión dice que Elena está conectada desde hace tres días, con su dirección y su prefijo IPv6, pero con la política `SUSPENDIDO`. Su factura venció el viernes. El router no miente: está conectado. Lo que pasa es que el BNG solo la deja llegar al portal de pago. La agente se lo explica, Elena paga desde el celular con datos móviles y, un minuto después, navega. Nadie fue a su casa.

Ese es el oficio de este capítulo: **leer la sesión antes de mandar a nadie**. Lo usan atención, el **NOC** (*Network Operations Center*, centro de operaciones de red), cobranza y quien diseña la red. Se trata de saber dónde mirar, qué significa cada dato y qué números vigilar para enterarse de un problema antes que los clientes.

## Buscar a un cliente: su sesión, su dirección, su perfil y desde cuándo está conectado

El BNG guarda, para cada sesión abierta, una ficha con todo lo que sabe del cliente. Cada fabricante la muestra con sus comandos y sus pantallas, pero el contenido es casi el mismo en todas las marcas, porque sale de las mismas cuatro tareas del capítulo 1: abrir la sesión, preguntar a **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), el servidor que sabe quién es cliente y qué plan tiene, dar la dirección y aplicar la política.

Así se vería la ficha de Elena. La salida es inventada y simplificada para el curso; un equipo real muestra más líneas y con otros nombres.

```
BNG-NORTE-1> mostrar suscriptor circuito "OLT-NORTE-1 xpon 0/5/3:1"
Suscriptor        : OLT-NORTE-1 xpon 0/5/3:1  (IPoE, usuario = circuito)
Interfaz          : lag-1:2010.1301  (S-VLAN 2010, C-VLAN 1301)
MAC de la ONT     : 00:00:5e:00:53:14
Circuito (op. 82) : OLT-NORTE-1 xpon 0/5/3:1
Remoto (op. 82)   : EJMP0001A2B3
Dirección IPv4    : 100.64.12.37        pool ACACIAS-CGN
Prefijo IPv6      : 2001:db8:1200:3100::/56   (DHCPv6-PD)
Política          : SUSPENDIDO  (antes PLAN-500; cambiada por CoA el 2026-11-28 00:05)
Estado            : activa desde 2026-11-27 07:12:40  (3 d 01:47)
RADIUS            : radius-1   Acct-Session-Id 0A1B2C3D-0007F2
Contadores        : bajada 41,2 GB   subida 3,8 GB
CGNAT             : 203.0.113.45   puertos 12288 a 13311
```

Cada línea responde una pregunta distinta, y vale la pena saber de dónde sale:

- **Quién es.** La interfaz con sus dos **VLAN** (*Virtual Local Area Network*, red de área local virtual), las etiquetas de zona y de casa, el circuito y el remoto los pone la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende las fibras del barrio: son la identificación de línea con la **opción 82** (*DHCP option 82*, la información que el equipo de acceso agrega a los pedidos DHCP), que el capítulo 4 explica y que el curso de [OLT](https://aaramirez.github.io/olt/temario.html) configura. En una sesión **IPoE** (*IP over Ethernet*, IP sobre Ethernet) como la de Elena, el usuario ante RADIUS es el circuito, y el número de serie de la **ONT** (*Optical Network Terminal*, terminal de red óptica), la caja de fibra de la casa, va como remoto. La **MAC** (*Media Access Control address*, dirección de control de acceso al medio) es la dirección de fábrica de esa ONT, que en casa de Elena también hace de router. En una sesión **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet), en lugar del circuito aparece el usuario, por ejemplo `jgomez@fibraejemplo`.
- **Con qué dirección.** La IPv4 sale del pool (capítulo 7) y es compartida, del rango `100.64.0.0/10`; el prefijo IPv6, que llega por **DHCPv6-PD** (*DHCPv6 Prefix Delegation*, delegación de prefijo por DHCP para IPv6), es el `/56` de toda la casa. La línea de **CGNAT** (*Carrier-Grade NAT*, traducción de direcciones de nivel de operador) dice con qué dirección pública y qué bloque de 1 024 puertos sale a Internet (capítulo 9).
- **Con qué plan.** La política es lo que RADIUS mandó, o lo que un cambio en caliente, un **CoA** (*Change of Authorization*, cambio de autorización), puso después (capítulo 6). Aquí está la respuesta al reclamo de Elena.
- **Desde cuándo.** La hora de inicio y el tiempo conectado. Una sesión de tres días dice que la conexión es estable; una de cuatro minutos, en alguien que reclama cortes, dice que algo la está tirando.
- **Cuánto usó.** Los contadores de bytes, que también viajan a RADIUS en la contabilidad.

*Diagrama: **La ficha de una sesión y de dónde sale cada dato.** En el centro, la ficha de la sesión de Elena en `BNG-NORTE-1`, dividida en cinco bloques: quién es, con qué dirección, con qué plan, desde cuándo y cuánto usó. Alrededor, las fuentes de cada bloque, unidas por flechas: la OLT aporta las VLAN y la opción 82; la ONT de la casa, su MAC; el pool y el servidor DHCPv6, las direcciones; RADIUS y los cambios en caliente, la política; el CGNAT, la dirección pública y el bloque de puertos; el propio BNG, la hora y los contadores. Abajo, las llaves para buscar: cualquiera de esos datos sirve para encontrar la sesión.* ([ver el diagrama](https://aaramirez.github.io/bng/11-operar-el-bng.html#11-diagrama-1))

### Buscar por cualquier dato

Lo práctico es que **cualquiera de esos datos sirve para encontrar la sesión**. Atención busca por el número de cliente, que los sistemas del negocio traducen al circuito o al usuario. El técnico de campo busca por el número de serie de la ONT. Quien recibe un reclamo de abuso busca por la dirección. Y quien recibe un pedido de la justicia con una dirección pública, un puerto y una hora busca en los registros de CGNAT, como enseña el capítulo 9.

Hay una diferencia importante entre el BNG y RADIUS. **El BNG sabe lo que pasa ahora**: solo tiene las sesiones abiertas. **RADIUS sabe lo que pasó**: guarda la contabilidad de cada sesión, con su inicio, sus avances y su fin, por semanas o meses. Si Elena dice «ayer en la noche se me cortó tres veces», el BNG ya no lo sabe; los registros de RADIUS, sí. Por eso un buen diagnóstico mira las dos cosas, y por eso las herramientas de atención las juntan en una sola pantalla.

## Los motivos de cierre de sesión y lo que dice cada uno

Cada vez que una sesión se cierra, el BNG le avisa a RADIUS con un último registro de contabilidad, el de fin (*Accounting-Request* con *Acct-Status-Type = Stop*). Ese registro lleva un dato que vale oro para el diagnóstico: el **motivo de cierre** (*Acct-Terminate-Cause*), un número definido en la [RFC 2866](https://www.rfc-editor.org/rfc/rfc2866) que dice por qué terminó la sesión.

La norma define dieciocho motivos, pensados en la época de los módems. En un BNG aparecen casi siempre los mismos siete u ocho, y cada fabricante decide cuál anota en cada situación, así que conviene leerlos con la documentación del equipo a mano. Estas son las lecturas más comunes:

| Motivo (número) | Qué suele significar en un BNG | Qué se hace |
|---|---|---|
| *User-Request* (1) | El router cerró la sesión de forma ordenada: mandó un **PADT** (*PPPoE Active Discovery Terminate*, aviso de fin de sesión PPPoE) o liberó su dirección en DHCP. Alguien lo reinició desde su menú o lo apagó con el botón | Nada, si es ocasional. Si se repite, preguntar quién toca el router |
| *Lost-Carrier* (2) | El BNG dejó de oír al cliente: los ecos **LCP** (*Link Control Protocol*, protocolo de control del enlace) no tuvieron respuesta (PPPoE) o la concesión venció sin renovarse (IPoE). Se fue la luz en la casa, se desenchufó la ONT o se cortó la fibra | Mirar la OLT: si la ONT cayó, el problema es de energía o de fibra |
| *Idle-Timeout* (4) | La sesión estuvo sin tráfico más del tiempo permitido | Raro en fibra residencial; revisar si se configuró por error |
| *Session-Timeout* (5) | Venció el tiempo máximo que RADIUS le dio a la sesión, por ejemplo en un prepago o en una renovación diaria | Normal si es el diseño; el cliente vuelve a entrar solo |
| *Admin-Reset* (6) | Alguien o algún sistema cerró la sesión a propósito: un operador, o una orden de desconexión desde RADIUS (*Disconnect-Request*, [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176)) | Ver quién: un cambio de plan con desconexión, una suspensión, un técnico |
| *NAS-Request* (10) y *NAS-Error* (9) | El propio BNG decidió cerrarla, por un error interno o por una regla propia | Si son pocos, mirar el caso; si son miles a la vez, mirar el BNG |
| *NAS-Reboot* (11) | El BNG se reinició | Es una falla del BNG o una actualización: capítulo 10 |

El motivo de una sesión aislada dice poco; el patrón dice mucho. Tres cierres por *Lost-Carrier* en una noche, en una casa, suelen ser un enchufe flojo, una ONT que se reinicia por calor o un corte de luz del barrio. Doscientos cierres por *Lost-Carrier* en el mismo minuto, todos de clientes del mismo puerto de la OLT, son un corte de fibra o de energía en la calle: lo atiende quien cuida la planta, no atención. Y una ola de *Admin-Reset* a la medianoche del día de corte es, simplemente, cobranza trabajando.

*Diagrama: **Tres maneras de cerrar una sesión y lo que queda escrito.** Tres participantes: el router de la casa, el BNG y RADIUS; el tiempo corre hacia abajo, en tres franjas. Arriba, el cierre ordenado: ① el router manda un PADT; ② el BNG cierra y avisa a RADIUS con un *Accounting-Request Stop* con motivo *User-Request*. En el medio, la pérdida: ③ el BNG manda ecos LCP que no reciben respuesta; ④ al tercero cierra y avisa con motivo *Lost-Carrier*. Abajo, el cierre a pedido: ⑤ RADIUS manda un *Disconnect-Request*; ⑥ el BNG confirma con un *Disconnect-ACK*, cierra y avisa con motivo *Admin-Reset*. En las tres franjas, el último mensaje es el mismo registro de fin; solo cambia el motivo.* ([ver el diagrama](https://aaramirez.github.io/bng/11-operar-el-bng.html#11-diagrama-2))

### Cuando la sesión ni siquiera se abre

Los motivos de cierre sirven para sesiones que existieron. Si el cliente no logra entrar, no hay sesión ni motivo de cierre: lo que hay son **rechazos**. Cada vez que RADIUS responde con un *Access-Reject* (capítulo 5), lo anota en su propio registro con el motivo, y algunos servidores se lo cuentan al cliente en un atributo de texto (*Reply-Message*). Los más comunes son cuatro: usuario o línea desconocida, que suele ser un alta que todavía no llegó a RADIUS; clave incorrecta, que en PPPoE casi siempre es un router cambiado o reseteado; sesión duplicada, cuando las mismas credenciales ya tienen una sesión abierta en otra parte; y cuenta dada de baja.

Del lado del BNG hay un caso más que no pasa por RADIUS: RADIUS acepta al cliente, pero **el pool no tiene direcciones libres** y el BNG no puede dársela. El cliente queda sin sesión aunque todo lo demás esté bien. El capítulo 7 cuenta cómo se evita; aquí importa saber que el registro del BNG lo dice con todas las letras.

Ahora te toca a ti. Llegan cinco reclamos al mismo tiempo.

> **Laboratorio interactivo: Diagnostica la sesión**
>
> Elige uno de los cinco clientes que reclaman. Lee lo que dice el BNG de su sesión y lo que registró RADIUS, y decide si el problema es la clave, la cuenta, el pool o el equipo. Cada respuesta trae la explicación de qué línea delataba el problema. Intenta resolver los cinco sin mandar a nadie a la casa.
>
> Las pantallas son inventadas y simplificadas; cada fabricante muestra estos datos con sus propios comandos. Las líneas importantes no están resaltadas: encontrarlas es parte del ejercicio.
>
> Se usa en la página: https://aaramirez.github.io/bng/11-operar-el-bng.html#11-lab-1

## «Conecta pero no navega»: dirección, DNS, perfil de portal o CGNAT

«El router dice que está conectado, pero no navega» es quizás el reclamo más común y el que más visitas inútiles genera. La palabra «conectado» confunde: para el router puede significar que tiene luz, que tiene sesión PPPoE o que recibió una dirección, y ninguna de las tres garantiza que el cliente llegue a una página web. El diagnóstico se hace en un orden fijo, de lo más básico a lo más fino, y casi todo se puede ver desde el BNG y desde la casa sin mover a nadie.

> **Imagínalo así.** Piensa en alguien que llega a un edificio de oficinas con su credencial nueva. La credencial abre el torniquete de la entrada, así que «está adentro». Pero puede que la tarjeta no tenga cargado su piso, y el ascensor solo lo lleve a recepción; o que el directorio del lobby esté desactualizado y no encuentre la oficina que busca; o que la recepción de su piso esté llena y lo hagan esperar. Estar adentro no es lo mismo que llegar a donde uno va.

**1. ¿La sesión tiene dirección?** Una sesión PPPoE puede quedar a medias: el enlace se negoció y la clave se aceptó, pero la dirección no llegó, por ejemplo porque el pool está lleno. El router muestra «conectado» y no tiene con qué hablar. En la ficha se ve de inmediato: falta la línea de la dirección IPv4, o falta el prefijo IPv6 y la casa solo tiene una de las dos.

**2. ¿Qué política tiene?** Si la política es `SUSPENDIDO`, el BNG solo deja llegar al portal de pago, el **jardín amurallado** (*walled garden*) del capítulo 6. El síntoma es característico: casi ninguna página carga, porque las páginas cifradas no pueden redirigirse al portal sin que el navegador muestre un error de seguridad, y de vez en cuando aparece la página de pago. Es el caso de Elena. También puede ser una política equivocada: un `PLAN-200` donde debía haber `PLAN-500` no impide navegar, pero genera el reclamo de velocidad del capítulo 8.

**3. ¿Funcionan los DNS?** El BNG le entrega al router, junto con la dirección, la dirección de los servidores **DNS** (*Domain Name System*, sistema de nombres de dominio) que traducen nombres a direcciones. Si esos servidores no responden, o si alguien configuró en el router unos DNS que no existen, todo lo que usa nombres falla, que es casi todo. La prueba clásica es la de la práctica de abajo: si llegar a una dirección numérica funciona y llegar a un nombre no, el problema es el DNS.

**4. ¿Y el CGNAT?** Con CGNAT, la navegación común funciona, pero algunas cosas no. Una cámara a la que el cliente quiere entrar desde afuera, un juego en línea que necesita recibir conexiones o una **VPN** (*Virtual Private Network*, red privada virtual) de trabajo pueden fallar, como cuenta el capítulo 9. Hay además dos fallas propias del CGNAT que se ven en sus registros: un cliente que **agota su bloque de puertos**, porque tiene muchos aparatos o un programa que abre miles de conexiones, y deja de poder abrir conexiones nuevas a ratos; y una dirección pública que algún sitio bloqueó porque otro cliente que la comparte hizo algo indebido.

**5. Si todo está bien en el BNG**, el problema está dentro de la casa: el **Wi-Fi** (*wireless network*, red inalámbrica), el aparato del cliente o la configuración del router. Ahí el diagnóstico pasa a la gestión remota del equipo, en el curso de [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html), y al curso de [ONT](https://aaramirez.github.io/ont/temario.html). Hay un sexto sospechoso que el capítulo 3 ya contó: con PPPoE, un tamaño de paquete mal ajustado hace que algunos sitios carguen y otros no.

*Diagrama: **«Conecta pero no navega», en orden.** Un árbol de decisión de arriba hacia abajo. Arriba, la pregunta de partida: ¿la OLT ve la ONT y el BNG tiene sesión? Si no, el problema no es este: es de luz o de apertura de sesión. Si sí, cinco preguntas en fila, cada una con su salida a la derecha: ¿tiene dirección IPv4 y prefijo IPv6? (si no: pool o DHCPv6); ¿la política es la del plan? (si es `SUSPENDIDO`: cobranza, el cliente paga y un cambio en caliente lo devuelve); ¿responden los DNS? (si no: DNS del operador o del router); ¿el CGNAT le da puertos y su dirección pública no está bloqueada? (si no: más puertos, otra dirección o IP pública); y si todo está bien, la casa: Wi-Fi, equipo o router, que se mira por gestión remota.* ([ver el diagrama](https://aaramirez.github.io/bng/11-operar-el-bng.html#11-diagrama-3))

### Práctica (en la terminal): Separa la dirección del DNS

Vas a hacer, desde tu computadora, las mismas pruebas que hace soporte para saber si llegas a Internet por dirección, por nombre y por web. Solo consultan: no cambian nada.

```
# Windows
ping -n 4 1.1.1.1
nslookup example.com
nslookup example.com 1.1.1.1
curl.exe -sI http://example.com

# macOS y Linux
ping -c 4 1.1.1.1
nslookup example.com
nslookup example.com 1.1.1.1
curl -sI http://example.com
```

1. El `ping` prueba que llegas a una dirección numérica de Internet sin usar nombres. Anota si responde.
2. El primer `nslookup` usa los DNS que te entregó tu red: los del router, que a su vez suelen usar los que entregó el BNG. Fíjate en la línea «Servidor» (*Server*) para ver cuál respondió.
3. El segundo `nslookup` pregunta directamente a un DNS público. Compara la respuesta con la anterior.
4. El `curl` pide solo la cabecera de una página web sin cifrar y muestra el código de respuesta.

**Qué observar:** si el `ping` responde y los dos `nslookup` dan una dirección, tu dirección y tus DNS están bien. Si el `ping` responde pero solo el segundo `nslookup` funciona, el problema son los DNS que te entregó tu red: es el paso 3 del diagnóstico. Si nada responde, el problema está antes: la dirección o la sesión. El `curl` debería mostrar `HTTP/1.1 200 OK`; un cliente suspendido vería en cambio una redirección (un código `302` con una línea `Location:` hacia el portal de pago). Algunas redes bloquean el `ping`; en ese caso, guíate por las otras pruebas.

## Indicadores diarios: sesiones activas, rechazos, pools y uso de CGNAT

Diagnosticar a un cliente es mirar una sesión. Operar un BNG es mirar todas a la vez, todos los días, con un puñado de números que dicen si el equipo está sano. A esos números se les dice **indicadores** (*KPI*, *Key Performance Indicators*, indicadores clave de desempeño), y en un BNG hay unos pocos que no pueden faltar:

- **Sesiones activas.** La curva más importante. Tiene una forma diaria muy estable: baja un poco de madrugada, cuando algunos routers se apagan, y se mantiene el resto del día. Lo que importa es compararla con la misma hora de la semana anterior: una caída brusca es una falla; una caída lenta, clientes que se van.
- **Sesiones nuevas por segundo.** Casi plana en un día normal. Un pico dice que muchos clientes entraron a la vez: volvió la luz en una zona, se reinició una OLT o hubo una tormenta como la del capítulo 10.
- **Rechazos y su motivo.** Cuántos *Access-Reject* por minuto, separados por motivo, más los pedidos que el propio BNG no pudo atender, como los de un pool sin direcciones. Unos pocos son normales: claves mal escritas, altas a medio hacer. Un salto repentino, sobre todo de un solo motivo, suele venir de un cambio en los sistemas que alimentan a RADIUS.
- **Tiempo de respuesta de RADIUS.** Cuántos milisegundos tarda en contestar y cuántas veces no contesta. Si sube, la próxima tormenta será peor.
- **Uso de los pools.** El porcentaje ocupado de cada pool de direcciones. Se vigila con dos alarmas, al 80 % y al 90 %, para agregar direcciones antes de que se llene (capítulo 7).
- **Uso del CGNAT.** Cuántos bloques de puertos están asignados por cada dirección pública y cuántas veces un cliente pidió un bloque y no lo hubo (capítulo 9).
- **Cierres por motivo.** La tabla de la sección anterior, contada por hora y por zona. Es la que convierte doscientos reclamos en una sola causa.
- **Tráfico y carga del equipo.** Los gigabits por segundo de cada enlace frente a su capacidad y el uso del procesador del plano de control.

Estos números salen del BNG por varios caminos: los consultan cada pocos minutos los sistemas de monitoreo con **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red), el BNG los empuja en tiempo real con **telemetría en flujo continuo** (*streaming telemetry*), o se calculan a partir de los registros de contabilidad que guarda RADIUS. Los fabricantes del mercado ofrecen sus propias consolas, y muchas redes los muestran en tableros de herramientas libres como Grafana.

*Diagrama: **De dónde salen los indicadores.** A la izquierda, `BNG-NORTE-1` y `BNG-NORTE-2`; arriba, `radius-1` y `radius-2`. Tres caminos de datos salen hacia la derecha: los contadores del BNG, por SNMP y por telemetría, hacia el sistema de monitoreo; los avisos y registros del BNG, por **syslog** (*system logging*, el registro de eventos del equipo), hacia el mismo sistema; y la contabilidad de RADIUS hacia su base de registros. Del sistema de monitoreo salen las alarmas y el tablero del NOC; de la base de registros, las consultas de atención y los reportes del negocio. Un recuadro punteado marca lo que es del curso de NMS: el monitoreo y las alarmas de toda la red.* ([ver el diagrama](https://aaramirez.github.io/bng/11-operar-el-bng.html#11-diagrama-4))

Mira un día entero de un BNG y encuentra el momento en que algo empezó a fallar.

> **Laboratorio interactivo: Tablero del BNG**
>
> Elige uno de los tres días del tablero. Mueve el cursor por las 24 horas y mira juntas las sesiones activas, los rechazos por minuto y el uso del pool. Cuando encuentres la hora en que algo empezó a fallar, márcala y lee qué pasó y qué indicador lo delató primero.
>
> Datos inventados de un BNG de unos 50 000 suscriptores (unas 48 000 sesiones activas), cada cinco minutos. El pool es el más lleno del BNG, con alarmas al 80 % y al 90 %. Una marca cuenta como acierto si cae a menos de 20 minutos del inicio real.
>
> Se usa en la página: https://aaramirez.github.io/bng/11-operar-el-bng.html#11-lab-2

### Práctica (en el navegador): Lee un tablero de verdad

Vas a recorrer un tablero público de demostración de Grafana, una herramienta libre con la que muchas redes muestran sus indicadores. No necesitas registrarte.

1. Abre [play.grafana.org](https://play.grafana.org) y entra a cualquiera de los tableros de ejemplo (*dashboards*) de la página de inicio.
2. Cambia el rango de tiempo, arriba a la derecha, a las últimas 24 horas y luego a los últimos 7 días.
3. Pasa el cursor sobre una curva y lee el valor en un momento dado. Busca un pico o una caída.
4. Si el tablero tiene líneas de umbral o paneles que cambian de color, fíjate en qué valor cambian.

**Qué observar:** un mismo dato cuenta historias distintas según el rango: en 24 horas se ve la forma del día; en 7 días, si un lunes se parece a otro lunes. Así se lee la curva de sesiones activas de un BNG: no por su valor, sino por si se aparta de su forma habitual. Los tableros de ejemplo cambian con el tiempo, pero la manera de leerlos es la misma.

## Las alarmas y el monitoreo de toda la red están en «NMS»

Los indicadores sirven si alguien se entera cuando se salen de lo normal. Convertir un número en una **alarma** (*alarm*), decidir el umbral, juntar las alarmas del BNG con las de la OLT, la agregación y RADIUS para encontrar una sola causa, y avisar a quien corresponde, es el trabajo de los sistemas de gestión de red. Todo eso, para todos los equipos y no solo para el BNG, está en el curso de [NMS](https://aaramirez.github.io/nms/temario.html), y el NOC que los mira está en el capítulo 31 de [Cómo funciona un telco](https://aaramirez.github.io/telco/31-el-noc.html). Lo propio del BNG es saber qué indicadores exponer y qué significan; el resto lo hace el NMS.

## La intercepción legal, en una línea

En muchos países, la ley obliga a los operadores a poder entregar a una autoridad, con una orden judicial, una copia del tráfico de un cliente determinado: la **intercepción legal** (*lawful interception*). El BNG es un punto natural para hacerlo, porque es el que sabe qué sesión es de quién. Hay normas públicas que definen las interfaces, como las del comité técnico de intercepción legal de **ETSI** (*European Telecommunications Standards Institute*, instituto europeo de normas de telecomunicaciones). Es una función de acceso muy restringido, a cargo de un equipo designado y fuera del trabajo de soporte, y este curso no la desarrolla.

> **Un caso real.** Un operador FTTH de la región mandaba un técnico cada vez que un cliente decía «tengo luz pero no navego». Cuando revisó un trimestre de visitas, descubrió que en más de la mitad el técnico no había cambiado nada: el cliente estaba suspendido, tenía los DNS mal puestos en el router o le había cambiado el router sin avisar y la clave PPPoE ya no coincidía. Todo eso estaba escrito en la sesión del BNG y en los registros de RADIUS. El operador puso en la pantalla de atención la ficha de la sesión, el último motivo de cierre y los últimos rechazos de cada cliente, con una guía de preguntas en el orden de este capítulo. Las visitas por ese motivo bajaron a menos de la mitad, y las que quedaron eran, de verdad, problemas en la casa.

> **En la práctica.** Antes de mandar a nadie, tres preguntas en orden. ¿La OLT ve la ONT? Si no, es luz o energía, y no tiene sentido mirar el BNG. ¿El BNG tiene sesión? Si no, mira los rechazos de RADIUS y el pool: clave, cuenta, alta incompleta o direcciones. ¿La sesión está completa y con el plan correcto? Si no, mira la política y la dirección. Solo cuando las tres están bien el problema está en la casa. Y cuando muchos clientes reclaman a la vez, no se mira cliente por cliente: se mira el tablero, porque el motivo de cierre repetido en una zona dice más que cien llamadas.

La regla con la que Fibra Ejemplo opera sus BNG, y con la que cierra este capítulo y el curso, es esta: **todo lo que le pasó a la sesión de un cliente queda en el BNG y en RADIUS: leerlo antes de mandar a nadie.**

### Pruébate

- **¿Qué cinco preguntas responde la ficha de una sesión en el BNG?**
  Respuesta: Quién es (VLAN, circuito, MAC o usuario), con qué dirección (IPv4, prefijo IPv6 y salida por CGNAT), con qué plan (la política), desde cuándo está conectado y cuánto usó.
- **Un cliente dice que anoche se le cortó tres veces. ¿Dónde lo buscas, en el BNG o en RADIUS?**
  Respuesta: En RADIUS, que guarda la contabilidad de las sesiones pasadas con su inicio, su fin y su motivo de cierre. El BNG solo sabe de las sesiones abiertas ahora.
- **¿Qué suele indicar un motivo de cierre *Lost-Carrier* y qué indica si aparece en doscientos clientes del mismo puerto en el mismo minuto?**
  Respuesta: Que el BNG dejó de oír al cliente, por falta de energía, una ONT desenchufada o un corte de fibra. En doscientos clientes del mismo puerto a la vez, un corte de fibra o de energía en la calle.
- **El router dice «conectado», el `ping` a una dirección numérica responde, pero ninguna página abre por su nombre. ¿Qué paso del diagnóstico falla?**
  Respuesta: El de los DNS: la dirección funciona, pero la traducción de nombres no.
- **¿Por qué un cliente suspendido ve que «casi ninguna página carga» en lugar de ver siempre el portal de pago?**
  Respuesta: Porque las páginas cifradas no se pueden redirigir al portal sin que el navegador muestre un error de seguridad; solo algunas páginas sin cifrar llegan a mostrar el portal.
- **¿Por qué la curva de sesiones activas se compara con la misma hora de la semana anterior y no con un número fijo?**
  Respuesta: Porque tiene una forma diaria y semanal propia; lo que delata una falla es que se aparte de esa forma, no su valor absoluto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué otros datos, además del motivo de cierre, define la [RFC 2866](https://www.rfc-editor.org/rfc/rfc2866) para el registro de contabilidad, y cuáles usa un operador para facturar o para responder a la justicia?
   Pista: busca «[RFC 2866](https://www.rfc-editor.org/rfc/rfc2866) Acct-Input-Octets Acct-Session-Time».
2. ¿Qué es gNMI y cómo describen los modelos de datos YANG, como los de OpenConfig, los contadores que un equipo envía por telemetría?
   Pista: busca «gNMI YANG OpenConfig telemetry».
3. ¿Cómo detectan los celulares y las computadoras que están detrás de un portal cautivo, y qué propone la [RFC 8910](https://www.rfc-editor.org/rfc/rfc8910) para avisarles?
   Pista: busca «captive portal detection» y «[RFC 8910](https://www.rfc-editor.org/rfc/rfc8910)».
4. ¿Cómo pide un operador que saquen una de sus direcciones públicas de una lista de bloqueo, y qué tiene que demostrar antes?
   Pista: busca «IP blocklist delisting request».
5. ¿Qué leyes obligan a la intercepción legal en tu país y qué autoridad la puede pedir?
   Pista: busca «intercepción legal de comunicaciones» junto con el nombre de tu país.

### Para saber más

- [«No tengo Internet»: el diagnóstico por capas, capítulo 42 de Cómo funciona un telco](https://aaramirez.github.io/telco/42-no-tengo-internet.html) · lectura
- [RFC 2866: RADIUS Accounting (inglés)](https://www.rfc-editor.org/rfc/rfc2866) · norma (la sección 5.10 define los motivos de cierre)
- [RFC 5176: Dynamic Authorization Extensions to RADIUS (inglés)](https://www.rfc-editor.org/rfc/rfc5176) · norma
- [Intercepción legal en ETSI (inglés)](https://www.etsi.org/technologies/lawful-interception) · referencia
- [El NOC: monitoreo, alarmas e incidentes, capítulo 31 de Cómo funciona un telco](https://aaramirez.github.io/telco/31-el-noc.html) · lectura
