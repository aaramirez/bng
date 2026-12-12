---
titulo: "Tabla de contenido"
curso: "BNG: la puerta de banda ancha"
url: https://aaramirez.github.io/bng/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
