---
title: "Hackeo a 1Password: una entrevista de trabajo falsa y 24 minutos de código malicioso en producción"
subtitle: 1Password publicó cómo entró el atacante. Un falso reclutador le pasó una prueba de código a un desarrollador, el atacante saltó a su computadora de trabajo, se llevó un token de GitHub y etiquetó como versión un código que nadie revisó. Las bóvedas siguen a salvo. La lección es para cualquier empresa que despliega software.
excerpt: El hackeo a 1Password empezó con una entrevista de trabajo falsa y terminó con código sin revisar en producción. Qué falló, qué cambió y qué revisar en tu GitHub.
type: news
section: mundo
status: published
category: gestion-contrasenas
author: ian-poletti-lucero
published: 2026-12-20
updated: 2026-12-20
products: [1password-business]
meta_title: "Hackeo a 1Password: cómo entró el atacante"
meta_description: "El hackeo a 1Password empezó con una entrevista de trabajo falsa y terminó con código sin revisar en producción. Qué falló y qué revisar en tu GitHub."
---

**1Password** cerró su investigación del hackeo de noviembre y publicó el 17 de diciembre, 28 días después del ataque, dos informes: un [análisis técnico](https://1password.com/blog/security-incident-technical-analysis-nov-2026) con la cronología al segundo y los indicadores, y un [informe de causa raíz](https://1password.com/blog/security-incident-root-cause-remediation-nov-2026) con lo que cambió. La respuesta a la pregunta que había quedado abierta en [nuestra nota de noviembre](/noticia/1password-hackeo-github-datos-cuentas-no-bovedas), cómo se comprometió la cuenta de GitHub del empleado, empieza en LinkedIn.

A principios de noviembre, un "reclutador" le ofreció a un desarrollador de 1Password un puesto de backend en *"a large European fintech company"*, con una prueba de código en vivo. El 14 de noviembre, el desarrollador bajó el repositorio de la prueba **en su computadora personal**, y con él, el código del atacante. Desde ahí, según la investigación, el atacante usó una conexión SSH ya abierta para saltar a la **computadora Linux de trabajo** del desarrollador, que tenía las herramientas de seguridad a medias, y se llevó su token de GitHub. El 19 de noviembre etiquetó como versión un código suyo que nadie había revisado, y el sistema de despliegue de 1Password lo puso en producción. Estuvo **24 minutos** ahí antes de que lo revirtieran.

La conclusión para los clientes no cambia: según 1Password, las bóvedas y las claves que las protegen no se tocaron, y los datos que se llevó no permiten entrar a una cuenta. Lo nuevo es el detalle del ataque, y ese detalle sirve a cualquier empresa que tenga desarrolladores y un sistema que despliega código solo.

| Si sos | Qué hacer |
|---|---|
| Cliente de 1Password en 1Password.com, la región de Estados Unidos | Nada en la cuenta, según la empresa. Desconfiá de correos de invitación o recuperación que no pediste |
| Cliente en 1Password.ca, 1Password.eu u otra región | Tus datos no estaban en la base afectada |
| Una empresa que despliega software desde GitHub | Revisar quién puede crear etiquetas de versión y qué secretos ven las ramas sin revisar |

## ¿Cómo empezó el hackeo a 1Password?

Con una oferta de trabajo. No es un anzuelo nuevo: es el que describe desde 2022 [el aviso AA22-108A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa22-108a) del FBI, CISA y el Tesoro de Estados Unidos, con mensajes a desarrolladores y administradores de empresas cripto que imitan una búsqueda laboral para que instalen una aplicación con troyano. Lo vimos en [el hackeo a Binance](/noticia/hackeo-binance-6300-millones-tradertraitor-devops), que entró por la notebook de un ingeniero DevOps. 1Password no atribuye el ataque a ningún grupo.

```svg
<svg viewBox="0 0 680 250" role="img" aria-label="Cómo entró el atacante a 1Password, según el análisis técnico que la empresa publicó el 17 de diciembre de 2026. Uno: el 14 de noviembre, un falso reclutador le da a un desarrollador una prueba de código para una entrevista, y el desarrollador la corre en su computadora personal. Dos: desde ahí, el atacante salta por una conexión SSH ya abierta a la computadora Linux de trabajo del desarrollador, que no tenía todas las herramientas de seguridad. Tres: se lleva el token de GitHub de ese desarrollador y lo usa el 17 de noviembre desde su propia infraestructura. Cuatro: el 19 de noviembre etiqueta como versión un código suyo que nadie revisó, y el sistema de despliegue lo pone en producción. Cinco: ese código queda 24 minutos en producción y exporta filas de dos tablas de la base de usuarios, que el atacante baja por la red de distribución de contenidos. La marca roja señala el paso cuatro, la versión sin revisión.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Hackeo a 1Password: de una entrevista falsa a producción</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según el análisis técnico de 1Password. El rojo marca el control que no estaba.</text>
  <rect x="16" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 1: Entrevista falsa, 14 nov: prueba de código en casa</title></rect>
  <text x="74" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Entrevista falsa</text>
  <text x="74" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">14 nov: prueba de</text>
  <text x="74" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">código en casa</text>
  <path d="M134 101 H144 M139 96 L144 101 L139 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="146" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 2: Salto por SSH, a la Linux de trabajo, con defensas a medias</title></rect>
  <text x="204" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Salto por SSH</text>
  <text x="204" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">a la Linux de trabajo,</text>
  <text x="204" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">con defensas a medias</text>
  <path d="M264 101 H274 M269 96 L274 101 L269 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="276" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 3: Token de GitHub, usado el 17 nov desde otra red</title></rect>
  <text x="334" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Token de GitHub</text>
  <text x="334" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">usado el 17 nov</text>
  <text x="334" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">desde otra red</text>
  <path d="M394 101 H404 M399 96 L404 101 L399 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="406" y="64" width="116" height="74" rx="6" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Paso 4: Release sin revisar, 19 nov: etiqueta propia, desplegada</title></rect>
  <text x="464" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Release sin revisar</text>
  <text x="464" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">19 nov: etiqueta</text>
  <text x="464" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">propia, desplegada</text>
  <path d="M524 101 H534 M529 96 L534 101 L529 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="536" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 5: 24 minutos, en producción: filas de 2 tablas</title></rect>
  <text x="594" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">24 minutos</text>
  <text x="594" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">en producción:</text>
  <text x="594" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">filas de 2 tablas</text>
  <text x="20" y="170" class="ch-strong" font-size="11" font-weight="600" fill="currentColor">Para unir código hacía falta la revisión de otra persona. Para desplegarlo, no.</text>
  <text x="20" y="192" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">El sistema de despliegue daba por hecho que toda etiqueta de versión apuntaba a código</text>
  <text x="20" y="210" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">revisado. El atacante leyó las reglas de cada repositorio y encontró dónde no era así.</text>
  <text x="20" y="238" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: análisis técnico del incidente publicado por 1Password el 17 de diciembre de 2026.</text>
</svg>
```

El salto del paso dos es el que más incomoda, porque nada de lo que pasó en la computadora personal tendría que haber llegado al trabajo. 1Password reconoce tres huecos. Sus controles no impedían que otro equipo abriera una sesión remota en una computadora de trabajo, aunque la política lo prohibía. La Linux del desarrollador no corría todas las herramientas de seguridad, pero podía entrar igual a los recursos de la empresa. Y el token de GitHub servía solo: una vez copiado, funcionaba desde cualquier red, sin el equipo original ni otro inicio de sesión. Es el mismo problema de fondo que explicamos en [cómo funciona el robo de sesión que saltea el MFA](/guia/como-funciona-el-robo-de-sesion-que-saltea-el-mfa).

Entre la prueba de código y el primer uso del token pasaron 3 días. El desarrollador usó el token por última vez el 16 de noviembre, y el atacante lo usó por primera vez el 17, a las 20:35 UTC, desde la dirección `45.155.39.82`, de un proveedor de hosting británico. En menos de 9 minutos ya estaba clonando repositorios privados. Después hizo una pausa de unos 2 días.

## ¿Qué hizo el atacante dentro del GitHub de 1Password?

Primero miró, y lo hizo con cuidado. El 19 de noviembre probó una clave de AWS que encontró escrita en uno de los repositorios. Tenía permisos mínimos, y la herramienta de 1Password que busca secretos en el código ya la había detectado, pero nadie la había rotado. Después leyó los nombres de los secretos de cada repositorio y sus **reglas de protección**, para saber qué ramas y etiquetas estaban protegidas y no chocar con ellas. 1Password lo describe como evasión deliberada: así evitaba dejar intentos fallidos en los registros.

Con esa lista armó dos jugadas en paralelo:

- **Sacar secretos.** Creó ramas nuevas, que no estaban protegidas porque la protección cubría solo la principal y las de versión, y en ellas reescribió los flujos de integración continua para que imprimieran los secretos en el registro, codificados. El enmascarado de GitHub no reconoce un secreto codificado. Así obtuvo tres claves privadas de aplicaciones de GitHub con permiso de escritura, que usó después, cuando 1Password le revocó el token.
- **Desplegar su código.** En el repositorio de un servicio interno subió un cambio propio y le puso una etiqueta con el formato de las versiones, `release/2026.11.19.dump-git`. El sistema de despliegue la tomó como una versión aprobada, la compiló y la puso en producción.

```svg
<svg viewBox="0 0 680 374" role="img" aria-label="Cronología del 19 de noviembre de 2026 en el hackeo a 1Password, en hora UTC, según la empresa. 12:31: el atacante empieza a revisar los secretos y los flujos de los repositorios. 13:27: lee los nombres de los secretos y las reglas de protección. 13:40: reescribe un flujo para imprimir los secretos y sube su primera versión maliciosa. 13:43: la versión falla y sube un arreglo 30 segundos después. 13:46: su código queda en producción y empieza a exportar datos. 13:53: primeras descargas por la red de distribución de contenidos. 14:11: 1Password revierte el servicio y suspende los despliegues, 24 minutos después; 4 de esos minutos fueron de propagación por la red de distribución. 15:41: el atacante intenta reactivar una aplicación de GitHub 11 veces en 2 minutos. 26 de noviembre: último rastro del atacante, con el agente de IA OpenCode. La marca roja señala las 13:46, cuando el código malicioso queda en producción.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Hackeo a 1Password: el 19 de noviembre, en hora UTC</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">El rojo marca el momento en que el código del atacante queda en producción.</text>
  <path d="M96 76 V316" class="ch-axis" stroke="currentColor" stroke-opacity="0.3" fill="none"/>
  <circle cx="96" cy="76" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>19 de noviembre, 12:31:33 UTC: el atacante empieza a consultar entornos, secretos y flujos de los repositorios</title></circle>
  <text x="80" y="80" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">12:31</text>
  <text x="112" y="80" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Empieza a revisar secretos y flujos de los repositorios</text>
  <circle cx="96" cy="106" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>19 de noviembre, 13:27:06 a 13:31:05 UTC: lee los nombres de los secretos y las reglas de los repositorios</title></circle>
  <text x="80" y="110" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">13:27</text>
  <text x="112" y="110" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Lee los nombres de los secretos y las reglas de protección</text>
  <circle cx="96" cy="136" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>19 de noviembre, 13:40:28 y 13:40:41 UTC: primer flujo reescrito para sacar secretos y primera release maliciosa</title></circle>
  <text x="80" y="140" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">13:40</text>
  <text x="112" y="140" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Reescribe un flujo para imprimir los secretos y sube su release</text>
  <circle cx="96" cy="166" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>19 de noviembre, 13:43:02 a 13:43:47 UTC: la primera release falla y el atacante sube un arreglo</title></circle>
  <text x="80" y="170" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">13:43</text>
  <text x="112" y="170" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">La release falla; sube un arreglo 30 segundos después</text>
  <circle cx="96" cy="196" r="6.5" class="ch-dot-hi ch-mark" fill="#e23a3a"><title>19 de noviembre, 13:46:49 UTC: el código del atacante queda en producción; un segundo después escribe los primeros archivos</title></circle>
  <text x="80" y="200" class="ch-strong" font-size="10.5" text-anchor="end" font-weight="600" fill="currentColor">13:46</text>
  <text x="112" y="200" class="ch-strong" font-size="10.5" font-weight="600" fill="currentColor">Su código queda en producción y empieza a exportar datos</text>
  <circle cx="96" cy="226" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>19 de noviembre, 13:53 UTC: primeras descargas de los archivos exportados por la red de distribución de contenidos</title></circle>
  <text x="80" y="230" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">13:53</text>
  <text x="112" y="230" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Primeras descargas de los archivos por la CDN</text>
  <circle cx="96" cy="256" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>19 de noviembre, 14:11 UTC: 1Password revierte el servicio, 24 minutos después de que el código malicioso quedara en producción</title></circle>
  <text x="80" y="260" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">14:11</text>
  <text x="112" y="260" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">1Password revierte el servicio y suspende los despliegues</text>
  <circle cx="96" cy="286" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>19 de noviembre, 15:41:44 a 15:43:33 UTC: el atacante intenta reactivar una aplicación de GitHub suspendida 11 veces</title></circle>
  <text x="80" y="290" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">15:41</text>
  <text x="112" y="290" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Intenta reactivar una aplicación de GitHub 11 veces en 2 minutos</text>
  <circle cx="96" cy="316" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>26 de noviembre, 13:58:41 UTC: último rastro del atacante, con el identificador OpenCode-User/1.0</title></circle>
  <text x="80" y="320" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">26 nov</text>
  <text x="112" y="320" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Último rastro del atacante, con el agente de IA OpenCode</text>
  <text x="20" y="362" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: cronología del análisis técnico de 1Password, 17 de diciembre de 2026.</text>
</svg>
```

El código agregaba una exportación de la base de datos y tomaba una ruta existente de la API para entregarla. Corría dentro del servicio, con sus propias credenciales: el atacante nunca se conectó a la base. Hizo un `SELECT *` sobre dos tablas, escribió los resultados en archivos dentro del almacenamiento de adjuntos de los clientes y los bajó por la red de distribución de contenidos, con enlaces firmados por el propio servicio. En 21 minutos subió cinco versiones, tres de ellas desplegadas, y corrigió cada falla en segundos. 1Password revirtió el servicio a las 14:11 UTC; de los 24 minutos, 4 fueron de propagación por la red de distribución.

## ¿Por qué la revisión de código de 1Password no frenó el despliegue?

Porque revisaba el lugar equivocado. Para unir un cambio a la rama principal hacía falta la aprobación de otra persona, y eso funcionó. Pero el despliegue no dependía de la unión: dependía de la etiqueta. El sistema daba por hecho que una etiqueta de versión solo podía apuntar a código revisado, y en algunos repositorios cualquiera con permiso de escritura podía crearla sobre cualquier cambio.

El informe explica de dónde salió el hueco. 1Password terminó a mediados de 2026 la migración desde un GitLab propio a GitHub. Las reglas de revisión se aplicaban a toda la organización, pero las de etiquetas y versiones se configuraban repositorio por repositorio, porque cada equipo desplegaba distinto, y quedaron desparejas. El atacante leyó esas reglas antes de actuar y fue directo a los repositorios donde faltaban.

```svg
<svg viewBox="0 0 680 366" role="img" aria-label="Los controles de 1Password antes del hackeo y después, según su informe de causa raíz. Antes: desde una computadora personal se podía abrir una sesión remota en una de trabajo; una computadora Linux entraba a recursos de la empresa sin todas las herramientas de seguridad; cualquiera con permiso de escritura podía crear una etiqueta de versión, y el despliegue confiaba en ella; y los secretos del repositorio llegaban a los flujos de cualquier rama, incluso una sin revisar. Después: un control técnico bloquea las sesiones remotas entrantes; las Linux sin todas las herramientas no entran a recursos sensibles y la empresa deja de usarlas; solo la automatización aprobada crea etiquetas de versión, sobre código ya revisado; y las credenciales de publicación se emiten por tarea, solo para código revisado y un único repositorio. La marca roja señala la situación de antes.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Hackeo a 1Password: los controles antes y después</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según el informe de causa raíz. El rojo marca los huecos que usó el atacante.</text>
  <rect x="16" y="58" width="648" height="124" rx="8" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Antes del 19 de noviembre: Desde una computadora personal se podía abrir una sesión en una de trabajo. Una Linux de trabajo entraba a recursos internos sin todas las defensas. Con permiso de escritura se creaba una etiqueta de versión, y el despliegue confiaba en ella. Los secretos del repositorio llegaban a flujos de cualquier rama, revisada o no.</title></rect>
  <text x="32" y="82" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Antes del 19 de noviembre</text>
  <text x="32" y="104" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Desde una computadora personal se podía abrir una sesión en una de trabajo.</text>
  <text x="32" y="123" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Una Linux de trabajo entraba a recursos internos sin todas las defensas.</text>
  <text x="32" y="142" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Con permiso de escritura se creaba una etiqueta de versión, y el despliegue confiaba en ella.</text>
  <text x="32" y="161" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Los secretos del repositorio llegaban a flujos de cualquier rama, revisada o no.</text>
  <text x="340" y="200" class="ch-label" font-size="14" text-anchor="middle" fill="currentColor" opacity="0.8">↓</text>
  <rect x="16" y="210" width="648" height="124" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Después: Un control técnico bloquea las sesiones remotas entrantes a equipos de trabajo. Las Linux sin todas las defensas no entran a lo sensible, y la empresa deja de usarlas. Solo la automatización aprobada crea etiquetas de versión, y sobre código ya revisado. Las credenciales de publicación se emiten por tarea, para código revisado y un repositorio.</title></rect>
  <text x="32" y="234" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Después</text>
  <text x="32" y="256" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Un control técnico bloquea las sesiones remotas entrantes a equipos de trabajo.</text>
  <text x="32" y="275" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Las Linux sin todas las defensas no entran a lo sensible, y la empresa deja de usarlas.</text>
  <text x="32" y="294" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Solo la automatización aprobada crea etiquetas de versión, y sobre código ya revisado.</text>
  <text x="32" y="313" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Las credenciales de publicación se emiten por tarea, para código revisado y un repositorio.</text>
  <text x="20" y="356" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: informe de causa raíz y remediación de 1Password, 17 de diciembre de 2026.</text>
</svg>
```

Hubo controles que sí funcionaron, y vale anotarlos. El token de una cuenta automática que robó no le abrió ningún repositorio; 1Password había retirado a principios de 2026 los tokens personales clásicos de GitHub. Cada servicio corre aislado en Kubernetes, y cuando el atacante intentó desplegar en el espacio de otro, el cambio se rechazó. Y muchos flujos no guardan secretos en GitHub, sino que los piden en el momento a bóvedas de 1Password con alcance limitado, lo que permitió saber exactamente qué tratar como expuesto.

## ¿Qué datos de 1Password se llevaron y qué no?

Filas de dos tablas de la región de Estados Unidos. De la tabla de usuarios, no todas las filas: nombres, correos, idioma, identificadores, permisos, preferencias, claves públicas, los parámetros y el verificador del protocolo SRP, el formato y el identificador no secretos del inicio de la Secret Key, y los tokens de algunos correos de invitación y recuperación. De la tabla de referencias de archivos, qué archivo va con qué elemento, sin nombres ni contenido. Se llevó además código fuente de repositorios privados.

El informe precisa un dato del aviso de noviembre: la fecha del último inicio de sesión dejó de registrarse en esa tabla a principios de 2023, hace casi 4 años, así que lo que se llevó es viejo. Y aclara por qué el verificador SRP no alcanza para entrar: hace falta la contraseña de la cuenta y la Secret Key, que 1Password nunca recibe. Por precaución, la empresa pasó los códigos de confirmación de los correos de recuperación de 6 dígitos a 10 letras y números. No dijo cuántos usuarios fueron afectados, y dice que les avisó a todos.

## ¿El hackeo a 1Password lo hizo una IA?

1Password dice que varios rasgos sugieren *"AI-assisted"*: identificadores de navegador distintos y descriptivos para cada tarea, mensajes de commit largos y muy específicos, una velocidad de segundos para usar una credencial o corregir una falla, y rastros del agente de programación **OpenCode** en los intentos de inicio de sesión. También anota lo contrario a un operador sofisticado: trabajó casi siempre desde una sola dirección y repitió rutas y credenciales que ya no servían. El último rastro es del 26 de noviembre, 7 días después del despliegue. CrowdStrike sigue validando la investigación, y 1Password dice que actualizará el informe si algo cambia.

## ¿Qué hago si mi empresa usa 1Password después del informe?

1. **Nada en la cuenta, según 1Password.** La contraseña y la Secret Key no estaban en los datos robados.
2. **Avisá al equipo que no siga enlaces de invitación o recuperación que no pidió.** Que abra la aplicación o el sitio directamente. Con nombres y correos reales, el riesgo que queda es el phishing bien armado.
3. **Si querés comparar con otras opciones**, el análisis está en [la comparativa de 1Password, Bitwarden y Dashlane](/comparativa/comparativa-1password-vs-bitwarden-vs-dashlane). Este incidente no tocó las bóvedas, que es lo que la arquitectura de un gestor tiene que garantizar. La pieza que lo sostiene es la Secret Key, como contamos en la [reseña de 1Password Business](/resena/resena-1password-business-12-meses).

## ¿Qué reviso en el GitHub de mi empresa después del hackeo a 1Password?

Es la parte que sirve aunque no uses 1Password. La pregunta de fondo es si cada camino a producción comprueba que el código exacto que se despliega pasó por una revisión.

1. **¿Quién puede crear etiquetas de versión?** Reservá el patrón de versiones con una regla a nivel de organización, para que solo la automatización de despliegue pueda crearlas.
2. **¿El despliegue confía en la etiqueta o en la revisión?** Que solo publique código que esté en la rama principal, unido por una solicitud aprobada.
3. **¿Qué secretos ven las ramas sin revisar?** Si los secretos del repositorio llegan a cualquier rama, alguien con permiso de escritura puede reescribir un flujo y sacarlos. Pasalos a entornos protegidos, y mejor todavía, a credenciales de corta duración emitidas por tarea.
4. **¿Atendés las alertas de secretos en el código?** 1Password detectó la clave de AWS y no la rotó. Una alerta que nadie cierra es un secreto publicado.
5. **¿Los tokens personales clásicos siguen habilitados?** Bloquealos a nivel de organización. Fue uno de los controles que le cerró una puerta al atacante.
6. **¿Hay alertas por cambios en reglas, entornos y secretos?** Y por ramas nuevas que tocan la carpeta `.github/workflows`.
7. **¿Una computadora personal puede abrir sesión en una de trabajo?** Si la política lo prohíbe, que un control técnico lo impida.

Y una para cada desarrollador: **una prueba técnica de una entrevista se corre en una máquina descartable**, nunca en un equipo con sesiones abiertas hacia el trabajo. Lo mismo vale para las extensiones del editor, como mostró [el hackeo a GitHub por una extensión de VS Code](/noticia/github-hackeo-extension-vs-code-nx-console-4300-repositorios), y para los servidores de desarrollo abiertos a la red, como [el de Vite que se explotó este mes](/noticia/vite-cve-2026-140097-servidor-desarrollo-explotado). Si el equipo guarda credenciales en archivos o variables sueltas, el primer paso es un [gestor de contraseñas](/productos/gestion-contrasenas) con bóvedas por equipo.

## ¿Quién puede ignorar el hackeo a 1Password?

- **Quien no usa 1Password y no despliega software.** Para el resto, el informe es una lista de controles para revisar.
- **Los clientes de 1Password fuera de la región de Estados Unidos**, en lo que hace a sus datos: según la empresa, las otras regiones corren en infraestructura separada.

## Preguntas frecuentes sobre cómo hackearon a 1Password

### ¿Cómo hackearon a 1Password?

Un falso reclutador le dio a un desarrollador una prueba de código con código malicioso. El desarrollador la corrió en su computadora personal, el atacante saltó a su computadora de trabajo por una conexión SSH y se llevó su token de GitHub. Con él etiquetó como versión un código sin revisar, que el sistema de despliegue puso en producción el 19 de noviembre durante 24 minutos.

### ¿Se llevaron las contraseñas guardadas en 1Password?

No, según la empresa. Las bóvedas se cifran con una clave que sale de la contraseña de la cuenta y de la Secret Key, y 1Password no tiene ninguna de las dos. Revisó los registros de acceso, la actividad del atacante y su código, y concluyó que las bóvedas no salieron.

### ¿Tengo que cambiar mi contraseña de 1Password?

1Password dice que no hace falta cambiar nada. Lo que sí conviene es desconfiar de correos de invitación o recuperación que no pediste y entrar siempre desde la aplicación o el sitio oficial.

### ¿Quién está detrás del hackeo a 1Password?

No está identificado, y 1Password no lo atribuye a ningún grupo. La empresa dice que varios rasgos sugieren que el atacante usó IA, entre ellos rastros del agente de programación OpenCode.

### ¿Cuántos clientes de 1Password fueron afectados?

1Password no lo dijo. Sabemos que los datos son de la región de Estados Unidos, 1Password.com, que no se llevó todas las filas de la tabla de usuarios y que la empresa avisó a todos los clientes cuyos datos estaban incluidos.
