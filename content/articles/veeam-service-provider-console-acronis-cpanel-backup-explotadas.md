---
title: "Veeam Service Provider Console y Acronis Backup para cPanel: atacan el backup que manejan los proveedores"
subtitle: Dos herramientas con las que proveedores de IT y de hosting administran el backup de sus clientes tienen fallas que ya se explotan. Las de Veeam Service Provider Console estaban corregidas desde agosto; la de Acronis para cPanel y Plesk, desde el 3 de diciembre, con una rama todavía sin arreglo. Qué versión pedir y qué preguntarle al proveedor.
excerpt: Atacan fallas de Veeam Service Provider Console y de Acronis Backup para cPanel y Plesk, el backup que manejan proveedores y hostings. Qué versión pedir.
type: news
status: published
category: backup-y-recuperacion
author: ian-poletti-lucero
published: 2026-12-06
updated: 2026-12-06
products: [veeam-data-platform, acronis-cyber-protect]
meta_title: "Veeam SPC y Acronis cPanel: fallas explotadas"
meta_description: "Atacan fallas de Veeam Service Provider Console y de Acronis Backup para cPanel y Plesk, el backup que manejan proveedores y hostings. Qué versión pedir."
---

Esta semana se confirmó que se están explotando fallas en dos herramientas que no usa la empresa sino su proveedor: **Veeam Service Provider Console**, la consola con la que proveedores de servicios gestionados administran el backup de Veeam de muchos clientes a la vez, y el **plugin de Acronis Backup para cPanel y WHM** y su extensión para **Plesk**, con los que un hosting hace las copias de los sitios que aloja.

