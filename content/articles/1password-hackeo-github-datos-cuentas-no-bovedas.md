---
title: "1Password confirma un hackeo: se llevaron datos de cuentas y código fuente, no las bóvedas"
subtitle: Un atacante entró por la cuenta de GitHub de un empleado de 1Password, subió código malicioso a servicios internos y descargó nombres, correos y metadatos de una parte de los clientes. Según la empresa, las bóvedas y las claves que las protegen no se tocaron. El riesgo que queda es el phishing con datos reales.
excerpt: 1Password confirmó que un atacante se llevó nombres, correos y datos de cuentas de una parte de sus clientes, pero no las bóvedas. Qué cambia y qué revisar.
type: news
section: mundo
status: published
category: gestion-contrasenas
author: ian-poletti-lucero
published: 2026-11-29
updated: 2026-12-20
products: [1password-business]
meta_title: "1Password hackeado: qué se llevaron y qué no"
meta_description: "1Password confirmó que un atacante se llevó nombres, correos y datos de cuentas de una parte de sus clientes, pero no las bóvedas. Qué cambia y qué revisar."
---

**1Password**, uno de los gestores de contraseñas más conocidos para empresas, publicó el 25 de noviembre un [aviso sobre un incidente de seguridad](https://1password.com/blog/update-on-nov-2026-security-incident) en sus sistemas internos. Un atacante *"copied a limited amount of customer account information from a subset of our customers"*: nombres, correos y datos de las cuentas de una parte de los clientes. La empresa no dijo cuántos.

Lo que no se llevó es lo que importa más. Según el aviso, el contenido de las bóvedas, las claves que las protegen, la contraseña de la cuenta y la Secret Key **no fueron alcanzados**: 1Password no guarda ni la contraseña ni la Secret Key, y las bóvedas se cifran con claves que solo tiene cada usuario. La empresa dice que los clientes **no necesitan cambiar nada en su cuenta**, y que las aplicaciones y los servicios funcionan con normalidad.

**Actualización del 20 de diciembre:** 1Password publicó el 17 de diciembre su [análisis técnico](https://1password.com/blog/security-incident-technical-analysis-nov-2026) y su informe de causa raíz. El ataque empezó con una entrevista de trabajo falsa: un desarrollador corrió en su computadora personal una prueba de código con código malicioso, el atacante saltó por SSH a su computadora de trabajo y se llevó su token de GitHub. El 19 de noviembre etiquetó como versión un código sin revisar, que estuvo 24 minutos en producción. La empresa mantiene que las bóvedas no salieron, precisa que los datos son solo de la región de Estados Unidos y aclara que la fecha del último inicio de sesión dejó de registrarse en la tabla robada a principios de 2023. El detalle está en [la nota sobre cómo entró el atacante a 1Password](/noticia/hackeo-1password-entrevista-trabajo-falsa-github-24-minutos).

## ¿Cómo entraron a 1Password?

Por una cuenta de desarrollador. El 19 de noviembre, 1Password empezó a investigar señales de que un atacante había entrado a la **cuenta corporativa de GitHub de un empleado**. Con esa cuenta accedió al código fuente de repositorios privados y al sistema de integración y despliegue continuo, CI/CD, donde hay secretos de infraestructura. Después subió **código malicioso a servicios internos**, y ese código descargó datos administrativos de los clientes.

```svg
<svg viewBox="0 0 680 292" role="img" aria-label="Cómo fue el incidente de 1Password de noviembre de 2026, según la empresa. Primero, un atacante obtiene acceso a la cuenta corporativa de GitHub de un empleado; 1Password empieza a investigar el 19 de noviembre. Segundo, con esa cuenta accede al código fuente de repositorios privados y al sistema de integración y despliegue continuo, CI/CD, que tiene secretos de infraestructura. Tercero, sube código malicioso a servicios internos. Cuarto, ese código descarga datos administrativos de una parte de los clientes: nombres, correos y metadatos de las cuentas. Quinto, 1Password contiene el incidente, restaura los servicios y rota credenciales internas. Sexto, el 25 de noviembre lo publica y anuncia un análisis de causa raíz para las próximas semanas. La marca roja señala el tercer paso, el que convirtió el acceso al código en datos de clientes.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">1Password: de una cuenta de GitHub a los datos de clientes</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según el aviso de 1Password. El rojo marca el paso que llevó el acceso al código a los datos.</text>
  <rect x="16" y="62" width="204" height="58" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Cuenta de GitHub: de un empleado de 1Password</title></rect>
  <text x="118" y="86" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Cuenta de GitHub</text>
  <text x="118" y="104" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">de un empleado de 1Password</text>
  <rect x="238" y="62" width="204" height="58" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Código fuente y CI/CD: repositorios privados</title></rect>
  <text x="340" y="86" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Código fuente y CI/CD</text>
  <text x="340" y="104" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">repositorios privados</text>
  <rect x="460" y="62" width="204" height="58" rx="6" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Código malicioso: subido a servicios internos</title></rect>
  <text x="562" y="86" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Código malicioso</text>
  <text x="562" y="104" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">subido a servicios internos</text>
  <path d="M222 91 H234 M229 86 L234 91 L229 96" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <path d="M444 91 H456 M451 86 L456 91 L451 96" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <path d="M562 120 V138 H118 V154 M113 149 L118 154 L123 149" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="16" y="156" width="204" height="58" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Descarga de datos: nombres, correos y metadatos</title></rect>
  <text x="118" y="180" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Descarga de datos</text>
  <text x="118" y="198" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">nombres, correos y metadatos</text>
  <rect x="238" y="156" width="204" height="58" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Contención: servicios limpios y credenciales</title></rect>
  <text x="340" y="180" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Contención</text>
  <text x="340" y="198" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">servicios limpios y credenciales</text>
  <rect x="460" y="156" width="204" height="58" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>25 de noviembre: 1Password lo publica</title></rect>
  <text x="562" y="180" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">25 de noviembre</text>
  <text x="562" y="198" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">1Password lo publica</text>
  <path d="M222 185 H234 M229 180 L234 185 L229 190" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <path d="M444 185 H456 M451 180 L456 185 L451 190" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <text x="20" y="246" class="ch-strong" font-size="11" font-weight="600" fill="currentColor">Las bóvedas no están en este camino: se cifran con claves que solo tiene cada usuario.</text>
  <text x="20" y="276" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: aviso de 1Password del 25 de noviembre de 2026.</text>
</svg>
```

El aviso no dice cómo se comprometió la cuenta de GitHub, ni quién está detrás. La empresa anunció un análisis de causa raíz *"in the coming weeks"*. Entre el inicio de la investigación y la publicación pasaron 6 días.

## ¿Qué datos de los clientes de 1Password se llevaron?

Esta es la lista del aviso, para la parte de los clientes afectada:

- Nombres y correos con los que entran a 1Password.
- Identificadores de cuenta y de usuario, con la fecha de creación y la del último inicio de sesión.
- Claves públicas, que son públicas por diseño, y parámetros del protocolo SRP, que según la empresa no sirven para entrar a la cuenta.
- **Tokens incluidos en los correos** de invitación, de aprovisionamiento y de recuperación de cuenta.
- Metadatos internos no secretos, como números de versión.

Los tokens son el punto delicado. Sirven para completar una invitación o una recuperación, pero 1Password aclara que solos no alcanzan: además hace falta iniciar sesión con SSO o un código de 6 dígitos que llega al correo del usuario. Afectaba a *"a small number of users"* que estaban en ese estado, ya notificados uno por uno. Como precaución, la empresa alargó ese código de 6 dígitos a **10 caracteres alfanuméricos**, para que no se pueda adivinar por fuerza bruta.

```svg
<svg viewBox="0 0 680 348" role="img" aria-label="Qué se llevó el atacante en el incidente de 1Password y qué no alcanzó, según la empresa. Se llevó, de una parte de los clientes: nombres y correos; identificadores de cuenta y de usuario, con fechas de creación y del último inicio de sesión; claves públicas; parámetros del protocolo SRP; tokens de los enlaces de invitación, aprovisionamiento y recuperación enviados por correo; y metadatos internos no secretos. También copió código fuente de repositorios privados y entró al sistema CI/CD, cuyos secretos de infraestructura se rotaron. No alcanzó: el contenido de las bóvedas, las claves que las protegen, la contraseña de la cuenta y la Secret Key, que 1Password no guarda, ni las aplicaciones y extensiones.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">1Password: lo que se llevó el atacante y lo que no alcanzó</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según 1Password. El rojo marca los datos que sí salieron, de una parte de los clientes.</text>
  <rect x="16" y="58" width="648" height="142" rx="8" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Lo que se llevó</title></rect>
  <text x="32" y="82" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Lo que se llevó</text>
  <text x="32" y="104" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Nombres y correos con los que los clientes entran a 1Password.</text>
  <text x="32" y="123" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Identificadores de cuenta y usuario, con fecha de creación y del último inicio de sesión.</text>
  <text x="32" y="142" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Claves públicas y parámetros del protocolo SRP, que no sirven para entrar a la cuenta.</text>
  <text x="32" y="161" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Tokens de los enlaces de invitación, aprovisionamiento y recuperación enviados por correo.</text>
  <text x="32" y="180" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Además: código fuente privado y acceso al sistema CI/CD, con secretos ya rotados.</text>
  <rect x="16" y="212" width="648" height="108" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Lo que no alcanzó</title></rect>
  <text x="32" y="236" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Lo que no alcanzó</text>
  <text x="32" y="258" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">El contenido de las bóvedas y las claves que las protegen.</text>
  <text x="32" y="277" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">La contraseña de la cuenta y la Secret Key: 1Password no las guarda.</text>
  <text x="32" y="296" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Las aplicaciones y las extensiones del navegador.</text>
  <text x="20" y="338" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: aviso de 1Password del 25 de noviembre de 2026. La empresa no dijo cuántos clientes fueron.</text>
</svg>
```

Además del código fuente, el atacante entró al CI/CD. 1Password dice que rotó o revocó todas las credenciales internas que pudieron quedar expuestas, que no encontró indicios de cuentas de clientes tomadas con esos tokens y que contrató expertos independientes para validar la contención.

## ¿A quién afecta el hackeo a 1Password?

A los clientes de 1Password, personales y empresariales, aunque no a todos: la empresa habla de *"a subset of our customers"*. Para quien usa **1Password Business**, el gestor que tenemos en [nuestra ficha de producto](/producto/1password-business), el dato práctico es que los correos de los empleados y los nombres de la empresa pueden estar en manos de un atacante, junto con la información de que usan 1Password.

## ¿Qué hago si mi empresa usa 1Password?

1. **No cambies la contraseña por reflejo.** 1Password dice que no hace falta, porque la contraseña nunca estuvo en sus servidores. Cambiarla no está mal, pero no es la medida que importa.
2. **Avisá a todo el equipo del phishing.** Es el riesgo real: correos, mensajes o llamadas que mencionen 1Password, una invitación o una recuperación de cuenta que nadie pidió. Pueden traer el nombre y el correo verdaderos de la persona, que es lo que vuelve creíble un engaño, como en [la campaña EvilTokens contra Microsoft 365](/noticia/eviltokens-microsoft-365-phishing-codigo-de-dispositivo). 1Password recuerda que nunca pide la contraseña de la cuenta ni la Secret Key, y que esos datos solo se escriben en la aplicación oficial o en su sitio, abierto a mano.
3. **Revisá en la consola de administración** invitaciones pendientes y pedidos de recuperación que nadie inició. Si usás SCIM Bridge o el aprovisionamiento automático, mirá también ese registro.
4. **Protegé el correo de cada empleado.** Los códigos de invitación y recuperación de 1Password llegan por correo, así que esa cuenta es la barrera que queda. Verificá que tenga verificación en dos pasos —hay una [guía para configurarla en un fin de semana](/guia/configurar-mfa-pyme-fin-de-semana)—, y mejor si es una que [resista el phishing](/guia/ya-tenes-mfa-y-no-alcanza).
5. **Seguí el aviso de 1Password.** La empresa promete actualizarlo y publicar el análisis de causa raíz.

## ¿Quién puede ignorar el aviso de 1Password?

Quien no usa 1Password. Si usás Bitwarden, Dashlane u otro gestor, este incidente no te toca, aunque la lección de abajo sí. Las diferencias entre los tres están en [la comparativa de gestores de contraseñas](/comparativa/comparativa-1password-vs-bitwarden-vs-dashlane).

## ¿Qué enseña el hackeo a 1Password a cualquier empresa?

Dos cosas. La primera es que el diseño funcionó como prometía: entrar a los servidores no alcanzó para leer bóvedas, porque la clave para descifrarlas no estaba ahí. Es el argumento a favor de los gestores con cifrado del lado del usuario.

La segunda es la puerta de entrada: **la cuenta de un desarrollador**. Fue el mismo camino que en el [robo a Binance](/noticia/hackeo-binance-6300-millones-tradertraitor-devops), donde todo empezó en la computadora de un ingeniero con acceso a producción, y parecido al de [la clave de nube olvidada de Barracuda](/noticia/barracuda-clave-proveedor-ia-artex-44-horas). En una pyme, las cuentas de GitHub o GitLab con permisos para desplegar, los tokens de CI/CD y las claves de nube merecen la misma protección que la cuenta del administrador: verificación en dos pasos resistente al phishing, tokens con el mínimo permiso y con vencimiento, y alertas cuando alguien sube código fuera del circuito de siempre.

## Preguntas frecuentes sobre el hackeo a 1Password

### ¿Robaron las contraseñas guardadas en 1Password?

No, según la empresa. El atacante no accedió al contenido de las bóvedas ni a las claves que las protegen. 1Password no guarda la contraseña de la cuenta ni la Secret Key, y las bóvedas se cifran con claves que solo tiene cada usuario.

### ¿Tengo que cambiar la contraseña de 1Password?

1Password dice que no hace falta cambiar nada en la cuenta. Lo que recomienda es desconfiar de correos, mensajes o llamadas inesperados que mencionen 1Password, invitaciones o recuperaciones de cuenta.

### ¿Cómo entraron los atacantes a 1Password?

Por la cuenta corporativa de GitHub de un empleado. Desde ahí accedieron al código fuente y al CI/CD, y subieron código malicioso a servicios internos que descargó datos de clientes. La empresa todavía no explicó cómo se comprometió esa cuenta.

### ¿Cuántos clientes de 1Password fueron afectados?

La empresa no lo dijo. Habla de una parte de sus clientes y, para el caso de los tokens de invitación y recuperación, de un número pequeño de usuarios, que ya fueron notificados.
