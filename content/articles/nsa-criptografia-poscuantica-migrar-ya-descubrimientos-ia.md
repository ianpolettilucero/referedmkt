---
title: "La NSA pide migrar ya a la criptografía poscuántica por descubrimientos de IA: qué se sabe y qué hacer"
subtitle: La NSA pidió el 2 de diciembre acelerar "inmediatamente" la migración a criptografía poscuántica, porque empresas de IA revelaron descubrimientos que afectan a parte de la criptografía en uso. No dijo cuáles. El mismo día, la NSA, CISA y la oficina de ciberseguridad de la Casa Blanca aclararon que no es una amenaza inmediata. Qué se sabe, qué no y qué conviene revisar en una empresa.
excerpt: La NSA pidió acelerar la migración a criptografía poscuántica por hallazgos de IA que no detalló. Qué se sabe, qué no y qué revisar en tu empresa.
type: news
section: mundo
status: published
category: fundamentos-y-educacion
author: ian-poletti-lucero
published: 2026-12-03
updated: 2026-12-06
products: []
meta_title: "NSA y criptografía poscuántica: qué cambia"
meta_description: "La NSA pidió acelerar la migración a criptografía poscuántica por hallazgos de IA que no detalló. Qué se sabe, qué no y qué revisar en tu empresa."
---

La **NSA**, la agencia de inteligencia de señales de Estados Unidos, publicó el 2 de diciembre [un comunicado](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) que pide a los dueños, operadores y proveedores de sus sistemas de seguridad nacional *"immediately accelerate the transition to post-quantum cryptography"*. El motivo es nuevo: empresas de IA de frontera, dice la agencia, revelaron al gobierno *"recent discoveries that impact the security of some cryptographic systems currently in use"*.

