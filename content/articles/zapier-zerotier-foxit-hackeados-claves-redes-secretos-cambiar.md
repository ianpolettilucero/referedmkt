---
title: "Zapier, ZeroTier y Foxit hackeados: qué claves, redes y secretos hay que cambiar"
subtitle: Tres proveedores que guardan credenciales de sus clientes informaron intrusiones entre el 24 y el 31 de diciembre. En Zapier quedaron expuestas las claves pegadas dentro de los Zaps; en ZeroTier, quizá las claves de los controladores de red; en Foxit, los secretos de la integración con Microsoft Entra ID, que el 31 de diciembre se usaron en 100 tenants.
excerpt: Zapier, ZeroTier y Foxit informaron intrusiones que tocan credenciales de sus clientes. Qué claves rotar, qué redes recrear y qué secretos de Entra ID borrar.
type: news
section: mundo
status: published
category: mfa-y-autenticacion
author: ian-poletti-lucero
published: 2027-01-01
updated: 2027-01-01
products: []
meta_title: "Zapier, ZeroTier y Foxit hackeados: qué cambiar"
meta_description: "Zapier, ZeroTier y Foxit informaron intrusiones que tocan credenciales de sus clientes. Qué claves rotar, qué redes recrear y qué secretos de Entra ID borrar."
---

Entre el 24 y el 31 de diciembre, tres proveedores de software informaron intrusiones. En los tres casos, lo que queda en riesgo es una credencial que el cliente le confió al proveedor, y en los tres el aviso termina con una tarea para el cliente:

- **Zapier**, la plataforma de automatización, dice que un tercero consultó datos de clientes y la configuración de sus Zaps entre el 30 de marzo y el 27 de julio. Cualquier clave de API o contraseña pegada directamente en un paso hay que darla por expuesta.
- **ZeroTier**, que arma redes privadas virtuales entre equipos, dice que del 18 al 22 de diciembre el atacante pudo acceder a las claves de los controladores que aloja, con las que se pueden sumar equipos a una red ajena. Pide recrear las redes.
- **Foxit**, el fabricante del editor de PDF, dice que una falla en su consola de administración expuso credenciales de integraciones de clientes. La empresa de seguridad Huntress vio cómo el 31 de diciembre esas credenciales se usaban para entrar a 100 tenants de Microsoft 365.

| Si usás | Qué hacer |
|---|---|
| Zapier, con claves o contraseñas pegadas en pasos de Webhooks, Code by Zapier o URLs | Rotarlas en el servicio que las emitió, también las de Zaps pausados o borrados, y pasarlas a App Connections |
| Zapier solo con App Connections | Nada por las credenciales; activar la verificación en dos pasos |
| ZeroTier con controladores alojados por ZeroTier | Crear redes nuevas, migrar los equipos y volver a configurar el MFA |
| ZeroTier con controlador propio | Nada: ZeroTier dice que esas redes no están afectadas |
| Foxit Admin Console con sincronización de Microsoft Entra ID | Borrar el secreto de la app de Foxit, no crear otro hasta que Foxit avise y revisar los registros |

## ¿Qué pasó en el hackeo a Zapier?

