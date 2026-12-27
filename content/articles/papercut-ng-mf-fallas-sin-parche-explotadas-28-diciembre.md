---
title: "PaperCut NG/MF: fallas sin parche ya explotadas, y la corrección llega el 28 de diciembre"
subtitle: PaperCut avisó que hay ataques dirigidos contra servidores NG y MF expuestos a internet, con cadenas de fallas que todavía no tienen parche. Las versiones 26.0.8 y 25.0.15 salen el 28 de diciembre a las 23:00 UTC. Hasta entonces, la única defensa es sacar el servidor de internet.
excerpt: PaperCut NG/MF tiene fallas sin parche ya explotadas. La corrección sale el 28 de diciembre. Qué cortar hoy, qué revisar y por qué la de diciembre no alcanza.
type: news
status: published
category: hostings-y-cloud
author: ian-poletti-lucero
published: 2026-12-27
updated: 2026-12-27
products: []
meta_title: "PaperCut NG/MF: ataques antes del parche del 28"
meta_description: "PaperCut NG/MF tiene fallas sin parche ya explotadas. La corrección sale el 28 de diciembre. Qué cortar hoy, qué revisar y por qué la de diciembre no alcanza."
---

**PaperCut** publicó el 24 de diciembre un [aviso anticipado](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/) para **PaperCut NG y MF**, su software de gestión de impresión que se instala en un servidor propio. La empresa dice que recibió informes confidenciales de grupos de inteligencia y del laboratorio de seguridad de **Anthropic** sobre ataques de varios pasos generados con IA contra el producto, y que sabe de *"targeted exploitation of servers that can be reached from the internet"*. Las fallas no tienen parche todavía.

La corrección llega con **PaperCut NG/MF 26.0.8 y 25.0.15**, el **lunes 28 de diciembre a las 23:00 UTC**: las 20:00 en Buenos Aires y Santiago, las 17:00 en Ciudad de México. Son 4 días después del aviso, y unas 114 horas en total sin parche. Hasta entonces, la recomendación del fabricante es una sola: **sacar el servidor de internet**. PaperCut cree que el ataque está *"deliberately timed"* para aprovechar las vacaciones de fin de año, cuando hay poca gente mirando.

| Si tenés | Qué hacer |
|---|---|
| PaperCut NG o MF accesible desde internet | Bloquear hoy todo acceso entrante en el firewall, incluido el que pasa por un proxy inverso, y revisar los indicadores |
| PaperCut NG o MF 26.0.7 o 25.0.14, las versiones del 10 de diciembre | Actualizar igual el 28: no incluyen esta corrección |
| PaperCut NG o MF 24 o anterior | Pasar a la 26 cuanto antes: PaperCut no va a llevar el arreglo a esas versiones |
| PaperCut Hive, Pocket, Mobility Print o Print Deploy | Nada: PaperCut dice que no están afectados |

## ¿Qué se sabe de los ataques contra PaperCut NG y MF?

Poco, y a propósito. PaperCut dice que la cadena de ataque es *"sophisticated and complex, chaining multiple CVEs"*, pero no va a publicar los números ni los detalles técnicos hasta que salga la versión corregida. No dijo cuántos servidores fueron atacados ni quién está detrás, y aclara que no sabe si son los mismos atacantes de agosto.

Sí explicó el papel de Anthropic: sus investigadores detectaron actividad sospechosa con sus propios mecanismos y, con ayuda de su modelo Claude, identificaron posibles exploits y los reprodujeron en su laboratorio. Le pasaron la información a PaperCut bajo su política de divulgación coordinada. PaperCut agrega que también la ayudaron otros investigadores externos, y que la versión del 28 incluye además correcciones de su propia revisión interna.

