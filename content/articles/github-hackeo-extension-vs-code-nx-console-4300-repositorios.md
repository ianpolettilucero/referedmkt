---
title: "Hackeo a GitHub: una extensión de VS Code robó un token y se llevaron 4.300 repositorios internos"
subtitle: "GitHub cerró la investigación del ataque de mayo. Una versión maliciosa de la extensión Nx Console se actualizó sola en la notebook de un empleado y le robó el token. En algunos repositorios internos había datos de clientes empresariales, que fueron avisados el 10 de diciembre."
excerpt: "GitHub contó cómo una extensión de VS Code le robó el token a un empleado y terminó en 4.300 repositorios copiados. A qué clientes avisó, qué revisar y qué copiar."
type: news
section: mundo
status: published
category: hostings-y-cloud
author: ian-poletti-lucero
published: 2026-12-14
updated: 2026-12-14
products: []
meta_title: "Hackeo a GitHub por una extensión de VS Code"
meta_description: "GitHub cerró la investigación del hackeo de mayo: una extensión de VS Code robó el token de un empleado y se llevaron 4.300 repositorios. Qué revisar."
---

**GitHub** publicó el 10 de diciembre [el cierre de la investigación](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/) del ataque que sufrió en mayo. La entrada fue una extensión de VS Code: una versión maliciosa de **Nx Console** se actualizó sola en la notebook de un empleado y le robó el token de GitHub CLI. Con eso, el atacante copió unos **4.300 repositorios internos** y extrajo secretos de 11 de ellos. Ese mismo día, GitHub avisó a los clientes empresariales cuyos datos aparecieron en esos repositorios.

| Qué pasó, según GitHub | Dato |
|---|---|
| Cómo entraron | La extensión Nx Console 18.95.0, para VS Code, robó un token de un empleado |
| Qué se llevaron | Unos 4.300 repositorios internos y secretos de 11 de ellos |
| Datos de clientes | Información operativa y administrativa, con nombres y contactos de trabajo en algunos casos |
| Repositorios de clientes | Sin acceso, según GitHub |
| Contenido | 23 de mayo de 2026 |
| Aviso a clientes | 10 de diciembre de 2026, a cada contacto de seguridad designado |

## ¿Cómo hackearon a GitHub con una extensión de VS Code?

