---
title: "Ivanti ITSM y ClickDimensions: robaron las credenciales que les confiaron sus clientes y entraron a Microsoft 365"
subtitle: Ivanti apagó su mesa de ayuda en la nube después de que un atacante accediera a la base donde guardaba las credenciales de integración de sus clientes. Microsoft vio que las usaron para entrar a tenants de Microsoft 365 sin MFA y buscar contraseñas en los buzones. Click, ex ClickDimensions, también está fuera de línea por un caso parecido.
excerpt: Robaron las credenciales que los clientes de Ivanti ITSM y Click les confiaron y las usaron para entrar a Microsoft 365. Qué revisar y qué rotar.
type: news
section: mundo
status: published
category: mfa-y-autenticacion
author: ian-poletti-lucero
published: 2026-12-26
updated: 2026-12-26
products: []
meta_title: "Ivanti ITSM y Click: robaron claves de clientes"
meta_description: "Robaron las credenciales que los clientes de Ivanti ITSM y Click les confiaron y las usaron para entrar a Microsoft 365. Qué revisar y qué rotar en Entra ID."
---

**Ivanti** tiene suspendido desde el 21 de diciembre a las 03:22 UTC todo su servicio de mesa de ayuda en la nube, **Ivanti IT Service Management** (ITSM, antes Neurons for ITSM). Según [su aviso de seguridad](https://hub.ivanti.com/s/article/Ivanti-IT-Service-Management-Security-Incident?language=en_US), un atacante accedió a una base de datos donde la plataforma guardaba **las credenciales que los clientes le habían confiado** para conectarla con sus propios sistemas: el correo, el directorio, el inicio de sesión único. El 22, Ivanti pidió que todos sus clientes comerciales las consideren comprometidas y las roten, y dijo haber recibido reportes de *"hundreds of customers"* que vieron intentos de usarlas.

[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/), que sigue la campaña como **Storm-3429**, contó qué hicieron con ellas: entraron a tenants de Microsoft 365 como las aplicaciones de integración de Ivanti, **sin usuario y sin MFA**, recorrieron el directorio, buscaron contraseñas en los buzones y en algunos casos se dejaron accesos propios. Ivanti dice que el ataque se automatizó con herramientas de IA, entre ellas ARTEX, y que no cree que haya una falla nueva de por medio; Microsoft evalúa que el atacante usó un marco ofensivo con agentes de IA.

El mismo fin de semana, **Click**, la plataforma de marketing antes llamada ClickDimensions, apagó su servicio por el abuso de las credenciales con las que se conecta a los entornos de sus clientes. Nadie vinculó los dos casos, y los indicadores que publicó cada empresa son distintos. El patrón sí es el mismo: el proveedor guardaba las llaves, y al proveedor se las robaron.

| Si tu empresa usa | Qué hacer |
|---|---|
| Ivanti ITSM en la nube | Rotar ya las credenciales que guardaste en la plataforma, empezando por correo e identidad, y revisar los inicios de sesión de sus apps en Entra ID desde el 17 de diciembre |
| Click (ClickDimensions) | Borrar el secreto de su app en Entra ID, revocar las credenciales de cada conector y revisar la actividad desde el 18 de diciembre |
| Ivanti Connect Secure, la VPN | El aviso es solo de ITSM en la nube y no menciona ese producto |
| Ninguno de los dos | Usar el caso para revisar qué otros proveedores guardan secretos de tu Microsoft 365 |

## ¿Qué le robaron a Ivanti y cómo entraron a Microsoft 365?

Para que Ivanti ITSM convierta los correos en tickets o deje entrar a los empleados con su cuenta de la empresa, cada cliente registra una aplicación en su propio **Entra ID**, le crea un secreto y le pasa a Ivanti el identificador y el secreto. Esa aplicación tiene permisos de aplicación, no de usuario. Microsoft lo explica sin vueltas: quien tiene el secreto *"can request an app-only token and reach anything the application is allowed to access"*. Con un permiso de lectura de correo, eso puede ser **todos los buzones de la organización**.

```svg
<svg viewBox="0 0 680 262" role="img" aria-label="Cómo usó el atacante las credenciales robadas a Ivanti para entrar a Microsoft 365, según Microsoft, que sigue la campaña como Storm-3429. Uno: accede a la base de datos donde Ivanti ITSM guardaba las credenciales que le confiaron sus clientes. Dos: inicia sesión en el Entra ID de cada cliente como la aplicación de integración, con su secreto, sin usuario y sin pedido de MFA. Tres: recorre el tenant con Microsoft Graph: usuarios, grupos, roles, aplicaciones y, si la app tenía permisos, los equipos de Intune. Cuatro: agrega secretos y certificados nuevos a otras aplicaciones del tenant y después entra con ellos, un acceso que no depende de la credencial original. Cinco: busca en los buzones palabras como password, secret o VPN, y donde la app llegaba a Azure se lleva claves de almacenamiento y credenciales de Kubernetes. La marca roja señala el paso cuatro, la persistencia que sobrevive a la rotación del secreto de Ivanti.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Ivanti ITSM: del robo de credenciales a los buzones de Microsoft 365</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según Microsoft, que la llama Storm-3429. El rojo marca lo que sobrevive a rotar el secreto.</text>
  <rect x="16" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 1: Base de Ivanti, credenciales que dieron los clientes</title></rect>
  <text x="74" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Base de Ivanti</text>
  <text x="74" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">credenciales que</text>
  <text x="74" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">dieron los clientes</text>
  <path d="M134 101 H144 M139 96 L144 101 L139 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="146" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 2: Entra como la app, con el secreto, sin usuario ni MFA</title></rect>
  <text x="204" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Entra como la app</text>
  <text x="204" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">con el secreto,</text>
  <text x="204" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">sin usuario ni MFA</text>
  <path d="M264 101 H274 M269 96 L274 101 L269 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="276" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 3: Graph, usuarios, roles, apps y equipos</title></rect>
  <text x="334" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Graph</text>
  <text x="334" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">usuarios, roles,</text>
  <text x="334" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">apps y equipos</text>
  <path d="M394 101 H404 M399 96 L404 101 L399 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="406" y="64" width="116" height="74" rx="6" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Paso 4: Secretos nuevos, en otras apps del mismo tenant</title></rect>
  <text x="464" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Secretos nuevos</text>
  <text x="464" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">en otras apps</text>
  <text x="464" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">del mismo tenant</text>
  <path d="M524 101 H534 M529 96 L534 101 L529 106" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="536" y="64" width="116" height="74" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 5: Buzones y Azure, busca &quot;password&quot;, claves y Kubernetes</title></rect>
  <text x="594" y="88" class="ch-strong" font-size="10.5" text-anchor="middle" font-weight="600" fill="currentColor">Buzones y Azure</text>
  <text x="594" y="106" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">busca "password",</text>
  <text x="594" y="121" class="ch-label" font-size="10" text-anchor="middle" fill="currentColor" opacity="0.8">claves y Kubernetes</text>
  <text x="20" y="170" class="ch-strong" font-size="11" font-weight="600" fill="currentColor">Rotar el secreto de la app de Ivanti no alcanza si ya creó otros.</text>
  <text x="20" y="192" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Los secretos nuevos que verificó Microsoft vencían en diciembre de 2028. Hay que revisar</text>
  <text x="20" y="210" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">todas las apps del tenant desde el 17 de diciembre, no solo las que tienen el nombre de Ivanti.</text>
  <text x="20" y="246" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: blog de Microsoft Security del 22 de diciembre de 2026 y aviso de Ivanti.</text>
</svg>
```

Microsoft vio el primer inicio de sesión exitoso el 18 de diciembre a las 08:13 UTC, en una app llamada Ivanti Entra ID Connector: casi 3 días antes de que Ivanti suspendiera el servicio. La mayoría de los intentos funcionaron, lo que según Microsoft indica que el atacante tenía secretos válidos antes de empezar. El 19 a las 22:16 UTC arrancó una ola de unas 7,5 horas desde **23 direcciones de Hong Kong**, cada una usada contra 13 a 24 tenants. Los inicios de sesión salían de scripts, no de software de Ivanti.

Adentro, el atacante buscó en los buzones palabras como *password*, *secret*, *VPN*, *SQL* y *api key*, y bajó los mensajes que le interesaron. En algunos tenants **agregó secretos y certificados a otras aplicaciones** y después entró con ellos; los secretos nuevos que verificó Microsoft vencían en diciembre de 2028, con una vigencia de 2 años. Y donde la app llegaba a Azure, se llevó claves de cuentas de almacenamiento y credenciales de administración de Kubernetes.

Ivanti dice que solo sabe de **un cliente** cuyos datos de tickets pudieron verse afectados. Lo que está en riesgo no son los tickets, sino lo que esas credenciales abren en la casa de cada cliente. Es el mismo problema de fondo de [la campaña contra apps de proveedores de IT en Entra ID](/noticia/entra-id-secretos-de-apps-robados-proveedores-it) de noviembre, y la misma herramienta del [ataque a la nube de Barracuda](/noticia/barracuda-clave-proveedor-ia-artex-44-horas): ARTEX conecta una credencial expuesta con lo que abre más rápido que cualquier persona.

## ¿Qué pasó con Click, antes ClickDimensions?

Click conecta su plataforma de marketing con Dynamics 365 y con una lista de servicios externos. El 21 de diciembre a la 01:25 UTC su [página de estado](https://status.clickdimensions.com/) informó errores de autenticación en Estados Unidos, Canadá, Europa y Australia, y a las 15:53 UTC apagó la plataforma y pidió borrar el secreto de su aplicación en Entra ID. Según Huntress, citada por The Hacker News, el abuso de esos secretos apareció en 18 tenants que monitorea.

El 23 amplió la alerta: las credenciales comprometidas pueden incluir las de los **conectores** que cada cliente configuró, y pidió revocarlas en cada servicio. La lista incluye Zoom, Microsoft Teams, Webex, Eventbrite, Cvent, Shopify, Twilio, BulkSMS, MessageMedia, MessageNet, **Google Analytics y Google Search Console**. Para Oktopost y GoToWebinar dijo que no hace falta hacer nada por ahora. Publicó tres redes desde donde vio la actividad, `38.179.74.0/24`, `149.126.93.0/24` y `154.64.155.0/24`, y contrató a expertos externos. Al 24 llevaba 3 días apagada.

```svg
<svg viewBox="0 0 680 344" role="img" aria-label="Cronología de los incidentes de Ivanti ITSM y Click en diciembre de 2026. 17 de diciembre: Ivanti registra la primera actividad sospechosa en su nube WAZ. 18 de diciembre a las 08:13 UTC: primer inicio de sesión exitoso como una aplicación de Ivanti en el tenant de un cliente, según Microsoft. 19 de diciembre: una ola de inicios de sesión desde 23 direcciones de Hong Kong que dura unas 7,5 horas. 21 de diciembre: Ivanti suspende toda su nube de ITSM a las 03:22 UTC, y Click informa errores y apaga su plataforma a las 15:53 UTC. 22 de diciembre: Ivanti pide considerar comprometida toda credencial compartida con el servicio. 23 de diciembre: Click amplía el alerta a las credenciales de los conectores. 24 de diciembre: las dos plataformas siguen apagadas. La marca roja señala el 18 de diciembre: el atacante ya entraba a los clientes 3 días antes de la suspensión.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Ivanti ITSM y Click: los atacantes entraron antes del apagón</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Diciembre de 2026, hora UTC. El rojo marca el primer acceso a un cliente que vio Microsoft.</text>
  <path d="M96 76 V286" class="ch-axis" stroke="currentColor" stroke-opacity="0.3" fill="none"/>
  <circle cx="96" cy="76" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>17 de diciembre de 2026: primera actividad sospechosa en el entorno WAZ de Ivanti ITSM, según Ivanti</title></circle>
  <text x="80" y="80" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">17 dic</text>
  <text x="112" y="80" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Ivanti registra la primera actividad sospechosa, en su nube WAZ</text>
  <circle cx="96" cy="106" r="6.5" class="ch-dot-hi ch-mark" fill="#e23a3a"><title>18 de diciembre de 2026, 08:13 UTC: primer inicio de sesión exitoso de una aplicación de Ivanti en un tenant de cliente, según Microsoft</title></circle>
  <text x="80" y="110" class="ch-strong" font-size="10.5" text-anchor="end" font-weight="600" fill="currentColor">18 dic</text>
  <text x="112" y="110" class="ch-strong" font-size="10.5" font-weight="600" fill="currentColor">Primer inicio de sesión exitoso como app de Ivanti, a las 08:13 UTC</text>
  <circle cx="96" cy="136" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>19 de diciembre de 2026, 22:16 UTC: ola de inicios de sesión de unas siete horas y media desde 23 direcciones, según Microsoft</title></circle>
  <text x="80" y="140" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">19 dic</text>
  <text x="112" y="140" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Ola de inicios de sesión desde 23 direcciones de Hong Kong, unas 7,5 horas</text>
  <circle cx="96" cy="166" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>21 de diciembre de 2026, 03:22 UTC: Ivanti suspende todos los entornos de ITSM en la nube</title></circle>
  <text x="80" y="170" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">21 dic</text>
  <text x="112" y="170" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Ivanti suspende toda su nube de ITSM, a las 03:22 UTC</text>
  <circle cx="96" cy="196" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>21 de diciembre de 2026: Click informa errores de autenticación a la 01:25 UTC y apaga la plataforma a las 15:53 UTC</title></circle>
  <text x="80" y="200" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">21 dic</text>
  <text x="112" y="200" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Click informa errores y a las 15:53 UTC apaga su plataforma</text>
  <circle cx="96" cy="226" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>22 de diciembre de 2026: Ivanti pide a todos los clientes comerciales rotar las credenciales; Microsoft publica su análisis</title></circle>
  <text x="80" y="230" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">22 dic</text>
  <text x="112" y="230" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Ivanti: toda credencial compartida se considera comprometida</text>
  <circle cx="96" cy="256" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>23 de diciembre de 2026: Click informa que las credenciales de los conectores también pueden estar comprometidas</title></circle>
  <text x="80" y="260" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">23 dic</text>
  <text x="112" y="260" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Click amplía el alerta a los conectores, de Zoom a Google Analytics</text>
  <circle cx="96" cy="286" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>24 de diciembre de 2026: Ivanti ITSM y Click siguen fuera de línea</title></circle>
  <text x="80" y="290" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">24 dic</text>
  <text x="112" y="290" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Las dos plataformas siguen apagadas, sin fecha de vuelta</text>
  <text x="20" y="332" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: aviso de Ivanti, blog de Microsoft Security y página de estado de Click.</text>
</svg>
```

## ¿Cómo sé si entraron a mi Microsoft 365 por Ivanti o por Click?

Las dos guías coinciden en lo esencial. Primero, **exportá los registros ya**: Entra ID guarda los inicios de sesión 7 días en la versión gratuita y 30 días con P1 o P2, y lo que no se exporte se pierde.

1. **Encontrá las apps.** En Entra ID, revisá los registros de aplicaciones y las aplicaciones empresariales que creaste para Ivanti o Click. Microsoft vio nombres como "Ivanti", "Ivanti Service Manager (ISM)", "Ivanti ITSM Email" e "Ivanti Entra ID Connector", pero cada empresa les pone el suyo.
2. **Revisá los inicios de sesión de esas apps** en la sección de entidades de servicio, desde el 17 de diciembre para Ivanti y desde el 18 para Click. Mirá las direcciones de origen y los errores AADSTS7000215 y AADSTS7000222, de secreto inválido o vencido: varios seguidos desde la misma dirección fueron parte de esta campaña.
3. **Revisá la auditoría de todo el tenant**, no solo de esas apps: secretos o certificados agregados a cualquier aplicación, dueños nuevos, permisos o consentimientos que nadie aprobó. Prestá atención a los cambios hechos por una aplicación y a secretos que vencen en diciembre de 2028.
4. **Revisá qué leyó.** Con P1 o P2, los registros de actividad de Microsoft Graph muestran búsquedas en buzones y mensajes leídos. En Exchange Online, mirá los eventos MailItemsAccessed, y buscá reglas de reenvío o permisos delegados nuevos en los buzones.
5. **Cruzá con los indicadores.** Ivanti publicó 25 direcciones y pide bloquear las de Tencent, que no son llamadas legítimas de su servicio. Click publicó las tres redes de arriba. Microsoft advierte que las direcciones cambian, así que no encontrarlas no prueba nada.

## ¿Qué hago si mi empresa usa Ivanti ITSM o Click?

1. **Desactivá el inicio de sesión de la app comprometida**, no la borres: así frenás tokens nuevos y conservás la evidencia. La integración deja de funcionar, pero las dos plataformas ya están apagadas.
2. **Rotá los secretos vos mismo.** Microsoft aclara que estas apps están registradas en tu tenant y que Ivanti no puede desactivarlas ni cambiarles la credencial. Los tokens ya emitidos siguen sirviendo entre 60 y 90 minutos.
3. **Rotá también lo que pudo estar en los buzones**: contraseñas, claves de VPN y de bases de datos que circularon por correo. Cambiar el secreto de la app no protege lo que ya se leyó.
4. **Seguí la lista del proveedor.** Ivanti enumera 30 tipos de credenciales, de Exchange y Gmail a LDAP, SAML, SAP, Salesforce, GitHub y contraseñas de Wi-Fi, y pide empezar por correo e identidad. Click, sus conectores uno por uno.
5. **Tratá como sospechoso el tráfico que parezca venir del proveedor.** Ivanti lo pide así: lo que llegue como su servicio, en especial como entidad de servicio, hay que investigarlo.

## ¿Qué cambio en Microsoft 365 para no depender del próximo proveedor que hackeen?

Es la parte que sirve aunque no uses ninguno de los dos. Cada proveedor al que le diste un secreto de tu Microsoft 365 es una puerta que no controlás.

- **Hacé el inventario**: qué servicios externos tienen un secreto o una clave de tu tenant, con qué permisos y cuándo vence cada uno.
- **Achicá los permisos.** Si una app necesita leer un buzón de soporte, Microsoft recomienda limitarla a ese buzón con RBAC para aplicaciones en Exchange Online, y sacarle el permiso general en Entra ID, porque los dos se suman.
- **Restringí desde dónde puede entrar.** El acceso condicional para usuarios no se aplica a las entidades de servicio. Para las apps registradas en tu tenant existe el acceso condicional para identidades de carga de trabajo, que permite bloquear inicios de sesión fuera de las direcciones conocidas; requiere una licencia adicional.
- **Vigilá las entidades de servicio como a los usuarios.** Las alertas por un inicio de sesión raro casi siempre miran personas. Este ataque no tocó a ninguna.

Rotar a tiempo es la otra mitad, como contamos con [la falla de Azure API Management que obligaba a rotar secretos](/noticia/azure-api-management-cve-2026-139934-rotar-secretos). Y el MFA no protege lo que no pasa por un usuario, como explica [la guía sobre el robo de sesión que saltea el MFA](/guia/como-funciona-el-robo-de-sesion-que-saltea-el-mfa). Las opciones de autenticación están en [MFA y autenticación](/productos/mfa-y-autenticacion).

## ¿Quién puede ignorar el incidente de Ivanti ITSM y Click?

- **Quien no usa Ivanti ITSM en la nube ni Click.** El aviso de Ivanti es solo de ITSM en la nube y no menciona a [Ivanti Connect Secure](/noticia/ivanti-connect-secure-cve-2026-111357-118527-triage-forense), la VPN de la misma empresa.
- **Nadie, para la lección de fondo**: si un proveedor guarda un secreto de tu Microsoft 365, su seguridad es parte de la tuya.

## Preguntas frecuentes sobre el incidente de Ivanti ITSM y Click

### ¿Qué pasó con Ivanti ITSM?

Un atacante accedió a una base de datos donde Ivanti IT Service Management en la nube guardaba las credenciales que le habían confiado sus clientes. Ivanti suspendió todos sus entornos de ITSM en la nube el 21 de diciembre de 2026 y pidió a todos sus clientes comerciales rotar esas credenciales. Al 24 de diciembre no había fecha de vuelta.

### ¿Hubo una falla de Microsoft?

No. El atacante entró con secretos válidos de aplicaciones que los propios clientes habían registrado en su Entra ID. Ivanti dice que no cree que haya una falla nueva: el problema es que esos secretos estaban guardados en un proveedor al que hackearon.

### ¿Por qué el MFA no frenó el ataque?

Porque no hubo ningún usuario. Las aplicaciones de integración inician sesión como sí mismas, con un secreto, y el MFA se aplica a personas. Tampoco las alcanzan las políticas de acceso condicional pensadas para usuarios.

### ¿Quién está detrás del ataque a Ivanti?

Microsoft lo sigue como Storm-3429, un nombre que usa para grupos todavía sin identificar. Ivanti dice que el ataque se automatizó con herramientas de IA, entre ellas ARTEX, y Microsoft, que usó un marco ofensivo con agentes. Ninguna de las dos lo atribuyó a un país o a una banda conocida.

### ¿Qué tengo que hacer si usé Google Analytics con Click?

Click pide quitarle el acceso desde las aplicaciones vinculadas de tu cuenta de Google, en Ver detalles, y lo mismo para Google Search Console. Después, revisá la actividad de esas cuentas desde el 18 de diciembre.

Para los términos de esta nota, está [el glosario](/guia/glosario-ciberseguridad-pymes).