```svg
<svg viewBox="0 0 680 234" role="img" aria-label="Las ventanas de riesgo de PaperCut NG y MF entre el 24 de diciembre y el 1 de enero, en hora UTC. Del 24 de diciembre a las 05:00 al 28 a las 23:00, unas 114 horas, PaperCut conoce ataques dirigidos contra servidores expuestos a internet y no hay versión corregida: la única defensa es cortar el acceso desde internet. El 28 a las 23:00 salen las versiones 26.0.8 y 25.0.15. Desde ese momento, según PaperCut, la industria ve que en 24 a 48 horas bots automatizados convierten un parche en ataque, así que la ventana para actualizar es corta. La marca roja señala el tramo sin parche.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">PaperCut NG/MF: 114 horas sin parche y después 48 para actualizar</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Diciembre de 2026, hora UTC. El rojo marca el tramo con ataques y sin versión corregida.</text>
  <path d="M196 76 V176" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="196" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">24</text>
  <path d="M249.2 76 V176" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="249.2" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">25</text>
  <path d="M302.5 76 V176" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="302.5" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">26</text>
  <path d="M355.8 76 V176" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="355.8" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">27</text>
  <path d="M409 76 V176" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="409" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">28</text>
  <path d="M462.2 76 V176" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="462.2" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">29</text>
  <path d="M515.5 76 V176" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="515.5" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">30</text>
  <path d="M568.8 76 V176" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="568.8" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">31</text>
  <path d="M622 76 V176" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="622" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">1 ene</text>
  <text x="186" y="99" class="ch-strong" font-size="10.5" text-anchor="end" font-weight="600" fill="currentColor">Aviso de PaperCut, sin parche</text>
  <rect x="207.1" y="86" width="252.9" height="18" rx="4" class="ch-bar-hi ch-mark" fill="#e23a3a"><title>Del 24 de diciembre a las 05:00 UTC al 28 a las 23:00 UTC: ataques dirigidos conocidos y ninguna versión corregida</title></rect>
  <text x="186" y="129" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">Versiones 26.0.8 y 25.0.15</text>
  <rect x="460" y="116" width="162" height="18" rx="4" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Desde el 28 de diciembre a las 23:00 UTC: PaperCut publica las versiones 26.0.8 y 25.0.15</title></rect>
  <text x="186" y="159" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">Bots que invierten el parche</text>
  <rect x="460" y="146" width="106.5" height="18" rx="4" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Del 28 de diciembre a las 23:00 UTC al 30 a las 23:00 UTC: las 24 a 48 horas en que, según PaperCut, bots automatizados convierten un parche en ataque</title></rect>
  <text x="20" y="200" class="ch-label" font-size="10" fill="currentColor" opacity="0.8">El parche sale el 28 a las 23:00 UTC: las 20:00 en Buenos Aires y Santiago, las 17:00 en México.</text>
  <text x="20" y="224" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: aviso anticipado de PaperCut del 24 de diciembre de 2026.</text>
</svg>
```

El motivo del aviso anticipado es la segunda barra. Según PaperCut, la industria ve que *"within 24 to 48 hours automated bots are reverse engineering and weaponizing fixes"*: un parche publicado se convierte en ataque en 24 a 48 horas. El aviso existe para que quien administra PaperCut reserve hoy el momento de actualizar, en lugar de enterarse el 29.

## ¿Por qué la versión de diciembre de PaperCut no alcanza?

