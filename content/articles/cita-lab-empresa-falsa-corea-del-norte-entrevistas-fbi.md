---
title: "CITA Lab: la empresa falsa de Corea del Norte que usaba entrevistas de trabajo para robar criptomonedas, según el FBI"
subtitle: El FBI hizo pública la campaña de CITA Lab, una supuesta empresa de blockchain que publicaba ofertas en 8 portales y redes, LinkedIn entre ellos, y les pedía a los candidatos clonar un repositorio con malware. Bloomberg la vincula con el robo de más de 6.000 millones de dólares a Binance. El anzuelo sirve contra cualquier empresa con ingenieros.
excerpt: El FBI expuso CITA Lab, una empresa falsa de Corea del Norte que infectaba a ingenieros con pruebas de código en entrevistas. Cómo reconocerla y qué hacer.
type: news
section: mundo
status: published
category: fundamentos-y-educacion
author: ian-poletti-lucero
published: 2026-12-21
updated: 2026-12-21
products: []
meta_title: "CITA Lab: la empresa falsa de Corea del Norte"
meta_description: "El FBI expuso CITA Lab, una empresa falsa de Corea del Norte que infectaba a ingenieros con pruebas de código en entrevistas. Cómo reconocerla y qué hacer."
---

El FBI publicó el 17 de diciembre el [aviso I-121726-PSA](https://www.ic3.gov/PSA/2026/PSA261217) sobre **CITA Lab**, una empresa que no existía y que durante unos 3 meses publicó ofertas de trabajo en 8 portales de empleo y redes. La operaba **TraderTraitor**, el grupo de Corea del Norte que el FBI señala por los grandes robos de criptomonedas, y servía para una sola cosa: atraer a empleados técnicos de empresas de blockchain y criptomonedas a entrevistas de trabajo falsas y hacerles correr malware con una supuesta prueba de código. Funcionó, según el FBI, desde fines de julio de 2026 como mínimo y hasta octubre.

La infraestructura cayó en octubre, y el FBI ya avisó a las empresas que tenían empleados comprometidos. Lo hace público ahora, casi 2 meses después, dice, *"to enable additional companies to alert their employees"* y para encontrar intrusiones que nadie denunció. El aviso no nombra víctimas. Según **Bloomberg**, citado por The Hacker News, CITA Lab fue la empresa que engañó al ingeniero de **Binance** cuya computadora abrió la puerta al [robo de más de 6.000 millones de dólares de octubre](/noticia/hackeo-binance-6300-millones-tradertraitor-devops). No pudimos leer el artículo de Bloomberg, y ni el FBI ni Binance lo confirmaron.

| Si sos | Qué hacer |
|---|---|
| Ingeniero y te ofrecieron un puesto con una prueba de código | Verificar la empresa por canales propios y correr la prueba solo en una máquina descartable |
| Alguien que ya corrió una prueba de una entrevista en su equipo de trabajo | Avisar hoy al equipo de seguridad y rotar credenciales desde otro equipo |
| Responsable de seguridad de una empresa con equipos técnicos | Prohibir por escrito correr código de procesos de selección en equipos que tocan la red de la empresa |

## ¿Cómo funcionaba CITA Lab, la empresa falsa de Corea del Norte?

CITA Lab se presentaba como proveedora de infraestructura blockchain, con sitio web, ofertas de trabajo y una página en Medium. Publicaba búsquedas en su sitio y en LinkedIn, Job3.co, Medium, dejob.ai, beBee, Jooble, X y Facebook. Además, sus falsos reclutadores escribían directo, por LinkedIn y por Maimai, su equivalente chino, a empleados de **DevOps** de empresas cripto: la gente que administra la infraestructura y suele tener las llaves de producción.

```svg
<svg viewBox="0 0 680 262" role="img" aria-label="Cómo funcionaba CITA Lab, la empresa falsa de Corea del Norte, según el aviso del FBI del 17 de diciembre de 2026. Uno: publica ofertas de trabajo en su sitio y en LinkedIn, Job3.co, Medium, dejob.ai, beBee, Jooble, X y Facebook, presentándose como proveedora de infraestructura blockchain. Dos: falsos reclutadores escriben directo por LinkedIn y Maimai a empleados DevOps de empresas de blockchain y criptomonedas. Tres: como parte de la selección, piden un examen técnico o una revisión de código que obliga a clonar un repositorio de git.citalab.com o git.citalab.net. Cuatro: al clonarlo y correrlo, el malware da acceso al equipo. Cinco: roban credenciales, escalan privilegios y se llevan las criptomonedas de la empresa de la víctima. La marca roja señala el paso tres, la prueba de código.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">CITA Lab: de una oferta de trabajo a las billeteras de la empresa</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según el aviso del FBI. El rojo marca el paso en que la víctima corre el código.</text>
  <rect x="16" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 1: Ofertas falsas, LinkedIn, Job3, Medium, X y más</title></rect>
  <text x="74" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Ofertas falsas</text>
  <text x="74" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">LinkedIn, Job3,</text>
  <text x="74" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">Medium, X y más</text>
  <path d="M134 101 H144 M139 96 L144 101 L139 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="146" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 2: Reclutador, escribe a DevOps de empresas cripto</title></rect>
  <text x="204" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Reclutador</text>
  <text x="204" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">escribe a DevOps</text>
  <text x="204" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">de empresas cripto</text>
  <path d="M264 101 H274 M269 96 L274 101 L269 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="276" y="64" width="116" height="74" rx="6" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Paso 3: Prueba de código, clonar el repo de git.citalab</title></rect>
  <text x="334" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Prueba de código</text>
  <text x="334" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">clonar el repo de</text>
  <text x="334" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">git.citalab</text>
  <path d="M394 101 H404 M399 96 L404 101 L399 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="406" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 4: Malware, entra al equipo al correr el código</title></rect>
  <text x="464" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Malware</text>
  <text x="464" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">entra al equipo</text>
  <text x="464" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">al correr el código</text>
  <path d="M524 101 H534 M529 96 L534 101 L529 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="536" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 5: Robo, credenciales y cripto de la empresa</title></rect>
  <text x="594" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Robo</text>
  <text x="594" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">credenciales y</text>
  <text x="594" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">cripto de la empresa</text>
  <text x="20" y="170" class="ch-strong" font-size="11" font-weight="600" fill="currentColor">El FBI pide no correr en equipos de trabajo código de un proceso de selección.</text>
  <text x="20" y="192" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Tampoco en equipos personales que se usen para trabajar. Si hace falta mirarlo, en un</text>
  <text x="20" y="210" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">entorno aislado. Dominios: citalab.com, git.citalab.com, citalab.net y git.citalab.net.</text>
  <text x="20" y="246" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: aviso I-121726-PSA del FBI, 17 de diciembre de 2026.</text>
</svg>
```

El paso decisivo era el tercero. Como parte de la selección, el reclutador pedía un examen técnico o una revisión de código que obligaba a clonar un repositorio alojado en `git.citalab.com` o `git.citalab.net`. Al clonarlo y correrlo en la computadora, el malware le daba acceso al atacante, que según el FBI robaba credenciales, escalaba privilegios y se llevaba las criptomonedas de la empresa de la víctima. El FBI publicó cuatro dominios: `citalab.com`, `git.citalab.com`, `citalab.net` y `git.citalab.net`.

Para parecer real, el grupo registraba dominios parecidos a los de empresas legítimas, escribía desde direcciones que imitaban a compañías reales y armaba plataformas de colaboración a las que invitaba a los candidatos, para simular una organización con equipo. La alianza de seguridad del sector cripto, SEAL, agrega en [su análisis del 5 de noviembre](https://radar.securityalliance.org/tradertraitor-vs-contagious-interview-a-look-at-binances-initial-incident-report/) que estas empresas fachada cumplen un doble papel: engañan a los candidatos y también contratan a reclutadores reales, que pueden hacer los primeros contactos de buena fe. SEAL vio otras dos en 2026, `bitfit.io` y `oddium.io`.

## ¿CITA Lab está detrás del robo a Binance?

Hay tres piezas, de solidez distinta:

- **La atribución del robo es oficial.** El [Departamento de Justicia de Estados Unidos](https://www.justice.gov/opa/pr/justice-department-announces-actions-disrupt-north-koreas-massive-theft-cryptocurrency) dijo el 12 de noviembre que *"members of the North Korean military, referred to by the FBI as 'TraderTraitor'"* robaron más de 6.000 millones de dólares a Binance el 29 de octubre, y que a 2 semanas del robo ya se habían congelado más de 2.700 millones.
- **La entrada fue una entrevista falsa, según Binance.** Su [informe inicial del 3 de noviembre](https://www.binance.com/en/blog/community/3229153443759566763) cuenta que en septiembre un ingeniero recibió una propuesta por una plataforma de empleo legítima, hizo una entrevista por video con una supuesta persona de recursos humanos y otra con el supuesto director ejecutivo de *"a fictitious company"*, y al final bajó a su computadora de trabajo una "tarea" con código malicioso. El malware era nuevo y la protección de los equipos no lo detectó.
- **El nombre de la empresa sale de Bloomberg.** El aviso del FBI no menciona a Binance. SEAL, antes de que se conociera el nombre, había escrito que el relato de Binance coincidía con el patrón de estas empresas fachada.

```svg
<svg viewBox="0 0 680 344" role="img" aria-label="Cronología de CITA Lab y del robo a Binance en 2026. A más tardar a fines de julio, CITA Lab empieza a operar, según el FBI. En septiembre, un ingeniero de Binance recibe una oferta de una empresa ficticia y hace dos entrevistas, según Binance. El 29 de octubre, el robo a Binance, de más de 6.000 millones de dólares. En octubre cae la infraestructura de CITA Lab y el FBI avisa a las empresas con empleados comprometidos. El 3 de noviembre, Binance publica que la entrada fue una entrevista falsa. El 12 de noviembre, el Departamento de Justicia de Estados Unidos informa más de 2.700 millones de dólares congelados. El 17 de diciembre, el FBI hace pública la campaña de CITA Lab. El 18 de diciembre, Bloomberg informa que CITA Lab fue la empresa que engañó al ingeniero de Binance. La marca roja señala el 17 de diciembre.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">CITA Lab y el robo a Binance: cinco meses hasta el aviso público</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Fechas de 2026. El rojo marca el día en que el FBI lo hizo público.</text>
  <path d="M96 76 V286" class="ch-axis" stroke="currentColor" stroke-opacity="0.3" fill="none"/>
  <circle cx="96" cy="76" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>Fines de julio de 2026: CITA Lab ya opera como empresa fachada, según el FBI</title></circle>
  <text x="80" y="80" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">jul</text>
  <text x="112" y="80" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">CITA Lab empieza a operar, a más tardar a fines de julio</text>
  <circle cx="96" cy="106" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>Septiembre de 2026: un ingeniero de Binance es contactado por una empresa ficticia, según Binance</title></circle>
  <text x="80" y="110" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">sep</text>
  <text x="112" y="110" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Un ingeniero de Binance recibe una oferta y hace dos entrevistas</text>
  <circle cx="96" cy="136" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>29 de octubre de 2026: robo a Binance, atribuido por el FBI a TraderTraitor</title></circle>
  <text x="80" y="140" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">29 oct</text>
  <text x="112" y="140" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Robo a Binance: más de 6.000 millones de dólares</text>
  <circle cx="96" cy="166" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>Octubre de 2026: la infraestructura de CITA Lab sale de línea y el FBI avisa a las empresas con empleados comprometidos</title></circle>
  <text x="80" y="170" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">oct</text>
  <text x="112" y="170" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Cae la infraestructura de CITA Lab; el FBI avisa a las víctimas</text>
  <circle cx="96" cy="196" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>3 de noviembre de 2026: informe inicial de Binance</title></circle>
  <text x="80" y="200" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">3 nov</text>
  <text x="112" y="200" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Binance publica que la entrada fue una entrevista falsa</text>
  <circle cx="96" cy="226" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>12 de noviembre de 2026: el Departamento de Justicia informa más de 2.700 millones de dólares congelados</title></circle>
  <text x="80" y="230" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">12 nov</text>
  <text x="112" y="230" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Justicia de EE.UU.: más de 2.700 millones congelados</text>
  <circle cx="96" cy="256" r="6.5" class="ch-dot-hi ch-mark" fill="#e23a3a"><title>17 de diciembre de 2026: el FBI publica el aviso sobre CITA Lab</title></circle>
  <text x="80" y="260" class="ch-strong" font-size="10.5" text-anchor="end" font-weight="600" fill="currentColor">17 dic</text>
  <text x="112" y="260" class="ch-strong" font-size="10.5" font-weight="600" fill="currentColor">El FBI hace pública la campaña de CITA Lab</text>
  <circle cx="96" cy="286" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>18 de diciembre de 2026: Bloomberg vincula a CITA Lab con el robo a Binance</title></circle>
  <text x="80" y="290" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">18 dic</text>
  <text x="112" y="290" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Bloomberg: CITA Lab fue la que engañó al ingeniero de Binance</text>
  <text x="20" y="332" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: FBI, Binance, Departamento de Justicia de EE.UU. y Bloomberg.</text>
</svg>
```

Binance no fue un caso aislado. [Chainalysis](https://www.chainalysis.com/blog/binance-hack-dprk-employment-fraud/) atribuye a esquemas de entrevistas falsas de Corea del Norte más de 14,3 millones de dólares en pérdidas en los últimos 18 meses, en decenas de casos más chicos que, según su análisis, sirvieron para afinar el método. Y el mismo anzuelo apareció en noviembre en [el hackeo a 1Password](/noticia/hackeo-1password-entrevista-trabajo-falsa-github-24-minutos), donde un desarrollador corrió en su computadora personal una prueba de código para un puesto en una fintech europea. 1Password no atribuye ese ataque a ningún grupo.

## ¿Cómo distingo una entrevista de trabajo falsa como las de CITA Lab?

El FBI da señales concretas. Una oferta que no pediste, de una empresa cripto, blockchain o de inversión, ya amerita sospecha. Antes de avanzar:

1. **Buscá evidencia independiente de que la empresa existe**: registros comerciales, prensa del sector, publicaciones serias. Una empresa que solo existe en su propio sitio y en sus ofertas no alcanza.
2. **Mirá la antigüedad del dominio** con una consulta WHOIS. Un dominio recién registrado, un sitio con poco contenido y redes casi vacías son señales de una empresa armada. Según The Hacker News, CITA Lab decía en su página de Medium haberse fundado en Singapur en abril de 2026.
3. **Contactá a la empresa por un canal que consigas vos**, no con los datos que te dio el reclutador.
4. **Preguntá a colegas del sector** si alguien la conoce.

SEAL agrega una advertencia que conviene tener presente: el reclutador puede ser torpe y el ataque que sigue, muy sofisticado. Juzgar el riesgo por la calidad del primer mensaje lleva a subestimarlo.

## ¿Cómo hago una prueba técnica sin que Git ejecute malware con un git status?

En una máquina descartable, una virtual o una prestada para eso, sin sesiones abiertas hacia el trabajo, sin credenciales guardadas y sin billeteras. El FBI lo dice sin matices: no bajar, clonar ni bifurcar repositorios de fuentes no verificadas en equipos de la empresa ni personales, y si hace falta, usar *"a contained environment"*.

Hay un detalle técnico nuevo que vale conocer. Desde septiembre, hace ya 3 meses, según [NTT Security](https://jp.security.ntt/insights_resources/tech_blog/waterplum_git_clean_en/), otra campaña de entrevistas falsas, que SEAL atribuye con confianza moderada al grupo norcoreano Contagious Interview, manda la prueba como un ZIP que trae la carpeta `.git` ya preparada. Esa carpeta configura un filtro de Git que ejecuta un script cada vez que Git lee los archivos, así que **un simple `git status` o `git diff` alcanza para infectar el equipo**, sin instalar dependencias ni compilar nada. SEAL explica que un `git clone` normal no copia esa configuración: el truco necesita que el repositorio llegue empaquetado.

La defensa es simple. Si una prueba llega como archivo comprimido con una carpeta `.git` adentro, borrala y hacé `git init` vos, o pedí un enlace para clonar. Si querés mirar antes, revisá `.git/config` y `.git/info/attributes`: una sección `[filter "..."]` no tiene nada que hacer en una prueba técnica.

## ¿Qué hago si corrí una prueba de código de CITA Lab o de otra empresa dudosa?

1. **Avisá hoy al equipo de seguridad de tu empresa**, si el equipo toca algo del trabajo. El FBI pide exactamente eso, y que el aviso llegue rápido.
2. **Desde otro equipo limpio, cambiá las credenciales** que usaste en ese equipo: correo, GitHub, nube, SSH y el [gestor de contraseñas](/productos/gestion-contrasenas). Revocá los tokens y cerrá las sesiones abiertas: un token copiado sirve sin la contraseña, como explicamos en [cómo funciona el robo de sesión que saltea el MFA](/guia/como-funciona-el-robo-de-sesion-que-saltea-el-mfa).
3. **Mové los fondos de cualquier billetera** que haya estado en ese equipo a una nueva, creada en otro dispositivo.
4. **Reinstalá el equipo.** Con malware nuevo, que el antivirus no lo vea no prueba nada; en Binance, no lo detectó.
5. **Denuncialo.** El FBI recibe denuncias en [ic3.gov](https://www.ic3.gov/), con los perfiles, teléfonos y sitios del falso reclutador.

## ¿Qué pide el FBI a las empresas contra las entrevistas falsas de Corea del Norte?

La conclusión de SEAL es incómoda y útil: las empresas tienen que asumir que algún ingeniero va a caer. El FBI recomienda:

- **Una regla escrita** que prohíba bajar y correr código de procesos de selección externos en equipos de la empresa y en los personales que se usen para trabajar.
- **EDR en todos los equipos que entran a la red**, incluidos los personales si están permitidos. El criterio para elegir está en [EDR o antivirus](/guia/edr-o-antivirus-cuando-se-justifica-pyme) y las opciones, en [antivirus y EDR](/productos/antivirus-y-edr).
- **Capacitación** sobre este anzuelo y un canal claro para reportar contactos sospechosos.

A eso, SEAL suma quitar los permisos de administrador local permanentes y el acceso humano directo a producción, y vigilar la ventana entre la infección y el ataque: en Binance pasaron semanas. Y 1Password mostró otro hueco: una computadora personal que podía abrir sesión en una de trabajo. La misma familia de engaños usa reuniones falsas de Zoom y Teams, como contamos con [FaceStealer](/noticia/facestealer-fbi-zoom-teams-falsos-corea-del-norte).

Ni el FBI ni las firmas que siguen estas campañas publicaron datos de víctimas en América Latina. Pero el anzuelo viaja por LinkedIn y por portales de empleo globales, y le llega igual a cualquier ingeniero con un perfil público, esté donde esté.

## Preguntas frecuentes sobre CITA Lab y las entrevistas falsas de Corea del Norte

### ¿Qué es CITA Lab?

Una empresa fachada que, según el FBI, operaba el grupo norcoreano TraderTraitor desde fines de julio de 2026 como mínimo. Se presentaba como proveedora de infraestructura blockchain, publicaba ofertas de trabajo y les pedía a los candidatos clonar un repositorio con malware como parte de una prueba técnica. Su infraestructura cayó en octubre.

### ¿Cuáles son los dominios de CITA Lab?

El FBI publicó cuatro: citalab.com, git.citalab.com, citalab.net y git.citalab.net. Si aparecen en los registros de navegación o de DNS de un equipo de la empresa, conviene tratarlo como un posible compromiso.

### ¿CITA Lab hackeó a Binance?

Bloomberg informó que fue la empresa que engañó al ingeniero de Binance. El FBI no nombra a Binance en su aviso, y Binance tampoco lo confirmó. Lo que sí es oficial es que el Departamento de Justicia de Estados Unidos atribuye el robo a TraderTraitor, el mismo grupo que según el FBI operaba CITA Lab.

### ¿Un git status puede infectar mi computadora?

Sí, si el repositorio llegó empaquetado con una carpeta .git preparada por el atacante. Esa carpeta puede definir un filtro que ejecuta un script cuando Git lee los archivos. Con un git clone normal desde un servidor, esa configuración no viaja. Ante la duda, borrá la carpeta .git y hacé git init.

### ¿A quién apuntaba CITA Lab?

A empleados de DevOps de empresas de blockchain y criptomonedas, según el FBI. SEAL agrega que TraderTraitor elige perfiles de backend, nube y DevOps cuyo acceso pueda llevar a infraestructura valiosa. El método, en cambio, sirve contra cualquier empresa con ingenieros.