Según [el boletín de Zapier del 31 de diciembre](https://help.zapier.com/hc/en-us/articles/51564498263181-Security-Bulletin-December-31-2026-Unauthorized-access-to-internal-analytics-tool), un tercero usó la cuenta de un empleado para entrar a Looker, la herramienta interna de analítica, y con los permisos que ya tenía esa cuenta consultó registros de clientes y datos de configuración de los Zaps **entre el 30 de marzo y el 27 de julio de 2026**. El aviso llegó **157 días** después de que terminara ese acceso, y no dice cómo tomaron la cuenta ni cuándo lo detectaron.

Lo que importa es dónde guardaba cada cliente sus credenciales. Zapier tiene un almacén cifrado, las App Connections, y no encontró evidencia de que esas credenciales se vieran afectadas. Pero muchos usuarios pegan una clave de API o un token directamente en un paso de Webhooks, de Code by Zapier o en una URL, y así queda guardada como parte de la configuración del Zap, que es justo lo que se consultó. Para esos casos, Zapier es claro: *"you should treat any credentials entered directly into Zap steps as exposed"*.

La investigación también encontró consultas sobre nombres de clientes, correos, contraseñas en forma de hash y parte del contenido de los tickets de soporte. Zapier dice que todavía está midiendo ese alcance y que no tiene evidencia de que el atacante entrara a las cuentas de los clientes ni de que viera los datos que pasan por los Zaps.

```svg
<svg viewBox="0 0 680 264" role="img" aria-label="Cuándo fueron los accesos a Zapier, Foxit y ZeroTier en 2026 y cuándo avisaron. Zapier: un tercero consultó datos de clientes en su herramienta de analítica del 30 de marzo al 27 de julio, y el aviso llegó el 31 de diciembre, 157 días después de que terminara el acceso. Foxit: la primera actividad vinculada al incidente es del 24 de noviembre, detectó actividad inusual el 29 de diciembre y el 31 bloqueó al atacante y empezó a avisar, 37 días después de la primera señal. ZeroTier: el acceso fue del 18 al 22 de diciembre, lo detectó el 21 y avisó el 24. La marca roja señala los 157 días de Zapier.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Zapier, Foxit y ZeroTier: cuándo entraron y cuándo avisaron</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Año 2026. El rojo marca el tiempo entre el final del acceso a Zapier y su aviso.</text>
  <path d="M236 76 V206" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="236" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">mar</text>
  <path d="M312.9 76 V206" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="312.9" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">may</text>
  <path d="M389.9 76 V206" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="389.9" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">jul</text>
  <path d="M468.1 76 V206" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="468.1" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">sep</text>
  <path d="M545.1 76 V206" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="545.1" y="70" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">nov</text>
  <text x="226" y="99" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">Zapier: acceso a su analítico</text>
  <rect x="272.6" y="86" width="151.4" height="18" rx="4" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Zapier: del 30 de marzo al 27 de julio de 2026, un tercero usó la cuenta de un empleado para consultar datos de clientes en Looker</title></rect>
  <text x="226" y="129" class="ch-strong" font-size="10.5" text-anchor="end" font-weight="600" fill="currentColor">Zapier: hasta el aviso · 157 días</text>
  <rect x="424" y="116" width="198" height="18" rx="4" class="ch-bar-hi ch-mark" fill="#e23a3a"><title>Zapier: del 27 de julio al 31 de diciembre de 2026, 157 días entre el final del acceso y el aviso a los clientes</title></rect>
  <text x="226" y="159" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">Foxit: 1.ª señal al bloqueo · 37 días</text>
  <rect x="574.1" y="146" width="47.9" height="18" rx="4" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Foxit: del 24 de noviembre, primera actividad vinculada, al 31 de diciembre de 2026, cuando bloqueó las direcciones del atacante y empezó a avisar</title></rect>
  <text x="226" y="189" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">ZeroTier: acceso, del 18 al 22 dic</text>
  <rect x="604.3" y="176" width="6.3" height="18" rx="4" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>ZeroTier: acceso no autorizado del 18 al 22 de diciembre de 2026; lo detectó el 21 y avisó el 24</title></rect>
  <text x="20" y="230" class="ch-label" font-size="10" fill="currentColor" opacity="0.8">Avisos: ZeroTier, el 24 de diciembre; Zapier y Foxit, el 31.</text>
  <text x="20" y="254" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: avisos de seguridad de Zapier, Foxit y ZeroTier.</text>
</svg>
```

## ¿Qué hago si uso Zapier?

1. **Abrir [la herramienta de limpieza de credenciales](https://zapier.com/app/assets/connections/credential-cleanup)** que Zapier agregó dentro de la cuenta. Marca los pasos que pueden tener credenciales en texto plano y guía el reemplazo. Zapier advierte que un resultado limpio no prueba nada: puede pasar por alto una clave dentro de una URL o en un encabezado raro, y no revisa Zaps borrados ni versiones viejas.
2. **Rotar en el servicio que la emitió cada clave que alguna vez se pegó en un paso**, actualizar los Zaps que la usan y revocar la anterior. Pausar o borrar el Zap no alcanza: *"Configuration data from paused and deleted Zaps was included in the queried dataset"*.
3. **Pasar esas credenciales a App Connections**, y para pedidos a medida usar API by Zapier o una app privada en lugar de pegar la clave en un paso de Webhooks o de código.
4. **Revisar los registros de actividad de cada servicio cuya clave rotaste**, en busca de llamadas a la API que no reconozcas.
5. **Activar la verificación en dos pasos en Zapier** y, si la contraseña se repetía en otro lado, cambiarla. Zapier aclara que nunca pide contraseñas ni claves de API por correo, teléfono o chat.

```svg
<svg viewBox="0 0 680 316" role="img" aria-label="Qué credenciales de Zapier hay que tratar como expuestas, según su boletín del 31 de diciembre de 2026. Expuestas: las claves de API, tokens, encabezados de autorización o contraseñas pegados directamente en pasos de Webhooks, de Code by Zapier, incluida la utilidad StoreClient, o en direcciones web, también en Zaps pausados o borrados. Sin evidencia de exposición: las credenciales guardadas como App Connections, que incluyen las integraciones oficiales, API by Zapier y las apps privadas; los datos que procesan los Zaps al ejecutarse; y las cuentas de los clientes, a las que no hay evidencia de que el atacante entrara. La marca roja señala lo expuesto.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Zapier: qué credenciales tratar como expuestas y cuáles no</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según el boletín de Zapier del 31 de diciembre. El rojo marca lo que hay que rotar.</text>
  <rect x="16" y="58" width="648" height="105" rx="8" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Tratar como expuesto: rotar en el servicio que la emitió: Claves de API, tokens, encabezados de autorización o contraseñas pegados en un paso. En pasos de Webhooks, de Code by Zapier, incluido StoreClient, o dentro de una URL. También en Zaps pausados o borrados: esos datos estaban en lo que consultaron.</title></rect>
  <text x="32" y="82" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Tratar como expuesto: rotar en el servicio que la emitió</text>
  <text x="32" y="104" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Claves de API, tokens, encabezados de autorización o contraseñas pegados en un paso.</text>
  <text x="32" y="123" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">En pasos de Webhooks, de Code by Zapier, incluido StoreClient, o dentro de una URL.</text>
  <text x="32" y="142" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">También en Zaps pausados o borrados: esos datos estaban en lo que consultaron.</text>
  <rect x="16" y="177" width="648" height="105" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Sin evidencia de exposición, según Zapier: Las credenciales guardadas como App Connections: integraciones oficiales, API by Zapier, apps privadas. Los datos que procesan los Zaps cuando se ejecutan. Las cuentas de los clientes: no hay evidencia de que el atacante haya entrado a ellas.</title></rect>
  <text x="32" y="201" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Sin evidencia de exposición, según Zapier</text>
  <text x="32" y="223" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Las credenciales guardadas como App Connections: integraciones oficiales, API by Zapier, apps privadas.</text>
  <text x="32" y="242" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Los datos que procesan los Zaps cuando se ejecutan.</text>
  <text x="32" y="261" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Las cuentas de los clientes: no hay evidencia de que el atacante haya entrado a ellas.</text>
  <text x="20" y="306" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: boletín de seguridad de Zapier del 31 de diciembre de 2026.</text>
</svg>
```

## ¿Qué pasó en el hackeo a Foxit Admin Console?

Foxit publicó el 31 de diciembre [un aviso de seguridad](https://www.foxit.com/support/security-advisories/) sobre un ataque coordinado contra sus sistemas. Los atacantes usaron una falla de autorización entre clientes en **Foxit Admin Console**, el portal con el que las empresas administran las licencias, los usuarios y las actualizaciones de Foxit, y leyeron configuraciones y credenciales de las integraciones de los clientes. Foxit ya publicó un hotfix, pero aclara que no revoca las credenciales que ya se llevaron.

La cronología que da Foxit: la primera actividad vinculada es del **24 de noviembre**; detectó actividad inusual el 29 de diciembre a las 14:52, hora del Pacífico, y el 31 bloqueó las direcciones del atacante y empezó a avisar. Son **37 días** entre la primera señal y el bloqueo. Foxit no sabe todavía cuántos clientes están afectados, qué otros datos se vieron ni si hubo otras integraciones alcanzadas.

La credencial en juego es el secreto de la aplicación que cada empresa registra en Microsoft Entra ID para el inicio de sesión único y la sincronización de usuarios con Foxit. Quien tiene ese secreto puede iniciar sesión como la aplicación, sin usuario y sin verificación en dos pasos. Es el mismo mecanismo de [la campaña que entraba a Microsoft 365 como las apps del proveedor de IT](/noticia/entra-id-secretos-de-apps-robados-proveedores-it), de noviembre.

El mismo 31, Huntress [publicó lo que vio en los tenants que monitorea](https://www.reddit.com/r/msp/comments/1yy8a9h/psa_foxit_sso_directory_sync_compromise/): de 07:18 a 07:34 UTC, una sola dirección, la 149.88.98.71, inició sesión con secretos de apps de Foxit en **100 tenants distintos**, con 591 inicios de sesión en 16 minutos. Primero probó cada secreto; donde funcionaba, pidió tokens para Microsoft Graph, Azure Resource Manager, Key Vault, Storage, Cognitive Services, Machine Learning y Exchange Online. Huntress dedujo de esos datos que los secretos salieron de un solo lugar fuera de los clientes, lo que coincide con lo que después confirmó Foxit, y dice que más de una cuarta parte ya no funcionaba. La mayoría de esas apps solo lee el directorio, así que la exposición probable es la lista de usuarios y grupos. Si la app tiene más permisos, el problema es mayor.

```svg
<svg viewBox="0 0 680 410" role="img" aria-label="Cómo fue el ataque a Foxit Admin Console, en 5 pasos. Uno: una falla de autorización entre clientes en Foxit Admin Console, que Foxit ya corrigió con un hotfix que no revoca las credenciales. Dos: el atacante lee configuraciones y credenciales de las integraciones de los clientes, entre ellas los secretos de las apps de Foxit en Microsoft Entra ID. Tres: el 31 de diciembre, de 07:18 a 07:34 UTC, una sola dirección usa esos secretos en 100 tenants, con 591 inicios de sesión en 16 minutos, según Huntress. Cuatro: donde el secreto funciona, pide tokens para Microsoft Graph, Azure Resource Manager, Key Vault, Storage y Exchange Online, según Huntress. Cinco: se corta borrando el secreto y sin crear uno nuevo hasta que Foxit avise, y revisando permisos y registros. La marca roja señala el paso 3.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Foxit Admin Console: de la falla a los tenants de Microsoft 365</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Pasos 1, 2 y 5, según Foxit; 3 y 4, según Huntress. El rojo marca el uso de los secretos.</text>
  <rect x="16" y="60" width="648" height="50" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 1: Una falla de autorización entre clientes en Foxit Admin Console. Según Foxit, ya corregida con un hotfix que no revoca credenciales.</title></rect>
  <text x="40" y="90" class="ch-strong" font-size="15" text-anchor="middle" font-weight="650" fill="currentColor">1</text>
  <text x="64" y="81" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Una falla de autorización entre clientes en Foxit Admin Console</text>
  <text x="64" y="99" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Según Foxit, ya corregida con un hotfix que no revoca credenciales.</text>
  <path d="M340 112 V123" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <path d="M335 120 L340 125 L345 120" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <rect x="16" y="126" width="648" height="50" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 2: El atacante lee configuraciones y credenciales de integraciones. Entre ellas, los secretos de las apps de Foxit en Microsoft Entra ID.</title></rect>
  <text x="40" y="156" class="ch-strong" font-size="15" text-anchor="middle" font-weight="650" fill="currentColor">2</text>
  <text x="64" y="147" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">El atacante lee configuraciones y credenciales de integraciones</text>
  <text x="64" y="165" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Entre ellas, los secretos de las apps de Foxit en Microsoft Entra ID.</text>
  <path d="M340 178 V189" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <path d="M335 186 L340 191 L345 186" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <rect x="16" y="192" width="648" height="50" rx="8" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Paso 3: 31 dic, de 07:18 a 07:34 UTC: 591 inicios de sesión en 100 tenants. Una sola dirección prueba los secretos robados, según Huntress.</title></rect>
  <text x="40" y="222" class="ch-strong" font-size="15" text-anchor="middle" font-weight="650" fill="currentColor">3</text>
  <text x="64" y="213" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">31 dic, de 07:18 a 07:34 UTC: 591 inicios de sesión en 100 tenants</text>
  <text x="64" y="231" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Una sola dirección prueba los secretos robados, según Huntress.</text>
  <path d="M340 244 V255" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <path d="M335 252 L340 257 L345 252" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <rect x="16" y="258" width="648" height="50" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 4: Donde el secreto sirve, pide tokens para otros servicios. Microsoft Graph, Azure Resource Manager, Key Vault, Storage, Exchange Online.</title></rect>
  <text x="40" y="288" class="ch-strong" font-size="15" text-anchor="middle" font-weight="650" fill="currentColor">4</text>
  <text x="64" y="279" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Donde el secreto sirve, pide tokens para otros servicios</text>
  <text x="64" y="297" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Microsoft Graph, Azure Resource Manager, Key Vault, Storage, Exchange Online.</text>
  <path d="M340 310 V321" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <path d="M335 318 L340 323 L345 318" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <rect x="16" y="324" width="648" height="50" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 5: Se corta borrando el secreto, sin crear otro hasta que Foxit avise. Después, revisar permisos de la app y registros de Entra y de Graph.</title></rect>
  <text x="40" y="354" class="ch-strong" font-size="15" text-anchor="middle" font-weight="650" fill="currentColor">5</text>
  <text x="64" y="345" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Se corta borrando el secreto, sin crear otro hasta que Foxit avise</text>
  <text x="64" y="363" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Después, revisar permisos de la app y registros de Entra y de Graph.</text>
  <text x="20" y="400" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: aviso de Foxit del 31 de diciembre de 2026 y publicación de Huntress del mismo día.</text>
</svg>
```

## ¿Qué hago si uso Foxit con Microsoft Entra ID?

Foxit pide hacer estos pasos aunque no se haya visto nada raro:

1. **Borrar el secreto de la app de sincronización de Foxit.** En el centro de administración de Entra, en Registros de aplicaciones, la app de Foxit, Certificados y secretos. Borrar también los secretos viejos o de reemplazo. No alcanza con desactivar la app.
2. **No crear un secreto nuevo ni reanudar la sincronización** hasta que la página de Foxit confirme que es seguro.
3. **Buscar inicios de sesión de la app.** En los registros de inicio de sesión de entidades de servicio, filtrar por la app de Foxit y revisar si aparece la dirección 149.88.98.71 u otra actividad extraña, sin limitarse a esa dirección. Huntress sugiere filtrar por la dirección y no solo por el nombre, porque la app puede tener otro nombre en cada tenant, y dice que las apps de Foxit normalmente se conectan desde 52.6.134.71, 35.183.242.200, 52.65.244.216 y 3.64.29.211.
4. **Revisar los permisos de la app.** Si tiene un rol de Azure, permisos de correo o cualquier permiso de escritura, Foxit pide tratarlo como una investigación prioritaria, con el registro de auditoría de Entra, los registros de actividad de Microsoft Graph y el de Azure.
5. **Exportar los registros de auditoría y de inicio de sesión** antes de que venza su retención.

Si usás el inicio de sesión con SAML, borrar el secreto de sincronización no lo desactiva: Foxit va a publicar instrucciones aparte. Y si administrás varios clientes, Foxit pide revisar las integraciones de todos, aunque no haya llegado ninguna alerta.

## ¿Qué pasó en el hackeo a ZeroTier?

ZeroTier lo contó en [su página de estado](https://status.zerotier.com/posts/details/PEAUZTB). Detectó el acceso el 21 de diciembre y avisó el 24, a las 17:00 hora del Pacífico. El atacante estuvo en sus sistemas **del 18 al 22 de diciembre**, con acceso a la red interna, a bases de datos, a datos de facturación limitados y quizás a repositorios de código. El origen, según el análisis inicial, fue una falla desconocida hasta entonces, un *zero day*, en el código de **Legacy Central**, su consola anterior, que ya está corregida.

Lo delicado son las claves de los controladores que aloja ZeroTier, el componente que decide qué equipos entran a cada red. Según la empresa, con ellas *"a sophisticated adversary could modify user network configurations, including adding unauthorized devices to a user's ZeroTier network"*. ZeroTier dice que no puede confirmar si esas claves se leyeron y que no tiene evidencia de que haya pasado.

No están afectados, según ZeroTier, los servidores raíz, los **controladores propios**, cuyas claves nunca tuvo la empresa, el programa ZeroTier One y su protocolo, ZeroTier Quantum ni el tráfico, que va cifrado de punta a punta.

## ¿Qué hago si uso ZeroTier?

1. **Crear redes nuevas y migrar todos los equipos.** Las redes creadas después del aviso usan claves nuevas. ZeroTier subió los límites para que la red vieja y la nueva convivan durante la mudanza, y explica el paso a paso en [su guía del incidente](https://docs.zerotier.com/incident-support-faq/).
2. **Volver a configurar el MFA de la cuenta:** quitar la configuración actual, borrar la entrada de ZeroTier de la app de autenticación, inscribirse de nuevo y guardar los códigos de recuperación nuevos. Si no lo usabas, activarlo.
3. **Revisar la cuenta y las redes** en busca de equipos, administradores o configuraciones que no reconozcas. Si aparece algo, recrear la red ya.

Para una red que da acceso a servidores o a la oficina, conviene además revisar qué alcanza cada equipo una vez adentro. [La guía de acceso remoto sin VPN](/guia/acceso-remoto-seguro-sin-vpn) explica cómo limitar ese alcance por persona y por aplicación.

## ¿Qué tienen en común los hackeos a Zapier, Foxit y ZeroTier?

En ninguno de los tres casos el cliente hizo algo mal en su propia red: la credencial estaba en manos del proveedor, y el proveedor fue el que falló. Pasó lo mismo esta semana con [Zoho](/noticia/hackeo-zoho-datos-clientes-facturas-fraude-pagos), con [HaloPSA](/noticia/cacti-halopsa-halo2shell-exploits-publicos-sin-login), que guarda las integraciones de los proveedores de IT, y antes con [Ivanti ITSM y ClickDimensions](/noticia/ivanti-itsm-clickdimensions-credenciales-clientes-microsoft-365).

Hay tres hábitos que achican el daño la próxima vez:

- **Saber qué credenciales le diste a cada proveedor.** Cuando llega un aviso así, la primera hora se pierde buscando dónde estaba pegada cada clave. Un gestor de contraseñas compartido por el equipo, como los de [la categoría de gestión de contraseñas](/productos/gestion-contrasenas), sirve también de inventario.
- **Usar el almacén del proveedor y no el texto plano.** La diferencia entre un cliente de Zapier expuesto y uno no expuesto fue dónde guardó la clave.
- **Dar a cada integración el mínimo permiso.** En Foxit, una app que solo lee el directorio expone una lista de usuarios; una con rol de Azure o acceso al correo expone mucho más. Revisar los permisos de las apps registradas en [Microsoft Entra ID](/producto/microsoft-entra-id) es una tarea que se puede hacer hoy, sin esperar el próximo aviso.

## ¿Quién puede ignorar los avisos de Zapier, Foxit y ZeroTier?

- **Los clientes de Zapier que solo usan App Connections**, para las credenciales. Igual conviene activar la verificación en dos pasos.
- **Los usuarios de Foxit PDF Editor sin Admin Console ni integración con Entra ID, por ahora.** Los pasos del aviso son para la consola y sus integraciones, aunque Foxit sigue investigando si hubo otros sistemas alcanzados.
- **Quien corre un controlador propio de ZeroTier.** Sus claves nunca estuvieron en manos de la empresa.

## Preguntas frecuentes sobre los hackeos a Zapier, Foxit y ZeroTier

### ¿Tengo que cambiar la contraseña de Zapier?

Zapier no lo pide para todos: las contraseñas consultadas estaban en forma de hash. Recomienda activar la verificación en dos pasos y cambiar la contraseña si la usabas en otro servicio.

### ¿Borrar un Zap elimina el riesgo de las claves que tenía?

No. Zapier dice que la configuración de los Zaps pausados y borrados estaba entre los datos consultados. La clave hay que rotarla en el servicio que la emitió.

### ¿El tráfico de mi red ZeroTier pudo ser leído?

No, según ZeroTier: el tráfico va cifrado de punta a punta y no lo puede leer ni ZeroTier ni un equipo que no esté en la red. El riesgo es que alguien sume un equipo a la red con las claves del controlador.

### ¿El hackeo a Foxit tiene que ver con fallas anteriores de Foxit?

Foxit dice que, hasta ahora, no encontró evidencia de relación con CVE-2026-149298, CVE-2026-149300, CVE-2026-109618 ni CVE-2026-109619.
