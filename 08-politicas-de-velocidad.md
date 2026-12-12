---
titulo: "Políticas de velocidad: el plan que pagó cada cliente"
curso: "BNG: la puerta de banda ancha"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/bng/08-politicas-de-velocidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
