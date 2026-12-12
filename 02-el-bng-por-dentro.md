---
titulo: "El BNG por dentro: control, datos y BNG virtual"
curso: "BNG: la puerta de banda ancha"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/bng/02-el-bng-por-dentro.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