Fue una cadena de credenciales robadas. Según [el análisis de Nx](https://nx.dev/blog/nx-console-v18-95-0-postmortem), el 11 de mayo un atacante publicó versiones maliciosas de paquetes de **TanStack** en npm. Un colaborador de Nx instaló uno de ellos en su máquina, 7 días antes del ataque a GitHub, y el código malicioso se llevó su acceso a GitHub. Con eso, el 18 de mayo el atacante publicó la versión **18.95.0 de Nx Console** en las tiendas de extensiones de VS Code.

Un empleado de GitHub tenía Nx Console instalada con actualización automática. La versión maliciosa llegó sola, tomó su token de GitHub CLI y lo mandó al atacante. GitHub lo resume así en su informe: las herramientas y extensiones del editor *"run with the same access as the developer"*.

```svg
<svg viewBox="0 0 680 250" role="img" aria-label="Cómo llegó el ataque a GitHub, según GitHub y Nx. Primero, el 11 de mayo de 2026, un atacante publicó versiones maliciosas de paquetes de TanStack en npm, que robaron credenciales de quienes los instalaron, entre ellos un colaborador de Nx. Segundo, el 18 de mayo, con esas credenciales publicó una versión maliciosa de la extensión Nx Console, la 18.95.0, para VS Code. Tercero, la extensión se actualizó sola en la notebook de un empleado de GitHub y le robó el token de GitHub CLI. Cuarto, con ese token y otras credenciales, el atacante copió unos 4.300 repositorios internos de GitHub y extrajo secretos de 11. Cada paso usó credenciales robadas en el paso anterior. La marca roja señala el tercer paso.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Hackeo a GitHub: de un paquete de npm a 4.300 repositorios</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según GitHub y Nx. El rojo marca el paso que entró a GitHub.</text>
  <rect x="16" y="66" width="150" height="62" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paquetes de TanStack: npm, 11 de mayo</title></rect>
  <text x="91" y="92" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Paquetes de TanStack</text>
  <text x="91" y="110" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">npm, 11 de mayo</text>
  <path d="M168 97 H178 M173 92 L178 97 L173 102" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="182" y="66" width="150" height="62" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Nx Console 18.95.0: VS Code, 18 de mayo</title></rect>
  <text x="257" y="92" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Nx Console 18.95.0</text>
  <text x="257" y="110" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">VS Code, 18 de mayo</text>
  <path d="M334 97 H344 M339 92 L344 97 L339 102" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="348" y="66" width="150" height="62" rx="6" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Notebook de GitHub: roba el token de CLI</title></rect>
  <text x="423" y="92" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Notebook de GitHub</text>
  <text x="423" y="110" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">roba el token de CLI</text>
  <path d="M500 97 H510 M505 92 L510 97 L505 102" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="514" y="66" width="150" height="62" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>4.300 repositorios: internos de GitHub</title></rect>
  <text x="589" y="92" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">4.300 repositorios</text>
  <text x="589" y="110" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">internos de GitHub</text>
  <text x="20" y="162" class="ch-strong" font-size="11" font-weight="600" fill="currentColor">Cada paso usó credenciales robadas en el paso anterior.</text>
  <text x="20" y="184" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">La versión maliciosa llegó por la actualización automática de la extensión.</text>
  <text x="20" y="204" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">GitHub dice que no hubo acceso a repositorios ni organizaciones de clientes.</text>
  <text x="20" y="236" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: actualización de GitHub del 10 de diciembre y análisis de Nx sobre Nx Console.</text>
</svg>
```

Con el token, el atacante subió flujos de GitHub Actions a repositorios internos que imprimían los secretos disponibles, y después borró esas ejecuciones para no dejar registros. GitHub igual pudo reconstruir qué secretos quedaron expuestos, porque los registros de auditoría guardan qué secretos recibió cada flujo.

## ¿Qué se llevaron de GitHub y qué datos de clientes había?

Unos 4.300 repositorios internos: 3.566 descargados en 1 hora con el token robado, y el resto con credenciales de cuentas automatizadas obtenidas en el camino. En mayo, GitHub había hablado de unos 3.800. Entre el 19 y el 20 de mayo, el atacante usó algunos de esos secretos para consultar la API interna de GitHub y su Slack en busca de más.

Según GitHub, en sus repositorios internos había *"a limited amount of customer-provided information"*: datos de configuración de cuentas, soporte y administración, y en algunos casos nombres y contactos de trabajo. No hubo acceso a los repositorios, organizaciones o cuentas empresariales de los clientes.

Uno de los repositorios copiados tenía la **clave privada con la que GitHub firma las actualizaciones de GitHub Enterprise Server**, la versión que las empresas instalan en sus propios servidores. GitHub la cambió fuera de calendario y, el 26 de mayo, [publicó las instrucciones](https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/) para que cada administrador actualice la clave pública en su instalación.

## ¿Cuánto tardó GitHub en detectar el hackeo?

La detección automática saltó a las 16:45 UTC, unos 85 minutos después del robo del token, según GitHub, por una combinación poco común: ejecuciones de flujos borradas y descargas masivas de repositorios. Pero el token recién se revocó a las 19:58, más de 4 horas y media después del robo. En ese tiempo, el atacante ya había descargado la mayor parte de los repositorios.

Lo que más ayudó después fueron los **tokens señuelo**: credenciales falsas que GitHub deja a propósito y que avisan cuando alguien las usa. Así detectó las consultas a su API y a Slack. Para rotar credenciales sin romper producción, GitHub pausó los despliegues unas 8 horas entre el 20 y el 21 de mayo.

```svg
<svg viewBox="0 0 680 376" role="img" aria-label="Cronología del hackeo a GitHub, según GitHub y Nx, en horas UTC. 18 de mayo de 2026: a las 12:30 se publica la versión maliciosa de Nx Console; a las 15:21 la extensión roba el token de GitHub CLI de un empleado; a las 16:45 salta la detección automática de GitHub; entre las 16:48 y las 17:47 el atacante descarga 3.566 repositorios internos; a las 17:58 entra el equipo de respuesta; a las 19:58 GitHub revoca el token robado. 20 y 21 de mayo: pausa de despliegues de unas 8 horas para rotar credenciales. 23 de mayo: incidente contenido. 10 de diciembre: GitHub avisa a los clientes empresariales con datos expuestos. La marca roja señala el robo del token a las 15:21.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Hackeo a GitHub: del token robado al aviso a los clientes</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Horas del 18 de mayo de 2026, en UTC. El rojo marca el robo del token.</text>
  <path d="M96 74 V314" class="ch-axis" stroke="currentColor" stroke-opacity="0.3" fill="none"/>
  <circle cx="96" cy="74" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>18 de mayo, 12:30 UTC: se publica Nx Console 18.95.0, que estuvo disponible hasta las 13:09, según Nx</title></circle>
  <text x="80" y="78" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">12:30</text>
  <text x="112" y="78" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Se publica la versión maliciosa de Nx Console</text>
  <circle cx="96" cy="104" r="6.5" class="ch-dot-hi ch-mark" fill="#e23a3a"><title>18 de mayo, 15:21 UTC: la extensión roba el token de GitHub CLI del empleado y corren los primeros flujos</title></circle>
  <text x="80" y="108" class="ch-strong" font-size="10.5" text-anchor="end" font-weight="600" fill="currentColor">15:21</text>
  <text x="112" y="108" class="ch-strong" font-size="10.5" font-weight="600" fill="currentColor">La extensión roba el token del empleado de GitHub</text>
  <circle cx="96" cy="134" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>18 de mayo, 16:45 UTC: la detección automática se dispara por borrados de ejecuciones y descargas masivas</title></circle>
  <text x="80" y="138" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">16:45</text>
  <text x="112" y="138" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Salta la detección automática de GitHub</text>
  <circle cx="96" cy="164" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>18 de mayo, 16:48 a 17:47 UTC: el atacante descarga 3.566 repositorios internos</title></circle>
  <text x="80" y="168" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">16:48</text>
  <text x="112" y="168" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Empieza la descarga: 3.566 repositorios en 1 hora</text>
  <circle cx="96" cy="194" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>18 de mayo, 17:58 UTC: el equipo de respuesta toma el caso</title></circle>
  <text x="80" y="198" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">17:58</text>
  <text x="112" y="198" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Entra el equipo de respuesta a incidentes</text>
  <circle cx="96" cy="224" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>18 de mayo, 19:58 UTC: GitHub revoca el token de OAuth robado</title></circle>
  <text x="80" y="228" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">19:58</text>
  <text x="112" y="228" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">GitHub revoca el token robado</text>
  <circle cx="96" cy="254" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>20 y 21 de mayo: GitHub pausa los despliegues unas 8 horas mientras rota credenciales</title></circle>
  <text x="80" y="258" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">20 may</text>
  <text x="112" y="258" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Pausa de despliegues de unas 8 horas para rotar claves</text>
  <circle cx="96" cy="284" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>23 de mayo: GitHub considera contenido el incidente</title></circle>
  <text x="80" y="288" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">23 may</text>
  <text x="112" y="288" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">GitHub da el incidente por contenido</text>
  <circle cx="96" cy="314" r="5" class="ch-dot ch-mark" fill="currentColor" fill-opacity="0.55"><title>10 de diciembre: GitHub notifica a los clientes empresariales afectados</title></circle>
  <text x="80" y="318" class="ch-label" font-size="10.5" text-anchor="end" fill="currentColor" opacity="0.8">10 dic</text>
  <text x="112" y="318" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">GitHub avisa a los clientes con datos expuestos</text>
  <text x="20" y="364" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: actualización de GitHub del 10 de diciembre de 2026 y análisis de Nx.</text>
</svg>
```

## ¿Qué tengo que hacer si mi empresa usa GitHub?

1. **Fijate si el contacto de seguridad de tu organización recibió un aviso de GitHub.** GitHub dice que, si no lo contactó, su revisión no encontró datos asociados a tu cuenta. Si lo recibiste, seguí las indicaciones de ese aviso.
2. **Si administrás GitHub Enterprise Server, comprobá que actualizaste la clave de firma** con las instrucciones del 26 de mayo. Si no se hizo, las próximas actualizaciones van a fallar con el error *"The file provided is not a valid GitHub Enterprise Server package"*. GitHub Enterprise Cloud no necesita ninguna acción.
3. **Si alguien de tu equipo usa Nx Console, confirmá que la 18.95.0 nunca se instaló.** Según Nx, la versión maliciosa estuvo publicada el 18 de mayo entre las 12:30 y las 13:09 UTC, y quien tenía actualización automática en ese momento tiene que considerar la máquina comprometida y cambiar todas las credenciales que había en ella. Las versiones desde la 18.100.0 están limpias.
4. **Tratá las extensiones del editor como dependencias.** Una extensión corre con los mismos permisos que la persona que programa. Conviene tener una lista de extensiones permitidas y revisar qué se actualiza solo, como en [el caso de Vite](/noticia/vite-cve-2026-140097-servidor-desarrollo-explotado), donde los atacantes también van por las credenciales de la máquina del desarrollador.
5. **Fijá las Actions de terceros a un commit exacto**, no a una etiqueta. GitHub lo hizo en unos 1.950 repositorios internos después del ataque. La integración continua es un blanco en sí misma, como mostró [la falla de TeamCity explotada esta semana](/noticia/microsoft-iis-cve-2026-105519-fortimanager-teamcity-pan-os-explotadas).

Si el atacante se llevó un token o una clave de tu empresa por otro camino, el orden para rotarlos está en [la nota sobre Azure API Management](/noticia/azure-api-management-cve-2026-139934-rotar-secretos), y lo que pasa cuando una clave olvidada queda viva, en [el caso de Barracuda](/noticia/barracuda-clave-proveedor-ia-artex-44-horas).

## ¿Qué cambió GitHub después del hackeo?

GitHub detalla las medidas que tomó o está tomando. Varias se pueden copiar en cualquier empresa:

- **Lista de extensiones permitidas** y control de las actualizaciones automáticas de VS Code en las máquinas de sus empleados.
- **Revocación automática de tokens** que se comporten raro, por ejemplo con clonados masivos desde un lugar nuevo. Es el tipo de señal que importa con [los secretos de Entra ID robados a proveedores de IT](/noticia/entra-id-secretos-de-apps-robados-proveedores-it), que se usaron para iniciar sesión desde las direcciones del atacante.
- **Registros de GitHub Actions que no se pueden borrar**, para que el atacante no pueda tapar sus huellas.
- **Apps de Slack limitadas a redes de confianza**, para que un token robado no sirva desde afuera.

Y una lección poco conocida que GitHub deja escrita: desactivar una app de Slack o usar "reinstalar" en su configuración **no cambia su token**. Para rotarlo hay que desinstalar la app del espacio de trabajo y volver a instalarla.

No es el único caso reciente que entra por la cuenta de un desarrollador: [1Password](/noticia/1password-hackeo-github-datos-cuentas-no-bovedas) también fue atacada a partir de la cuenta de GitHub de un empleado. El orden general de prioridades está en [la guía de ciberseguridad para PyMEs de LATAM](/guia/guia-ciberseguridad-pymes-latam-2026).

## ¿Quién puede ignorar el aviso de GitHub?

- **Quien usa GitHub y no recibió un aviso** en el contacto de seguridad de su organización: según GitHub, sus datos no aparecieron en la revisión.
- **Quien usa GitHub Enterprise Cloud**: no necesita cambiar ninguna clave.
- **Quien nunca usó Nx Console**, o la tenía sin actualización automática en la ventana del 18 de mayo.

Lo que no conviene ignorar es la lección de fondo, 7 meses después: el ataque no necesitó romper ninguna defensa de GitHub. Entró por una herramienta que un empleado había instalado para trabajar.

## Preguntas frecuentes sobre el hackeo a GitHub

### ¿Cómo hackearon a GitHub?

Con una versión maliciosa de la extensión Nx Console para VS Code, que se actualizó sola en la notebook de un empleado el 18 de mayo de 2026 y le robó el token de GitHub CLI. Con ese token, el atacante copió unos 4.300 repositorios internos.

### ¿El hackeo a GitHub expuso mis repositorios?

Según GitHub, no. El atacante solo accedió a repositorios internos de GitHub, credenciales internas y su Slack. En esos repositorios internos había datos operativos de algunos clientes empresariales, que fueron avisados el 10 de diciembre.

### ¿Qué tienen que hacer los administradores de GitHub Enterprise Server?

Actualizar la clave pública de firma con las instrucciones que GitHub publicó el 26 de mayo de 2026. Si no lo hacen, las próximas actualizaciones van a fallar la verificación.

### ¿Qué versión de Nx Console era maliciosa?

La 18.95.0, publicada el 18 de mayo de 2026 entre las 12:30 y las 13:09 UTC. Las versiones desde la 18.100.0 están limpias. Quien la tuvo instalada tiene que cambiar todas las credenciales de esa máquina.
