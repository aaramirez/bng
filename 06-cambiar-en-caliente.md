---
titulo: "Cambiar en caliente: CoA, corte, portal de pago y reconexión"
curso: "BNG: la puerta de banda ancha"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/bng/06-cambiar-en-caliente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