El mismo día, la Oficina del Director Nacional de Ciberseguridad, la NSA y CISA firmaron [una declaración conjunta](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) que baja el tono: esos avances *"do not present an immediate and widespread threat"*. Y ese mismo día, ocho empresas, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle, [respaldaron la guía del gobierno](https://openai.com/index/joint-statement-post-quantum-cryptography/) y pidieron pasar a los estándares poscuánticos de NIST *"as soon as possible"*.

| Pregunta | Respuesta | Fuente |
|---|---|---|
| ¿Qué se descubrió? | No se dijo | NSA y declaración conjunta |
| ¿Qué algoritmos afecta? | No se dijo: habla de *"some cryptography currently in use"* | Declaración conjunta |
| ¿Qué empresas lo revelaron? | Anthropic y OpenAI, según su declaración del 5 de diciembre | Declaración de Anthropic y OpenAI |
| ¿Es una amenaza inmediata? | No, según el gobierno de Estados Unidos | Declaración conjunta |
| ¿A quién obliga el pedido de la NSA? | A los sistemas de seguridad nacional de Estados Unidos y sus proveedores | NSA |
| ¿Qué piden las ocho empresas? | Migrar a los estándares de NIST lo antes posible | Declaración de la industria |

**Actualización del 6 de diciembre:** Anthropic y OpenAI confirmaron el 5 de diciembre, en [una declaración conjunta](https://www.anthropic.com/news/joint-statement-cryptography), que sus investigadores encontraron por separado, probando modelos todavía no publicados, debilidades en *"some of the cryptography that protects the internet"*, y que son los descubrimientos a los que se refirió el gobierno el 2 de diciembre. Según las dos empresas, las debilidades están en la matemática de base, no afectan a los estándares poscuánticos de NIST, no son una amenaza inmediata para el público y no tienen relación con los papers de Anthropic sobre retículos. No dijeron qué algoritmos son.

**Actualización del 4 de diciembre:** el CTO del NCSC británico, Ollie Whitehouse, dijo a periodistas el 3 de diciembre, según [The Record](https://therecord.media/uk-cryptography-cyber-encryption), que el descubrimiento es *"new"* y *"valid"*, que afecta a *"other algorithms in use"* y que es distinto de los papers de Anthropic. También dijo que *"there is no immediate threat"*. Ese mismo día, [Mozilla](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) escribió que entiende que hubo *"a substantial advance in classical cryptanalysis of at least one widely deployed public-key cryptosystem"*, y Google Chrome anunció que desde el 15 de marzo de 2027 dejará de confiar en las autoridades certificantes con clave P-256. Qué cambia eso para los sitios web está en [la nota sobre Chrome y los certificados P-256](/noticia/chrome-p-256-certificados-ca-15-marzo-2027).

## ¿Qué anunciaron la NSA y CISA sobre la criptografía y la IA?

Las dos declaraciones usan una palabra poco habitual en un documento oficial: hablan de empresas de *"SI"*, por *superintelligence*, superinteligencia. Según la declaración conjunta, los modelos más avanzados de empresas estadounidenses *"demonstrated the capability to solve some of the most complex and previously unsolved problems in the field of mathematics"*, y eso tiene consecuencias para la criptografía que protege las comunicaciones y la infraestructura digital.

La NSA va más lejos en el tono. Dice que esos descubrimientos, sumados a la preocupación que ya existía por la computación cuántica, son *"a significant threat to cryptographic systems protecting sensitive information"*, y que los adversarios *"are already collecting encrypted information to decrypt once the capabilities become available"*. Para los sistemas de seguridad nacional, pide:

- Inventariar dónde se usan algoritmos de clave pública, firmas digitales y validación de firmware.
- Priorizar firmas de firmware y raíces de confianza de hardware resistentes a la computación cuántica, porque *"may be difficult or impossible to update after acquisition"*.
- Exigir la suite de algoritmos CNSA 2.0 en las compras nuevas.
- Planear el reemplazo del equipamiento que no pueda migrar.
- Diseñar sistemas con agilidad criptográfica, con procesador y memoria suficientes para cambiar de algoritmo.

```svg
<svg viewBox="0 0 680 296" role="img" aria-label="Cronología del aviso sobre criptografía poscuántica. Agosto de 2024: NIST publica los estándares poscuánticos ML-KEM, ML-DSA y SLH-DSA. Junio de 2026: Estados Unidos firma la orden ejecutiva 14412 para acelerar la transición. 16 de noviembre de 2026: Anthropic comparte con un grupo de criptógrafos sus resultados sobre criptografía basada en retículos. 30 de noviembre: Anthropic publica cuatro papers y el Grupo de Revisión de Incidentes Criptográficos, CIRG, publica su evaluación inicial. 1 de diciembre: el NCSC británico y Cloudflare dicen que el trabajo no afecta a ML-KEM ni a ML-DSA tal como están desplegados. 2 de diciembre: la NSA pide a los sistemas de seguridad nacional acelerar ya la migración por descubrimientos revelados por empresas de IA; la Oficina del Director Nacional de Ciberseguridad, la NSA y CISA dicen que esos avances no son una amenaza inmediata ni generalizada; y ocho empresas, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle, respaldan la guía del gobierno. La marca roja señala el aviso de la NSA.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Criptografía poscuántica: del estándar al aviso de la NSA</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">El rojo marca el pedido de la NSA de acelerar la migración.</text>
  <path d="M96 58 V258" class="ch-axis" stroke="currentColor" stroke-opacity="0.3" fill="none"/>
  <text x="20" y="70" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">ago 2024</text>
  <circle cx="96" cy="66" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>ago 2024: NIST publica ML-KEM, ML-DSA y SLH-DSA, los estándares poscuánticos</title></circle>
  <text x="112" y="70" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">NIST publica ML-KEM, ML-DSA y SLH-DSA, los estándares poscuánticos</text>
  <text x="20" y="96" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">jun 2026</text>
  <circle cx="96" cy="92" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>jun 2026: EE.UU. firma la orden ejecutiva 14412 para acelerar la transición</title></circle>
  <text x="112" y="96" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">EE.UU. firma la orden ejecutiva 14412 para acelerar la transición</text>
  <text x="20" y="122" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">16 nov</text>
  <circle cx="96" cy="118" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>16 nov: Anthropic comparte sus resultados sobre retículos con criptógrafos</title></circle>
  <text x="112" y="122" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Anthropic comparte sus resultados sobre retículos con criptógrafos</text>
  <text x="20" y="148" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">30 nov</text>
  <circle cx="96" cy="144" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>30 nov: Anthropic publica cuatro papers; el CIRG da su evaluación inicial</title></circle>
  <text x="112" y="148" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Anthropic publica cuatro papers; el CIRG da su evaluación inicial</text>
  <text x="20" y="174" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">1 dic</text>
  <circle cx="96" cy="170" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>1 dic: El NCSC británico y Cloudflare: no afecta a ML-KEM ni ML-DSA desplegados</title></circle>
  <text x="112" y="174" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">El NCSC británico y Cloudflare: no afecta a ML-KEM ni ML-DSA desplegados</text>
  <text x="20" y="200" class="ch-strong" font-size="10.5" font-weight="600" fill="currentColor">2 dic</text>
  <circle cx="96" cy="196" r="5" class="ch-dot-hi" fill="#e23a3a"><title>2 dic: La NSA pide acelerar ya la migración por descubrimientos de IA</title></circle>
  <text x="112" y="200" class="ch-strong" font-size="10.5" fill="currentColor">La NSA pide acelerar ya la migración por descubrimientos de IA</text>
  <text x="20" y="226" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">2 dic</text>
  <circle cx="96" cy="222" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>2 dic: ONCD, NSA y CISA: no es una amenaza inmediata ni generalizada</title></circle>
  <text x="112" y="226" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">ONCD, NSA y CISA: no es una amenaza inmediata ni generalizada</text>
  <text x="20" y="252" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">2 dic</text>
  <circle cx="96" cy="248" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>2 dic: Ocho empresas, de Amazon a Oracle, respaldan la guía del gobierno</title></circle>
  <text x="112" y="252" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Ocho empresas, de Amazon a Oracle, respaldan la guía del gobierno</text>
  <text x="20" y="286" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: NSA, CISA, CIRG, NCSC, Cloudflare y la declaración conjunta de las ocho empresas.</text>
</svg>
```

La declaración conjunta recuerda que Estados Unidos ya había firmado en junio la orden ejecutiva 14412, *"Securing the Nation Against Advanced Cryptographic Attacks"*, para acelerar la transición. Los estándares a los que se migra existen desde hace más de 2 años: [NIST publicó ML-KEM, ML-DSA y SLH-DSA](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards) el 13 de agosto de 2024.

## ¿El aviso de la NSA tiene que ver con los papers de Anthropic sobre ML-KEM?

Según el NCSC británico, no: la actualización de arriba tiene el detalle. 2 días antes del aviso, el 30 de noviembre, Anthropic, una de las ocho firmantes, [publicó cuatro papers](https://github.com/anthropics/formal-math/tree/main/lattices) con resultados matemáticos sobre criptografía basada en retículos, la familia en la que se apoyan ML-KEM, para intercambiar claves, y ML-DSA, para firmar. Ninguna de las dos declaraciones del gobierno de Estados Unidos dice si se refiere a esos trabajos.

Lo que sí está evaluado son los papers. El principal describe un algoritmo cuántico contra ciertos problemas de retículos modulares. El [Grupo de Revisión de Incidentes Criptográficos](https://cirg.org/statements/1/) (CIRG), un grupo de criptógrafos que recibió los resultados el 16 de noviembre y tuvo 14 días para revisarlos antes de la publicación, concluyó que contra ML-KEM y ML-DSA el ataque *"requires vastly more computation than the best previously known attacks"*, que ya estaban fuera de alcance, y que su escala es *"galactic"*. Además necesita una computadora cuántica de gran escala. El grupo también recoge que, según Anthropic, no hubo mejoras en los ataques clásicos, los que corren en computadoras comunes, contra ningún sistema de retículos de uso masivo.

```svg
<svg viewBox="0 0 680 366" role="img" aria-label="Dos anuncios distintos que conviene no mezclar. Primero, lo que anunció el gobierno de Estados Unidos el 2 de diciembre de 2026: empresas de IA revelaron descubrimientos que afectan a parte de la criptografía en uso; no dijo cuáles son, qué algoritmos afectan ni qué empresas los revelaron; según la Oficina del Director Nacional de Ciberseguridad, la NSA y CISA, no son una amenaza inmediata ni generalizada; y la NSA pide acelerar ya la migración en los sistemas de seguridad nacional. Segundo, lo que publicó Anthropic el 30 de noviembre: un algoritmo cuántico contra problemas de retículos modulares, la base matemática de ML-KEM y ML-DSA; según el CIRG, necesita una computadora cuántica de gran escala y un costo que llama galáctico; y según el NCSC británico y Cloudflare, no afecta a los estándares desplegados. Las declaraciones del gobierno de Estados Unidos no dicen si se refieren a esos papers; el NCSC británico dijo después que son cosas distintas. La marca roja señala el anuncio del gobierno, el que deja preguntas abiertas.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Criptografía e IA: dos anuncios que conviene no mezclar</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">El rojo marca el anuncio que deja las preguntas abiertas.</text>
  <rect x="16" y="58" width="648" height="124" rx="8" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>El gobierno de EE.UU., 2 de diciembre</title></rect>
  <text x="32" y="82" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">El gobierno de EE.UU., 2 de diciembre</text>
  <text x="32" y="104" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Empresas de IA revelaron descubrimientos que afectan a parte de la criptografía en uso.</text>
  <text x="32" y="123" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">No dijo cuáles son, qué algoritmos afectan ni qué empresas los revelaron.</text>
  <text x="32" y="142" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">ONCD, NSA y CISA: no son una amenaza inmediata ni generalizada.</text>
  <text x="32" y="161" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">La NSA pide acelerar ya la migración en los sistemas de seguridad nacional.</text>
  <text x="20" y="206" class="ch-strong" font-size="11" font-weight="600" fill="currentColor">Las declaraciones de EE.UU. no lo aclaran; el NCSC dice que son cosas distintas.</text>
  <rect x="16" y="222" width="648" height="106" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Anthropic, 30 de noviembre</title></rect>
  <text x="32" y="246" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Anthropic, 30 de noviembre</text>
  <text x="32" y="268" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Un algoritmo cuántico contra los retículos modulares, la base de ML-KEM y ML-DSA.</text>
  <text x="32" y="287" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Según el CIRG, pide una computadora cuántica de gran escala y un costo "galáctico".</text>
  <text x="32" y="306" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Según el NCSC británico y Cloudflare, no afecta a los estándares desplegados.</text>
  <text x="20" y="352" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: NSA, CISA, CIRG, NCSC y Cloudflare, entre el 30 de noviembre y el 2 de diciembre de 2026.</text>
</svg>
```

El [NCSC británico](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research) dijo el 1 de diciembre que el trabajo *"does not represent a threat to the standardised and deployed lattice-based post-quantum cryptography algorithms ML-KEM and ML-DSA"*, y que su consejo a las organizaciones *"remains unchanged"*. [Cloudflare](https://blog.cloudflare.com/pq-is-still-safe/) llegó a la misma conclusión el mismo día: la investigación *"does not impact the security of deployed cryptosystems"*.

## ¿Por qué la NSA apura la migración si no hay una amenaza inmediata?

Por dos razones que no dependen de qué se descubrió.

La primera es el robo diferido, lo que en inglés se llama *harvest now, decrypt later*: un adversario copia hoy tráfico cifrado y espera a tener con qué descifrarlo. La NSA lo da por hecho. Para la información que tiene que seguir siendo secreta durante años, como contratos, historias clínicas, diseños o datos personales, migrar después no protege las copias que ya se llevaron.

La segunda es que lo que más expuesto queda frente a una computadora cuántica no son los algoritmos nuevos, sino los viejos. Cloudflare lo explica así: es mucho más probable que una computadora cuántica rompa las curvas elípticas y RSA, los algoritmos de clave pública de las últimas décadas, antes que los retículos. El CIRG lo dice con otras palabras: demorar la transición *"would prolong reliance on existing systems that can be broken with far fewer quantum resources than this new attack requires"*.

## ¿Le toca a mi empresa el pedido de la NSA?

Formalmente, no. La orden inmediata de la NSA es para los sistemas de seguridad nacional de Estados Unidos y sus proveedores, no para empresas de otros países.

En la práctica, sí, por dos caminos. Las ocho empresas que firmaron hacen los navegadores, los sistemas operativos, las nubes y las redes de distribución que usa casi cualquier empresa de la región, y se comprometieron a apoyar el cambio *"across the internet"*. Buena parte de la migración va a llegar con sus actualizaciones. Y si tu empresa le vende a gobiernos, bancos o proveedores de infraestructura crítica de Estados Unidos, esas exigencias van a bajar por la cadena de compras.

## ¿Qué hago en mi empresa ante el aviso de la NSA sobre criptografía poscuántica?

1. **No cambies nada por pánico.** El gobierno de Estados Unidos dice que no hay una amenaza inmediata, y nada de lo publicado obliga a cambiar contraseñas ni a revocar certificados hoy. Desconfiá de quien venda productos "a prueba de cuántica" con este aviso como argumento.
2. **Mantené actualizados navegadores, sistemas operativos y servidores.** El intercambio de claves poscuántico llega con las actualizaciones: Cloudflare empezó a migrar hace 7 años y dice que el **73%** del tráfico humano que pasa por su red ya va cifrado así.
3. **Hacé el inventario que pide la NSA**, a la escala de tu empresa: dónde usás criptografía de clave pública. Las respuestas típicas son la VPN, los certificados del sitio web y del correo, las conexiones SSH a servidores, la firma de software y el firmware de equipos como firewalls. El [glosario para PyMEs](/guia/glosario-ciberseguridad-pymes) explica los términos.
4. **Preguntale a cada proveedor qué soporte tiene y cuándo.** Es el paso que la NSA llama *"Verify vendor PQC readiness"*. Importa sobre todo en la [VPN y el acceso remoto](/productos/vpn-y-acceso-remoto), y en los servicios que guardan o transportan datos sensibles. Si estás eligiendo cómo dar acceso remoto, sumalo a la lista de [la guía de acceso remoto seguro](/guia/acceso-remoto-seguro-sin-vpn).
5. **En las compras de equipos que duran años, pedí agilidad criptográfica.** Un firewall o un equipo industrial que no se puede actualizar a algoritmos nuevos va a haber que reemplazarlo. La NSA lo advierte para el firmware y las raíces de confianza del hardware.
6. **Empezá por los datos que tienen que seguir secretos más tiempo.** Son los que expone el robo diferido.
7. **Si configurás criptografía vos mismo**, seguí el consejo del CIRG: el nivel de seguridad más alto que cada sistema soporte, esquemas híbridos que combinen algoritmos con bases matemáticas distintas, y diseños que permitan cambiar un algoritmo rápido.

## ¿Qué cambia que la IA ataque la matemática de la criptografía?

Que la IA ya no solo encuentra fallas en el software, como pasó con [los agentes que encontraron el zero-day de MONAI Label](/noticia/monai-label-cve-2026-133968-agentes-ia-zero-day) o con [la falla del kernel de Linux que usaron los agentes de OpenAI](/noticia/kernel-linux-cve-2026-53362-agentes-openai): ahora también ataca la matemática sobre la que se construye la criptografía. Cloudflare lo resume así: la IA *"doesn't change whether a cryptographic system is secure. It changes how quickly we understand its exact security level"*.

Para una empresa, la lección es la misma que con el software: hay que poder cambiar rápido. Un sistema diseñado para reemplazar un algoritmo sin rehacerlo todo resiste un descubrimiento como este. Uno que no, depende de que el descubrimiento llegue tarde. Mientras tanto, el cifrado bien diseñado sigue haciendo su trabajo, como mostró [el hackeo a 1Password](/noticia/1password-hackeo-github-datos-cuentas-no-bovedas), donde el atacante entró a sistemas internos de la empresa y no pudo leer las bóvedas.

## Preguntas frecuentes sobre la NSA y la criptografía poscuántica

### ¿Rompieron RSA con inteligencia artificial?

No hay ninguna confirmación de eso. Las declaraciones oficiales hablan de descubrimientos que afectan a *"some cryptography currently in use"*, sin decir cuál, y aclaran que no son una amenaza inmediata ni generalizada. Mozilla entiende que se trata de un avance en el criptoanálisis clásico de al menos un sistema de clave pública muy usado, sin decir cuál.

### ¿Los papers de Anthropic rompen ML-KEM o ML-DSA?

No. Según el CIRG, el NCSC británico y Cloudflare, el ataque que describen necesita una computadora cuántica de gran escala y mucho más cómputo que los ataques que ya se conocían, y no afecta a los estándares tal como están desplegados.

### ¿Qué es la criptografía poscuántica?

Son algoritmos diseñados para resistir ataques de computadoras cuánticas. Los estándares de NIST, publicados en agosto de 2024, son ML-KEM, para intercambiar claves, y ML-DSA y SLH-DSA, para firmas digitales.

### ¿Hay un plazo para migrar a la criptografía poscuántica?

Para los sistemas de seguridad nacional de Estados Unidos, la NSA pide empezar de inmediato. Para el resto de las empresas, este aviso no fija una fecha: el plazo lo van a marcar los proveedores y los clientes que lo exijan. Para los sitios web hay una fecha concreta: Chrome dejará de confiar en las autoridades certificantes con clave P-256 desde el 15 de marzo de 2027.