Porque son fallas distintas. El [boletín del 10 de diciembre](https://www.papercut.com/kb/Main/security-bulletin-dec-2026/), publicado 14 días antes del aviso, corrigió ocho fallas en 26.0.7 y 25.0.14, y en ese momento PaperCut dijo que no sabía de ataques contra ninguna. La cadena que se explota ahora no está en esas versiones. PaperCut lo responde en su lista de preguntas: quien acaba de instalar 26.0.7 o 25.0.14 tiene que volver a actualizar.

Para las versiones **24 y anteriores** no habrá corrección. PaperCut dice que no es *"technically feasible"* llevarla atrás, y que el camino es pasar a la 26 y después instalar la versión del 28.

## ¿Cómo sé si mi servidor PaperCut está expuesto a internet?

Preguntale al equipo de red o de IT, que tiene que mirar las reglas del firewall, las redirecciones de puertos, los proxies inversos, los balanceadores y los servicios publicados. PaperCut advierte que los servidores se exponen por accidente, y da un ejemplo propio: en agosto, *"many customers found their ports had been exposed by accident"*.

Tres respuestas del aviso que cortan discusiones:

- **Un proxy inverso no protege.** Si desde internet se llega a PaperCut a través de él, el servidor está expuesto.
- **Esconder la dirección o cambiar el puerto tampoco.** Para administrar a distancia, PaperCut recomienda una VPN.
- **No usar algunas funciones no protege.** El servidor está afectado igual.

Si PaperCut no está en internet, el riesgo es menor pero no cero: alguien de adentro puede llegar al servidor. PaperCut pide tratarlo como prioridad si la red la comparten estudiantes, invitados o equipos no administrados, que es el caso típico de una escuela o una universidad.

```svg
<svg viewBox="0 0 680 366" role="img" aria-label="Qué protege un servidor PaperCut NG o MF hasta el parche del 28 de diciembre y qué no, según PaperCut. No protege: un proxy inverso, si desde internet se llega a PaperCut a través de él; esconder la dirección o cambiar el puerto; no usar algunas funciones; haber instalado 26.0.7 o 25.0.14, las versiones del 10 de diciembre; ni quedarse en la versión 24 o anterior, que no va a recibir la corrección. Sí protege: bloquear en el firewall todo acceso entrante desde internet; dar acceso remoto por VPN; instalar 26.0.8 o 25.0.15 apenas salgan; y, si hay indicios de intrusión, borrar y reconstruir el servidor con un backup limpio. La marca roja señala lo que no protege.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">PaperCut NG/MF hasta el parche: lo que protege y lo que no</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según el aviso de PaperCut. El rojo marca lo que muchos creen que alcanza.</text>
  <rect x="16" y="58" width="648" height="124" rx="8" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>No protege: Un proxy inverso, si desde internet se llega a PaperCut a través de él. Esconder la dirección o cambiar el puerto. Tampoco no usar algunas funciones. Haber instalado 26.0.7 o 25.0.14, las versiones del 10 de diciembre. Quedarse en la versión 24 o anterior: no va a recibir la corrección.</title></rect>
  <text x="32" y="82" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">No protege</text>
  <text x="32" y="104" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Un proxy inverso, si desde internet se llega a PaperCut a través de él.</text>
  <text x="32" y="123" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Esconder la dirección o cambiar el puerto. Tampoco no usar algunas funciones.</text>
  <text x="32" y="142" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Haber instalado 26.0.7 o 25.0.14, las versiones del 10 de diciembre.</text>
  <text x="32" y="161" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Quedarse en la versión 24 o anterior: no va a recibir la corrección.</text>
  <text x="340" y="200" class="ch-label" font-size="14" text-anchor="middle" fill="currentColor" opacity="0.8">↓</text>
  <rect x="16" y="210" width="648" height="124" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Protege: Bloquear en el firewall todo acceso entrante desde internet, ya. Dar acceso remoto por VPN, sin publicar el servidor. Instalar 26.0.8 o 25.0.15 apenas salgan, el 28 a las 23:00 UTC. Si hay indicios de intrusión: borrar y reconstruir con un backup limpio.</title></rect>
  <text x="32" y="234" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Protege</text>
  <text x="32" y="256" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Bloquear en el firewall todo acceso entrante desde internet, ya.</text>
  <text x="32" y="275" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Dar acceso remoto por VPN, sin publicar el servidor.</text>
  <text x="32" y="294" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Instalar 26.0.8 o 25.0.15 apenas salgan, el 28 a las 23:00 UTC.</text>
  <text x="32" y="313" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Si hay indicios de intrusión: borrar y reconstruir con un backup limpio.</text>
  <text x="20" y="356" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: aviso anticipado de PaperCut del 24 de diciembre de 2026.</text>
</svg>
```

## ¿Cómo sé si ya atacaron mi PaperCut?

PaperCut publicó una lista de señales para revisar ahora, sin esperar el parche:

1. Administradores o cuentas de usuario de PaperCut que nadie reconoce.
2. Entradas del registro de la aplicación con cuentas creadas y después borradas, o cambios de permisos de administrador que nadie hizo.
3. Acciones de escaneo, servidores de sitio o cambios de configuración que tu equipo no hizo.
4. Archivos de complementos que nadie instaló en la carpeta `[carpeta de instalación]/server/lib-ext/`.
5. Un archivo `server.log` que falta, está cortado o fue editado.
6. Reinicios del servicio sin explicación.
7. Conexiones salientes del servidor de aplicación hacia direcciones desconocidas.
8. Alertas del antivirus, del EDR o del monitoreo de red que involucren al servidor de PaperCut.

Si aparece algo, la indicación de PaperCut es fuerte: **resguardar los backups actuales, borrar y reconstruir el servidor de aplicación y restaurar un backup limpio** de antes del comportamiento sospechoso. Parchear encima no saca a quien ya entró, como pasó en [los casos en que hubo que reconstruir](/noticia/citrix-netscaler-cve-2026-88771-reconstruir-no-parchear). Ese backup limpio tiene que existir antes de necesitarlo; el criterio está en [backup y recuperación](/productos/backup-y-recuperacion).

## ¿Qué hago hoy si tengo PaperCut NG o MF?

1. **Confirmá si el servidor se ve desde internet.** No lo des por sentado.
2. **Si se ve, bloqueá todo acceso entrante en el firewall**, incluido el que pasa por un proxy inverso. Si alguien necesita entrar desde afuera, que sea por VPN; las opciones están en [la guía de acceso remoto seguro](/guia/acceso-remoto-seguro-sin-vpn).
3. **Revisá los indicadores de arriba** y que el antivirus o el EDR del servidor esté activo y alguien mire sus alertas. Si no sabés cuál conviene, está [la guía de EDR o antivirus](/guia/edr-o-antivirus-cuando-se-justifica-pyme).
4. **Reservá el momento de actualizar**: el 28 a las 23:00 UTC salen 26.0.8 y 25.0.15, desde la función de buscar actualizaciones del propio producto. No hay versión anticipada para nadie: PaperCut dice que darla antes a algunos clientes pondría en riesgo al resto.
5. **Si el equipo se va de vacaciones**, PaperCut lo dice textual: bloquear el acceso desde internet antes de irse y dejarlo así hasta poder actualizar.

PaperCut reconoce que es incómodo para quien usa una pasarela de pagos u otra función que necesita el servidor en internet, y aun así recomienda sacarlo hasta el parche.

## ¿Por qué PaperCut vuelve a ser blanco?

Es el segundo ataque importante asistido por IA contra PaperCut en 4 meses, como contamos con [la falla explotada de agosto](/noticia/papercut-ng-mf-explotado-parche-2). El propio fabricante da la explicación que le dieron los informes: lo que atrae es el tipo de organizaciones que lo usan y la gran base instalada, y los productos que están en el borde entre la red interna y la externa son blanco activo.

En la región el perfil se repite: escuelas y universidades que cobran la impresión por hoja, estudios, cooperativas y municipios, con un servidor que hace una sola cosa, funciona hace años y nadie mira. Es el mismo patrón de [Zimbra, TrueConf y MLflow](/noticia/zimbra-trueconf-software-autoalojado-parche-propio): software propio que se instaló una vez y quedó publicado.

## ¿Quién puede ignorar el aviso de diciembre de PaperCut NG/MF?

- **Quien usa PaperCut Hive, PaperCut Pocket, Mobility Print o Print Deploy** sin NG ni MF. PaperCut dice que no están afectados.
- **Quien no usa PaperCut.**

Quien tiene NG o MF solo en la red interna no puede ignorarlo: el riesgo es menor, pero tiene que actualizar el 28 igual.

## Preguntas frecuentes sobre las fallas sin parche de PaperCut NG/MF

### ¿Cuándo sale el parche de PaperCut NG/MF?

El lunes 28 de diciembre de 2026 a las 23:00 UTC, que en Australia, donde está PaperCut, ya es martes 29 a las 10:00. Son las versiones 26.0.8 y 25.0.15, y se instalan desde la función de buscar actualizaciones del producto.

### ¿Qué CVE tienen las fallas de PaperCut?

Todavía no se publicaron. PaperCut dice que la cadena encadena varios CVE y que los va a publicar en un boletín junto con la versión corregida, más otros que encontró en su revisión interna.

### ¿Instalé 26.0.7 o 25.0.14. Estoy protegido?

No contra esto. Esas versiones, del 10 de diciembre, corrigen otras fallas. Hasta el 28, si el servidor se ve desde internet, hay que cortar ese acceso, y después actualizar a 26.0.8 o 25.0.15.

### ¿Un proxy inverso protege mi servidor PaperCut?

No. PaperCut dice que si desde internet se llega a PaperCut a través del proxy, hay que tratar el servidor como público y bloquear ese acceso.

### ¿Qué tiene que ver Anthropic con PaperCut?

Su laboratorio de seguridad detectó actividad sospechosa, usó su modelo Claude para identificar y reproducir posibles exploits, y le pasó la información a PaperCut bajo divulgación coordinada. Es una de las fuentes de los informes que recibió PaperCut, junto con grupos de inteligencia y otros investigadores.

Para los términos de esta nota, está [el glosario](/guia/glosario-ciberseguridad-pymes).
