---
titulo: "CGNAT: compartir direcciones públicas entre clientes"
curso: "BNG: la puerta de banda ancha"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/bng/09-cgnat.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
