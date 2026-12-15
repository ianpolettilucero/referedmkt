---
title: "Ransomware Akira: la Operación Dystopia tumbó más de 300 servidores, pero su sitio de filtraciones siguió publicando"
subtitle: "Policías de una docena de países atacaron el 9 de diciembre la infraestructura de Akira, uno de los ransomware más activos del mundo: un detenido en Rumania, más de 300 servidores y dominios caídos y 3 millones de euros incautados. Europol estima que cobró 355 millones de euros. En América Latina, su sitio de filtraciones publicó 65 víctimas."
excerpt: "La policía tumbó más de 300 servidores del ransomware Akira, que cobró 355 millones de euros. Qué cayó, qué sigue activo, cómo entra Akira y qué revisar en tu empresa."
type: news
section: mundo
status: published
category: backup-y-recuperacion
author: ian-poletti-lucero
published: 2026-12-15
updated: 2026-12-15
products: []
meta_title: "Ransomware Akira: qué cayó y qué sigue activo"
meta_description: "La Operación Dystopia tumbó más de 300 servidores del ransomware Akira, que cobró 355 millones de euros. Qué cayó, qué sigue, cómo entra y qué revisar."
---

El 9 de diciembre, policías y fiscales de una docena de países atacaron al mismo tiempo la infraestructura de **Akira**, uno de los grupos de ransomware más activos del mundo. Lo anunciaron [Europol](https://www.europol.europa.eu/media-press/newsroom/news/ransomware-group-akira-targeted-in-global-operation), [Eurojust](https://www.eurojust.europa.eu/news/targeted-action-against-akira-global-ransomware-threat) y el [Departamento de Justicia de Estados Unidos](https://www.justice.gov/opa/pr/us-and-foreign-partners-disrupt-one-worlds-largest-ransomware-networks), que la llamó **Operación Dystopia**; Eurojust y el Departamento de Justicia lo hicieron el 14 de diciembre. Es, según Europol, la primera acción coordinada a gran escala contra Akira.

| Qué dejó la Operación Dystopia | Dato | Fuente |
|---|---|---|
| Detenidos | 1, en Rumania: un proveedor de servidores para delincuentes que, según Europol, probablemente armó buena parte de la infraestructura de Akira | Europol |
| Servidores y dominios | Más de 300 incautados o fuera de servicio, en 25 países | Europol |
| Dinero incautado | Más de 3 millones de euros en criptomonedas y efectivo | Europol |
| Rescates recuperados | Unos 3 millones de dólares en USDT, ya pagados por víctimas | Departamento de Justicia |
| Posibles víctimas avisadas de que eran blanco | Más de 1.650 desde noviembre de 2025 | Departamento de Justicia |
| Países | Finlandia, Francia, Alemania, Italia, Japón, Países Bajos, Polonia, Rumania, Suecia, Suiza, Reino Unido y Estados Unidos; Singapur también figura entre los participantes | Europol |

La pregunta para una empresa de la región no es si Akira cayó, sino si sigue siendo un riesgo y por dónde entra. Las dos respuestas están abajo.

## ¿Qué es Akira y cuánto cobró?

Akira apareció en marzo de 2023. Según Europol, extorsionó unos **355 millones de euros** en todo el mundo y tiene identificadas más de 12.000 empresas víctimas. El Departamento de Justicia habla de al menos 1.830 ataques confirmados solo en Estados Unidos y de más de 400 millones de dólares en rescates.

El dato que más llama la atención es la aceleración. De esos 355 millones, unos **224 millones** son posteriores a septiembre de 2025. Akira cobró más en sus últimos 15 meses que en los 30 anteriores.

```svg
<svg viewBox="0 0 680 172" role="img" aria-label="Rescates cobrados por el ransomware Akira, según Europol. Desde septiembre de 2025 hasta la operación de diciembre de 2026, unos 15 meses: unos 224 millones de euros. Desde marzo de 2023 hasta agosto de 2025, unos 30 meses: unos 131 millones, que es la diferencia con el total estimado de 355 millones. Akira cobró más en el último año y medio que en los dos años y medio anteriores. La marca roja señala el período desde septiembre de 2025.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Akira cobró más en 15 meses que en los 30 anteriores</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Rescates estimados por Europol, en millones de euros. Total: 355.</text>
  <path d="M190.0 58 V124" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="190" y="139" class="ch-tick" font-size="9.5" fill="currentColor" opacity="0.6">0</text>
  <path d="M248.0 58 V124" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="248" y="139" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">50</text>
  <path d="M306.0 58 V124" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="306" y="139" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">100</text>
  <path d="M364.0 58 V124" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="364" y="139" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">150</text>
  <path d="M422.0 58 V124" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="422" y="139" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">200</text>
  <path d="M480.0 58 V124" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="480" y="139" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">250</text>
  <text x="180" y="77" class="ch-strong" font-size="11" text-anchor="end" fill="currentColor">Desde sep. de 2025</text>
  <path d="M190,64 H445.8 A4,4 0 0 1 449.8,68 V78 A4,4 0 0 1 445.8,82 H190 Z" class="ch-bar-hi ch-mark" fill="#e23a3a"><title>Septiembre de 2025 a diciembre de 2026: unos 224 millones de euros, en unos 15 meses</title></path>
  <text x="455.8" y="77" class="ch-value" font-size="11" font-weight="600" fill="currentColor">224 millones de euros</text>
  <text x="180" y="107" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">Marzo 2023 a agosto 2025</text>
  <path d="M190,94 H338.0 A4,4 0 0 1 342.0,98 V108 A4,4 0 0 1 338.0,112 H190 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Marzo de 2023 a agosto de 2025: unos 131 millones de euros, en unos 30 meses</title></path>
  <text x="348" y="107" class="ch-value" font-size="11" font-weight="600" fill="currentColor">131 millones de euros</text>
  <text x="20" y="162" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: comunicado de Europol sobre la operación. El tramo anterior es la diferencia con el total.</text>
</svg>
```

Europol describe un grupo que funciona casi como una empresa. A diferencia de la mayoría de los ransomware, que alquilan su programa a afiliados a cambio de una parte del rescate, en Akira *"members are hired, vetted, and assigned specific roles"*. Hay un núcleo que elige a las víctimas y negocia, técnicos que mantienen el programa y buscan formas de entrar, y negociadores entrenados para presionar según lo que cada víctima puede pagar. Europol cree que el grupo está en Rusia, y el Departamento de Justicia dice que lo dirigen exlíderes de Conti, otro ransomware que se disolvió en 2022.

## ¿Akira atacó empresas de América Latina?

Sí, aunque su foco fue Estados Unidos. Según [ransomware.live](https://www.ransomware.live/group/akira), que registra lo que los grupos publican en sus sitios de filtraciones, Akira expuso **1.709 víctimas** desde abril de 2023, consultado el 15 de diciembre. De ellas, **65** son de América Latina. Brasil encabeza la lista con 22, seguido por Argentina y México con 9 cada uno. La más reciente de la región es un laboratorio de salud de Perú, publicado el 1 de diciembre.

```svg
<svg viewBox="0 0 680 346" role="img" aria-label="Víctimas de América Latina publicadas en el sitio de filtraciones del ransomware Akira, según ransomware.live, consultado el 15 de diciembre de 2026: Brasil, 22; Argentina, 9; México, 9; Chile, 6; Perú, 5, la última el 1 de diciembre de 2026; Colombia, 4; Panamá, 3; Ecuador, 2; y Uruguay, Venezuela, Guatemala, Nicaragua y Puerto Rico, 1 cada uno. En total, 65 de 1.709 publicaciones desde abril de 2023. En general, el grupo publica a las víctimas que no pagan, así que el total real es mayor. La marca roja señala a Brasil.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Akira en América Latina: víctimas publicadas por país</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">65 de 1.709 publicaciones de su sitio de filtraciones. El rojo marca a Brasil.</text>
  <path d="M160.0 58 V298" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="160" y="313" class="ch-tick" font-size="9.5" fill="currentColor" opacity="0.6">0</text>
  <path d="M240.0 58 V298" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="240" y="313" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">5</text>
  <path d="M320.0 58 V298" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="320" y="313" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">10</text>
  <path d="M400.0 58 V298" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="400" y="313" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">15</text>
  <path d="M480.0 58 V298" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="480" y="313" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">20</text>
  <path d="M560.0 58 V298" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="560" y="313" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">25</text>
  <text x="150" y="77" class="ch-strong" font-size="11" text-anchor="end" fill="currentColor">Brasil</text>
  <path d="M160,64 H508.0 A4,4 0 0 1 512.0,68 V78 A4,4 0 0 1 508.0,82 H160 Z" class="ch-bar-hi ch-mark" fill="#e23a3a"><title>Brasil: 22 publicaciones en el sitio de filtraciones de Akira</title></path>
  <text x="518" y="77" class="ch-value" font-size="11" font-weight="600" fill="currentColor">22</text>
  <text x="150" y="103" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">Argentina</text>
  <path d="M160,90 H300.0 A4,4 0 0 1 304.0,94 V104 A4,4 0 0 1 300.0,108 H160 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Argentina: 9 publicaciones</title></path>
  <text x="310" y="103" class="ch-value" font-size="11" font-weight="600" fill="currentColor">9</text>
  <text x="150" y="129" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">México</text>
  <path d="M160,116 H300.0 A4,4 0 0 1 304.0,120 V130 A4,4 0 0 1 300.0,134 H160 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>México: 9 publicaciones</title></path>
  <text x="310" y="129" class="ch-value" font-size="11" font-weight="600" fill="currentColor">9</text>
  <text x="150" y="155" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">Chile</text>
  <path d="M160,142 H252.0 A4,4 0 0 1 256.0,146 V156 A4,4 0 0 1 252.0,160 H160 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Chile: 6 publicaciones</title></path>
  <text x="262" y="155" class="ch-value" font-size="11" font-weight="600" fill="currentColor">6</text>
  <text x="150" y="181" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">Perú</text>
  <path d="M160,168 H236.0 A4,4 0 0 1 240.0,172 V182 A4,4 0 0 1 236.0,186 H160 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Perú: 5 publicaciones, la última el 1 de diciembre de 2026</title></path>
  <text x="246" y="181" class="ch-value" font-size="11" font-weight="600" fill="currentColor">5</text>
  <text x="150" y="207" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">Colombia</text>
  <path d="M160,194 H220.0 A4,4 0 0 1 224.0,198 V208 A4,4 0 0 1 220.0,212 H160 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Colombia: 4 publicaciones</title></path>
  <text x="230" y="207" class="ch-value" font-size="11" font-weight="600" fill="currentColor">4</text>
  <text x="150" y="233" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">Panamá</text>
  <path d="M160,220 H204.0 A4,4 0 0 1 208.0,224 V234 A4,4 0 0 1 204.0,238 H160 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Panamá: 3 publicaciones</title></path>
  <text x="214" y="233" class="ch-value" font-size="11" font-weight="600" fill="currentColor">3</text>
  <text x="150" y="259" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">Ecuador</text>
  <path d="M160,246 H188.0 A4,4 0 0 1 192.0,250 V260 A4,4 0 0 1 188.0,264 H160 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Ecuador: 2 publicaciones</title></path>
  <text x="198" y="259" class="ch-value" font-size="11" font-weight="600" fill="currentColor">2</text>
  <text x="150" y="285" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">Otros 5 países</text>
  <path d="M160,272 H236.0 A4,4 0 0 1 240.0,276 V286 A4,4 0 0 1 236.0,290 H160 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>Uruguay, Venezuela, Guatemala, Nicaragua y Puerto Rico: 1 publicación cada uno</title></path>
  <text x="246" y="285" class="ch-value" font-size="11" font-weight="600" fill="currentColor">5</text>
  <text x="20" y="336" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: ransomware.live, consultado el 15 de diciembre de 2026. Solo cuenta las víctimas publicadas.</text>
</svg>
```

Ese número subestima el alcance real: en el sitio de filtraciones suelen aparecer las víctimas que no pagaron, no todas las atacadas. Europol dice además que **menos del 20%** de las víctimas denunció el ataque a la policía. Los sectores más repetidos en la región son la industria, los servicios profesionales, la tecnología y la agroindustria.

## ¿Se terminó Akira con la Operación Dystopia?

No. La operación golpeó la infraestructura y el dinero, pero no hubo detenciones del núcleo del grupo, que según Europol estaría en Rusia. Y según los datos de ransomware.live, el sitio de filtraciones de Akira **siguió publicando víctimas nuevas** después del 9 de diciembre: registró 9 entre el 10 y el 14, la última el 14 a las 13:29 UTC. Una de las dos direcciones conocidas del sitio figura fuera de servicio y la otra, activa.

La historia del grupo también sugiere cautela. Según el Departamento de Justicia, quienes están detrás de Akira ya usaron antes otras marcas, como Conti, Karakurt y Royal. Cuando una marca cae, la gente detrás suele reaparecer con otro nombre.

## ¿Cómo entra Akira y cómo lo freno en mi empresa?

El aviso conjunto [#StopRansomware sobre Akira](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-109a), de CISA y el FBI, actualizado en noviembre de 2025, describe las puertas que usa:

- **VPN sin MFA.** Es la entrada más citada: equipos Cisco con fallas conocidas, como CVE-2020-3259 y CVE-2023-20269, y **SonicWall** con CVE-2024-40766 o con credenciales robadas.
- **Escritorio remoto expuesto a internet** y credenciales válidas compradas o adivinadas.
- **Servidores de backup Veeam sin parches**, con CVE-2023-27532 y CVE-2024-40711.
- **Correos de phishing dirigidos** a empleados.

Una vez adentro, crean cuentas de administrador nuevas, en algunos casos con el nombre `itadm`, usan herramientas legítimas como AnyDesk para moverse y, según el aviso, en algunos casos se llevaron los datos en poco más de 2 horas desde que entraron.

Lo que conviene revisar esta semana:

1. **Que la VPN tenga MFA para todos los usuarios**, sin excepciones heredadas. Cómo hacerlo en pocos días está en [la guía para configurar MFA en una PyME](/guia/configurar-mfa-pyme-fin-de-semana). Si tenés SonicWall, revisá también [la falla de su VPN con SAML](/noticia/sonicwall-cve-2026-19868-ssl-vpn-saml-mfa) y si tu equipo es de [los modelos Gen 6 que ya no reciben parches](/noticia/sonicwall-gen-6-sin-parches-tz350-tz400-tz500-tz600).
2. **Que el escritorio remoto no esté expuesto a internet.** Las alternativas están en [la guía de acceso remoto sin VPN](/guia/acceso-remoto-seguro-sin-vpn).
3. **Que el servidor de backup esté actualizado y fuera del alcance de una cuenta de dominio robada.** Según el aviso, Akira usa Veeam para entrar y para sacar credenciales, y un backup comprometido deja a la empresa sin forma de recuperarse sin pagar. Los ataques a [otras consolas de backup este mes](/noticia/veeam-service-provider-console-acronis-cpanel-backup-explotadas) muestran que no es un caso aislado. Al menos una copia tiene que estar desconectada o ser inmutable.
4. **Que no haya cuentas de administrador nuevas que nadie pidió**, y que AnyDesk u otras herramientas de acceso remoto no aparezcan en equipos donde no se usan.
5. **Si sufriste un ataque, denuncialo.** Europol pide a todas las víctimas que lo hagan: la información de cada caso es lo que permitió llegar a esta operación. En la región, el canal es la policía y el equipo nacional de respuesta a incidentes de cada país.

El orden general de prioridades está en [la guía de ciberseguridad para PyMEs de LATAM](/guia/guia-ciberseguridad-pymes-latam-2026), y las opciones de respaldo que comparamos, en [la sección de backup y recuperación](/productos/backup-y-recuperacion).

## Preguntas frecuentes sobre la caída del ransomware Akira

### ¿Qué fue la Operación Dystopia?

La acción coordinada del 9 de diciembre de 2026 contra el ransomware Akira, con policías y fiscales de una docena de países, Europol y Eurojust. Dejó un detenido en Rumania, más de 300 servidores y dominios incautados o fuera de servicio y más de 3 millones de euros incautados.

### ¿Akira dejó de funcionar?

No del todo. Según ransomware.live, su sitio de filtraciones publicó 9 víctimas nuevas entre el 10 y el 14 de diciembre, después de la operación. El núcleo del grupo, que según Europol estaría en Rusia, no fue detenido.

### ¿Cuánto dinero cobró el ransomware Akira?

Europol estima unos 355 millones de euros desde marzo de 2023, de los cuales unos 224 millones son posteriores a septiembre de 2025. El Departamento de Justicia de Estados Unidos habla de más de 400 millones de dólares.

### ¿Cómo entra el ransomware Akira a una empresa?

Según el aviso de CISA y el FBI, sobre todo por VPN sin MFA, con fallas conocidas de Cisco y SonicWall o con credenciales robadas, por escritorio remoto expuesto, por servidores Veeam sin parches y por phishing dirigido.