El [Centro Canadiense de Ciberseguridad](https://www.cyber.gc.ca/en/alerts-advisories/veeam-security-advisory-av26-777) actualizó el 2 de diciembre su aviso de Veeam: *"Open-source reporting indicates that CVE-2026-58072 and CVE-2026-58073 are being exploited in the wild"*. La base de vulnerabilidades europea de ENISA las marca como explotadas desde el 23 de noviembre. Y Acronis publicó el 3 de diciembre [el aviso SEC-12645](https://security-advisory.acronis.com/advisories/SEC-12645) por CVE-2026-87887, que dice que la falla se explota *"in limited, targeted attacks"*. CISA la sumó a su [catálogo](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) ese mismo día.

| Producto | CVE | Qué permite | Corrige |
|---|---|---|---|
| Veeam Service Provider Console | CVE-2026-58073 | Hacerse pasar por un agente administrado y obtener sus credenciales, sin iniciar sesión | 9.3.0.35057 |
| Veeam Service Provider Console | CVE-2026-58072 | Escribir archivos en el servidor de gestión, con un usuario de bajo privilegio, y ejecutar código | 9.3.0.35057 |
| Acronis Backup para cPanel y WHM | CVE-2026-87887 | Obtener información sensible sin iniciar sesión | 1.9.3.1031; la rama 1.9.4 no tiene arreglo |
| Acronis Backup para Plesk | CVE-2026-87887 | Lo mismo | 1.8.12.659 |

Los puntajes son de las autoridades de numeración: **9,5** y **9,0** en CVSS 4.0 para las de Veeam, según HackerOne y el aviso de Veeam, y **7,5** en CVSS 3.0 para la de Acronis, según Acronis. NVD todavía no publicó puntajes propios.

## ¿Qué permiten las fallas de Veeam Service Provider Console?

Veeam las corrigió el 4 de agosto en la versión 9.3.0.35057, según [su aviso KB4893](https://www.veeam.com/kb4893). Afectan a la 9.2.1.33875 y a todas las versiones 9 anteriores. Las dos las reportaron investigadores a través de HackerOne.

La más grave para un proveedor es **CVE-2026-58073**: un atacante sin credenciales puede hacerse pasar por un agente administrado, el programa de Veeam instalado en el equipo de un cliente, y quedarse con las credenciales de ese agente. **CVE-2026-58072** necesita un usuario con pocos permisos y permite escribir archivos en el servidor de gestión, lo que puede terminar en ejecución de código.

Ni el aviso canadiense ni ENISA dicen quién las explota, contra quién ni con qué resultado: el Centro Canadiense habla de reportes de fuentes abiertas. CISA todavía no las sumó a su catálogo. Lo que sí está claro es la fecha: cuando ENISA las marcó como explotadas, el parche existía desde hacía **111 días**.

```svg
<svg viewBox="0 0 680 300" role="img" aria-label="Por qué una consola de backup de un proveedor vale más que el servidor de un solo cliente. A la izquierda, la consola del proveedor: Veeam Service Provider Console, o el complemento de Acronis Backup en un servidor de hosting con cPanel o Plesk. A la derecha, tres clientes, cada uno con su agente de backup o su cuenta de hosting administrados desde esa consola. CVE-2026-58073 permite, sin iniciar sesión, hacerse pasar por un agente administrado de Veeam y obtener sus credenciales. CVE-2026-87887 permite, sin iniciar sesión, obtener información sensible del complemento de Acronis, y Acronis pide revisar cambios inesperados en los planes de protección. La marca roja señala la consola, el punto que alcanza a todos los clientes a la vez.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Backup de proveedores: una consola, muchos clientes</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">El rojo marca el punto que alcanza a todos los clientes a la vez.</text>
  <rect x="16" y="112" width="220" height="76" rx="6" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Consola del proveedor: Veeam Service Provider Console o Acronis Backup para cPanel y Plesk</title></rect>
  <text x="126" y="140" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Consola del proveedor</text>
  <text x="126" y="158" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">Veeam Service Provider Console</text>
  <text x="126" y="175" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">o Acronis en cPanel y Plesk</text>
  <rect x="420" y="62" width="244" height="52" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Cliente A: agente de backup y sus credenciales</title></rect>
  <text x="542" y="83" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Cliente A</text>
  <text x="542" y="100" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">agente de backup y sus credenciales</text>
  <path d="M236 150 L412 88 M406 83.5 L412 88 L405.5 92" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="420" y="128" width="244" height="52" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Cliente B: agente de backup y sus credenciales</title></rect>
  <text x="542" y="149" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Cliente B</text>
  <text x="542" y="166" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">agente de backup y sus credenciales</text>
  <path d="M236 150 L412 154 M406 149.5 L412 154 L405.5 158" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="420" y="194" width="244" height="52" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Cliente C: cuenta de hosting y sus copias</title></rect>
  <text x="542" y="215" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Cliente C</text>
  <text x="542" y="232" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">cuenta de hosting y sus copias</text>
  <path d="M236 150 L412 220 M406 215.5 L412 220 L405.5 224" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <text x="20" y="268" class="ch-strong" font-size="11" font-weight="600" fill="currentColor">CVE-2026-58073 entrega las credenciales de un agente de Veeam sin iniciar sesión.</text>
  <text x="20" y="290" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: avisos de Veeam (KB4893) y de Acronis (SEC-12645).</text>
</svg>
```

## ¿Qué permite la falla de Acronis Backup para cPanel y Plesk?

CVE-2026-87887 es una falla de autorización: permite obtener información sensible del plugin sin iniciar sesión. Acronis no dijo qué información. Sí dijo qué revisar, y eso da una pista de lo que buscaban los atacantes: *"Unexpected changes to protection plans"* y *"Unknown pre/post commands configured in Backup Options"*, es decir, cambios en los planes de backup y comandos que se ejecutan antes o después de cada copia y que nadie configuró.

Es la segunda falla explotada del mismo plugin en menos de 3 meses. La primera, CVE-2026-87886, [la cubrimos en septiembre](/noticia/acronis-backup-cpanel-plesk-cve-2026-87886): era una escalada de privilegios local, peligrosa en servidores compartidos donde cualquier cliente tiene una cuenta. Las dos llevan en el aviso la misma frase sobre ataques *"against Acronis Backup plugin for cPanel & WHM deployments"*.

El arreglo tiene una vuelta. Para la rama 1.9.3 alcanza con actualizar al build 1.9.3.1031. Para la **1.9.4**, Acronis todavía prepara la corrección y pide **volver a la 1.9.3**, que ya la tiene; el aviso trae el comando para hacerlo como root. Para Plesk, la versión corregida es la 1.8.12.659.

```svg
<svg viewBox="0 0 680 270" role="img" aria-label="Cronología de las fallas explotadas en herramientas de backup para proveedores, en 2026. 4 de agosto: Veeam corrige CVE-2026-58072 y CVE-2026-58073 en Veeam Service Provider Console 9.3.0.35057. 15 de septiembre: Acronis avisa de ataques a CVE-2026-87886 en su plugin de backup para cPanel. 16 de septiembre: CISA suma esa falla a su catálogo de vulnerabilidades explotadas. 23 de noviembre: la base de vulnerabilidades europea de ENISA marca como explotadas las dos fallas de Veeam, 111 días después del parche. 2 de diciembre: el Centro Canadiense de Ciberseguridad informa que se están explotando. 3 de diciembre: Acronis avisa de ataques a CVE-2026-87887 y CISA la suma a su catálogo. 17 de diciembre: plazo de CISA para las agencias federales de Estados Unidos por la falla de Acronis. La marca roja señala el 23 de noviembre.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Veeam y Acronis: del parche a la explotación</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">El rojo marca cuándo ENISA dio por explotadas las fallas de Veeam: el parche tenía 111 días.</text>
  <path d="M80 58 V232" class="ch-axis" stroke="currentColor" stroke-opacity="0.3" fill="none"/>
  <text x="20" y="70" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">4 ago</text>
  <circle cx="80" cy="66" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>4 ago: Veeam corrige CVE-2026-58072 y 58073 en Service Provider Console 9.3</title></circle>
  <text x="96" y="70" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Veeam corrige CVE-2026-58072 y 58073 en Service Provider Console 9.3</text>
  <text x="20" y="96" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">15 sep</text>
  <circle cx="80" cy="92" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>15 sep: Acronis avisa de ataques a CVE-2026-87886 en su plugin para cPanel</title></circle>
  <text x="96" y="96" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Acronis avisa de ataques a CVE-2026-87886 en su plugin para cPanel</text>
  <text x="20" y="122" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">16 sep</text>
  <circle cx="80" cy="118" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>16 sep: CISA suma CVE-2026-87886 a su catálogo</title></circle>
  <text x="96" y="122" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">CISA suma CVE-2026-87886 a su catálogo</text>
  <text x="20" y="148" class="ch-strong" font-size="10.5" font-weight="600" fill="currentColor">23 nov</text>
  <circle cx="80" cy="144" r="5" class="ch-dot-hi" fill="#e23a3a"><title>23 nov: ENISA marca las dos fallas de Veeam como explotadas, 111 días después del parche</title></circle>
  <text x="96" y="148" class="ch-strong" font-size="10.5" fill="currentColor">ENISA marca las dos fallas de Veeam como explotadas, 111 días después del parche</text>
  <text x="20" y="174" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">2 dic</text>
  <circle cx="80" cy="170" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>2 dic: El Centro Canadiense de Ciberseguridad informa la explotación de Veeam</title></circle>
  <text x="96" y="174" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">El Centro Canadiense de Ciberseguridad informa la explotación de Veeam</text>
  <text x="20" y="200" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">3 dic</text>
  <circle cx="80" cy="196" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>3 dic: Acronis avisa de ataques a CVE-2026-87887; CISA la suma a su catálogo</title></circle>
  <text x="96" y="200" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Acronis avisa de ataques a CVE-2026-87887; CISA la suma a su catálogo</text>
  <text x="20" y="226" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">17 dic</text>
  <circle cx="80" cy="222" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>17 dic: Plazo de CISA para las agencias federales, por la falla de Acronis</title></circle>
  <text x="96" y="226" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Plazo de CISA para las agencias federales, por la falla de Acronis</text>
  <text x="20" y="260" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: Veeam, Acronis, ENISA, Centro Canadiense de Ciberseguridad y catálogo KEV de CISA.</text>
</svg>
```

## ¿Cómo sé si mi proveedor usa Veeam Service Provider Console o Acronis para cPanel?

Preguntándole. Si tu empresa contrata el backup a un proveedor de IT, o si tu sitio está en un hosting con cPanel o Plesk, estas son las preguntas concretas:

1. **¿Con qué herramienta administran mi backup?** Si la respuesta es Veeam con un portal para varios clientes, es muy probable que sea Service Provider Console.
2. **¿Qué versión tienen, y desde cuándo?** Veeam Service Provider Console tiene que estar en 9.3.0.35057 o posterior; si se actualizó después del 23 de noviembre, el servidor estuvo expuesto mientras ya había ataques.
3. **Si usan Acronis en el hosting, ¿qué build del plugin tienen?** 1.9.3.1031 o la 1.8.12.659 de Plesk; la 1.9.4 hoy está afectada.
4. **¿Revisaron los planes de backup y los comandos previos y posteriores**, como pide Acronis?
5. **¿Cambiaron las credenciales de los agentes de Veeam?** CVE-2026-58073 entrega esas credenciales: si el servidor estuvo expuesto sin parche, cambiarlas es la medida lógica, aunque Veeam no la pide en su aviso.

## ¿Qué hago si soy proveedor y tengo Veeam Service Provider Console o Acronis Backup?

1. **Actualizá Veeam Service Provider Console a 9.3.0.35057 o posterior.** Si llegás tarde, tratá el servidor como posiblemente comprometido: revisá los registros desde agosto y cambiá las credenciales de los agentes y de las cuentas de servicio que usa la consola.
2. **No publiques la consola a todo internet.** El acceso de los agentes tiene que llegar, pero el portal de administración no tiene por qué estar abierto a cualquiera.
3. **Actualizá el plugin de Acronis para cPanel a 1.9.3.1031**, o volvé de la 1.9.4 a la 1.9.3 con el comando del aviso, y la extensión de Plesk a 1.8.12.659.
4. **Revisá los planes de protección de Acronis y los comandos previos y posteriores** de cada plan, como pide Acronis. Un comando que nadie configuró es una señal de intrusión, no de error.
5. **Avisá a tus clientes.** Si administrás el backup de otros, ellos van a hacer las preguntas de la sección anterior.

## ¿Quién puede ignorar el aviso de Veeam y Acronis?

- **Quien usa Veeam Backup & Replication sin Service Provider Console.** Estas dos fallas son de la consola para proveedores. Veeam Backup & Replication tiene su propio historial: 4 entradas en el catálogo de CISA, las 4 marcadas como usadas en campañas de ransomware.
- **Quien usa Acronis Cyber Protect sin el plugin de cPanel ni la extensión de Plesk.** El aviso es solo de esos dos componentes.
- **Quien tiene un hosting sin cPanel ni Plesk**, con su propio panel.

## ¿Por qué atacan consolas de backup como Veeam Service Provider Console y Acronis?

Porque una consola de un proveedor alcanza a todos sus clientes a la vez. El mismo argumento usó el gobierno de Estados Unidos cuando [ordenó retirar Acronis de sus agencias civiles](/noticia/acronis-orden-dhs-retiro-agencias-federales): las herramientas de backup tienen acceso privilegiado a los sistemas de sus clientes. Y es el mismo patrón que vimos con [N-able N-central](/noticia/n-able-n-central-cve-2026-86218-proveedor-it), el software de gestión remota de los proveedores de IT, y con [los secretos de las apps de un proveedor usados para entrar a Microsoft 365](/noticia/entra-id-secretos-de-apps-robados-proveedores-it).

El backup, además, es lo que un atacante de ransomware necesita neutralizar antes de cifrar. Pasó con [el servidor de backup AhsayCBS](/noticia/ahsay-ahsaycbs-dos-explotadas-servidor-de-backup), y por eso lo que más importa no es qué herramienta usa el proveedor sino que exista una copia que nadie pueda borrar desde esa misma consola. Si estás eligiendo cómo hacer el backup, las opciones que comparamos están en [la sección de backup y recuperación](/productos/backup-y-recuperacion), y qué parte del backup de un sitio le toca al hosting está en [la guía de seguridad de WordPress para PyMEs](/guia/seguridad-wordpress-pyme-que-cubre-el-hosting).

## Preguntas frecuentes sobre las fallas de Veeam y Acronis

### ¿Qué versión de Veeam Service Provider Console corrige CVE-2026-58073?

La 9.3.0.35057, publicada el 4 de agosto de 2026. Afecta a la 9.2.1.33875 y a todas las versiones 9 anteriores.

### ¿Qué versión de Acronis Backup corrige CVE-2026-87887?

Para el plugin de cPanel y WHM, el build 1.9.3.1031. La rama 1.9.4 todavía no tiene corrección y Acronis pide volver a la 1.9.3. Para la extensión de Plesk, la 1.8.12.659.

### ¿Las fallas de Veeam están en el catálogo de CISA?

Al 6 de diciembre, no. Las dan por explotadas el Centro Canadiense de Ciberseguridad y la base de vulnerabilidades europea de ENISA, que las marca así desde el 23 de noviembre.

### ¿Mi backup en Veeam Backup & Replication está afectado?

No por estas dos fallas, que son de Veeam Service Provider Console. Si un proveedor administra tu backup con esa consola, la pregunta es qué versión tiene.
