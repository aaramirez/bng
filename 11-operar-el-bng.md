---
titulo: "Operar el BNG: sesiones, diagnóstico y «conecta pero no navega»"
curso: "BNG: la puerta de banda ancha"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/bng/11-operar-el-bng.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
