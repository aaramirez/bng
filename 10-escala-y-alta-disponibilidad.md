---
titulo: "Escala y alta disponibilidad: la noche en que vuelve la luz"
curso: "BNG: la puerta de banda ancha"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/bng/10-escala-y-alta-disponibilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
