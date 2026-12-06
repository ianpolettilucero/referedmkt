---
title: "Google Chrome dejará de confiar en certificados de CA con clave P-256 desde el 15 de marzo de 2027: cómo revisar tu sitio"
subtitle: Desde el 15 de marzo de 2027, Chrome va a mostrar una advertencia de pantalla completa en los sitios cuyo certificado encadene a una autoridad certificante con clave ECDSA P-256. Según un conteo de ctlogs.dev, esas autoridades firmaron el 27,5% de los certificados nuevos de noviembre. Qué revisar en la cadena y qué pedirle al proveedor.
excerpt: Desde el 15 de marzo de 2027, Chrome bloqueará sitios cuyo certificado venga de una CA con clave P-256. Cómo revisar la cadena y qué pedirle al proveedor.
type: news
section: mundo
status: published
category: hostings-y-cloud
author: ian-poletti-lucero
published: 2026-12-04
updated: 2026-12-06
products: []
meta_title: "Chrome y la CA P-256: qué certificados cambian"
meta_description: "Desde el 15 de marzo de 2027, Chrome bloqueará sitios cuyo certificado venga de una CA con clave P-256. Cómo revisar la cadena y qué pedirle al proveedor."
---

El equipo de seguridad de **Google Chrome** [anunció el 3 de diciembre](https://blog.google/security/keeping-https-connections-safe-in-chrome/) que, *"as of March 15, 2027"*, el navegador piensa dejar de confiar en las claves de autoridades certificantes que usan **ECDSA P-256**, una de las curvas elípticas más usadas en la web. Desde esa fecha, quien visite un sitio cuyo certificado encadene a una de esas autoridades va a ver una advertencia de pantalla completa en lugar de la página.

Lo que cuenta es la clave de la autoridad certificante, la CA, en la cadena del certificado: casi siempre, un certificado intermedio. Que el certificado del propio sitio use una clave P-256 no lo pone bajo esta regla, y es lo más común: según ctlogs.dev, el 50,8% de los certificados nuevos de noviembre tienen esa clave. Quedan **101 días**.

| Si tu certificado | Qué hacer |
|---|---|
| Encadena a una CA con clave P-256 | Conseguir uno nuevo de una CA sin P-256 en la cadena antes del 15 de marzo de 2027 |
| Lo emite y renueva tu hosting o tu CDN | Preguntarle al proveedor qué cadena usa y cuándo la cambia |
| Usa una cadena RSA o P-384 en todas sus CA | Nada por esta regla. Igual conviene revisar la clave propia del sitio |

## ¿Qué anunció Google Chrome sobre los certificados con clave P-256?

El anuncio es corto. Dice que los sitios cuyos certificados encadenan a una CA P-256 *"will need a new certificate to stay trusted by default in Chrome"*, emitido por una CA que no use una clave ECDSA P-256 e idealmente compatible con la suite CNSA 1.0 de la NSA. Chrome dice que ya se comunicó con todas las CA afectadas, pero no publicó la lista.

Agrega dos recomendaciones que son trabajos separados: pasar la clave del propio servidor a algo distinto de P-256, y activar el intercambio de claves híbrido poscuántico **X25519MLKEM768**, que protege el tráfico. Ninguna de las dos resuelve la cadena. El anuncio no dice en qué versiones de Chrome se aplica, si la advertencia se va a poder saltear ni si habrá excepciones para empresas.

```svg
<svg viewBox="0 0 680 270" role="img" aria-label="Cronología del cambio de Chrome sobre las autoridades certificantes con clave ECDSA P-256. 2 de diciembre de 2026: la NSA pide acelerar la migración a criptografía poscuántica por descubrimientos revelados por empresas de IA. 3 de diciembre: Chrome anuncia que dejará de confiar en las claves de autoridades certificantes P-256; Google Trust Services pasa a emitir por defecto certificados con cadena RSA; Let&#x27;s Encrypt recomienda claves P-384 o RSA de 3072 bits; Mozilla no fija fecha propia; y el NCSC británico dice que el descubrimiento es nuevo, válido y distinto de los papers de Anthropic. Hacia el fin de la semana siguiente: Google Trust Services busca dejar de emitir desde las cadenas que desaconseja. 15 de marzo de 2027: Chrome muestra una advertencia de pantalla completa en los sitios cuyo certificado encadene a una autoridad certificante con clave P-256, 101 días después del anuncio. La marca roja señala esa fecha.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Chrome y las CA con clave P-256: del aviso de la NSA al bloqueo</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">El rojo marca la fecha en que Chrome empieza a advertir: quedan 101 días.</text>
  <path d="M110 58 V232" class="ch-axis" stroke="currentColor" stroke-opacity="0.3" fill="none"/>
  <text x="20" y="70" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">2 dic</text>
  <circle cx="110" cy="66" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>2 dic: La NSA pide acelerar la migración por descubrimientos de IA</title></circle>
  <text x="126" y="70" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">La NSA pide acelerar la migración por descubrimientos de IA</text>
  <text x="20" y="96" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">3 dic</text>
  <circle cx="110" cy="92" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>3 dic: Chrome anuncia que dejará de confiar en las CA con clave P-256</title></circle>
  <text x="126" y="96" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Chrome anuncia que dejará de confiar en las CA con clave P-256</text>
  <text x="20" y="122" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">3 dic</text>
  <circle cx="110" cy="118" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>3 dic: Google Trust Services pasa a emitir por defecto cadenas RSA</title></circle>
  <text x="126" y="122" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Google Trust Services pasa a emitir por defecto cadenas RSA</text>
  <text x="20" y="148" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">3 dic</text>
  <circle cx="110" cy="144" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>3 dic: Let's Encrypt recomienda P-384 y RSA 3072; Mozilla, sin fecha propia</title></circle>
  <text x="126" y="148" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Let's Encrypt recomienda P-384 y RSA 3072; Mozilla, sin fecha propia</text>
  <text x="20" y="174" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">3 dic</text>
  <circle cx="110" cy="170" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>3 dic: El NCSC: el descubrimiento es nuevo, válido y distinto de los papers de Anthropic</title></circle>
  <text x="126" y="174" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">El NCSC: el descubrimiento es nuevo, válido y distinto de los papers de Anthropic</text>
  <text x="20" y="200" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">sem. 7 dic</text>
  <circle cx="110" cy="196" r="4.5" class="ch-dot" fill="currentColor" fill-opacity="0.6"><title>sem. 7 dic: Google Trust Services busca dejar de emitir desde las cadenas desaconsejadas</title></circle>
  <text x="126" y="200" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Google Trust Services busca dejar de emitir desde las cadenas desaconsejadas</text>
  <text x="20" y="226" class="ch-strong" font-size="10.5" font-weight="600" fill="currentColor">15 mar 2027</text>
  <circle cx="110" cy="222" r="5" class="ch-dot-hi" fill="#e23a3a"><title>15 mar 2027: Chrome muestra una advertencia de pantalla completa en esos sitios</title></circle>
  <text x="126" y="226" class="ch-strong" font-size="10.5" fill="currentColor">Chrome muestra una advertencia de pantalla completa en esos sitios</text>
  <text x="20" y="260" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: NSA, Chrome, Google Trust Services, Let's Encrypt, Mozilla y The Record. Fechas de 2026 salvo indicación.</text>
</svg>
```

## ¿Cuántos sitios usan certificados de una CA P-256?

No hay una cifra de sitios. La más cercana es la de [ctlogs.dev](https://ctlogs.dev/blog/post-quantum-tls-certificates), un buscador de los registros públicos de certificados: de los 629,3 millones de certificados TLS nuevos de noviembre de 2026, **173,2 millones, el 27,5%**, los firmaron autoridades con clave P-256. Entre los emisores más grandes de ese grupo aparecen Google Trust Services, ZeroSSL, SSL.com y Sectigo.

Hay que leer el número con cuidado. Cuenta certificados, no sitios, y un solo mes de emisión, no todo lo que está en uso. Además mira solo la autoridad que firmó cada certificado, no las que están más arriba en la cadena.

Un caso concreto lo muestra. El intermedio **WE1** de Google Trust Services tiene una clave P-256: lo verificamos con el certificado que Google publica. Un sitio con un certificado de WE1 queda alcanzado aunque la raíz de su cadena, GTS Root R4, tenga una clave P-384. Google Trust Services [anunció el 3 de diciembre](https://status.pki.goog/incidents/VSQyEJ7pzBoGYGBAkbUG) que desaconseja *"highly"* las cadenas que suben a GTS Root R4 y a GlobalSign ECC Root CA R4, que pasó a emitir por defecto certificados RSA bajo GTS R1 y que su objetivo es dejar de emitir desde esas cadenas hacia el final de la semana siguiente: en menos de 2 semanas.

```svg
<svg viewBox="0 0 680 242" role="img" aria-label="Los 629,3 millones de certificados TLS nuevos de noviembre de 2026, según la clave de la autoridad certificante que los firmó, de mayor a menor, según ctlogs.dev: RSA 2048, 35,8%, con emisores como Let&#x27;s Encrypt, Google Trust Services, Amazon y DigiCert; ECDSA P-384, 29,4%, con emisores como Let&#x27;s Encrypt, Amazon, Microsoft y DigiCert; ECDSA P-256, 27,5%, con emisores como Google Trust Services, ZeroSSL, SSL.com y Sectigo; RSA 4096, 6,7%, con emisores como GoDaddy, Microsoft, DigiCert y GlobalSign; RSA 3072, 0,6%, con emisores como Sectigo, ZeroSSL, SSL.com y HARICA. Los 173,2 millones firmados por autoridades con clave ECDSA P-256 son los que alcanza la regla de Chrome. El conteo mira solo la autoridad que firmó cada certificado, no las de más arriba en la cadena. La marca roja señala P-256.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Certificados nuevos de noviembre, según la clave de la CA que los firmó</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según ctlogs.dev. El rojo marca las CA con clave P-256: 173,2 millones de certificados.</text>
  <path d="M142.0 58 V194" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="142" y="209" class="ch-tick" font-size="9.5" fill="currentColor" opacity="0.6">0%</text>
  <path d="M246.5 58 V194" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="246.5" y="209" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">10%</text>
  <path d="M351.0 58 V194" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="351" y="209" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">20%</text>
  <path d="M455.5 58 V194" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="455.5" y="209" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">30%</text>
  <path d="M560.0 58 V194" class="ch-grid" stroke="currentColor" stroke-opacity="0.15" fill="none"/>
  <text x="560" y="209" class="ch-tick" font-size="9.5" text-anchor="middle" fill="currentColor" opacity="0.6">40%</text>
  <text x="132" y="77" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">RSA 2048</text>
  <path d="M142,64 H512.1 A4,4 0 0 1 516.1,68 V78 A4,4 0 0 1 512.1,82 H142 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>RSA 2048: 35,8% de los certificados nuevos de noviembre; entre los emisores más grandes, Let's Encrypt, Google Trust Services, Amazon y DigiCert</title></path>
  <text x="522.1" y="77" class="ch-value" font-size="11" font-weight="600" fill="currentColor">35,8%</text>
  <text x="132" y="103" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">ECDSA P-384</text>
  <path d="M142,90 H445.2 A4,4 0 0 1 449.2,94 V104 A4,4 0 0 1 445.2,108 H142 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>ECDSA P-384: 29,4% de los certificados nuevos de noviembre; entre los emisores más grandes, Let's Encrypt, Amazon, Microsoft y DigiCert</title></path>
  <text x="455.2" y="103" class="ch-value" font-size="11" font-weight="600" fill="currentColor">29,4%</text>
  <text x="132" y="129" class="ch-strong" font-size="11" text-anchor="end" fill="currentColor">ECDSA P-256</text>
  <path d="M142,116 H425.4 A4,4 0 0 1 429.4,120 V130 A4,4 0 0 1 425.4,134 H142 Z" class="ch-bar-hi ch-mark" fill="#e23a3a"><title>ECDSA P-256: 27,5% de los certificados nuevos de noviembre; entre los emisores más grandes, Google Trust Services, ZeroSSL, SSL.com y Sectigo</title></path>
  <text x="435.4" y="129" class="ch-value" font-size="11" font-weight="600" fill="currentColor">27,5%</text>
  <text x="132" y="155" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">RSA 4096</text>
  <path d="M142,142 H208.0 A4,4 0 0 1 212.0,146 V156 A4,4 0 0 1 208.0,160 H142 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>RSA 4096: 6,7% de los certificados nuevos de noviembre; entre los emisores más grandes, GoDaddy, Microsoft, DigiCert y GlobalSign</title></path>
  <text x="218" y="155" class="ch-value" font-size="11" font-weight="600" fill="currentColor">6,7%</text>
  <text x="132" y="181" class="ch-label" font-size="11" text-anchor="end" fill="currentColor" opacity="0.8">RSA 3072</text>
  <path d="M142,168 H144.3 A4,4 0 0 1 148.3,172 V182 A4,4 0 0 1 144.3,186 H142 Z" class="ch-bar ch-mark" fill="currentColor" fill-opacity="0.45"><title>RSA 3072: 0,6% de los certificados nuevos de noviembre; entre los emisores más grandes, Sectigo, ZeroSSL, SSL.com y HARICA</title></path>
  <text x="154.3" y="181" class="ch-value" font-size="11" font-weight="600" fill="currentColor">0,6%</text>
  <text x="20" y="232" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: ctlogs.dev, 629,3 millones de certificados nuevos de noviembre de 2026.</text>
</svg>
```

## ¿Por qué Chrome deja de confiar en P-256 ahora?

El anuncio de Chrome no lo explica: solo habla de una *"increased urgency"* en la migración poscuántica. El contexto es [el aviso de la NSA del 2 de diciembre](/noticia/nsa-criptografia-poscuantica-migrar-ya-descubrimientos-ia), 1 día antes, que pidió acelerar la migración porque empresas de IA revelaron *"recent discoveries that impact the security of some cryptographic systems currently in use"*, sin decir cuáles.

Desde entonces hubo dos datos más. [Mozilla](https://blog.mozilla.org/en/mozilla/post-quantum-transition/), que hace Firefox, escribió que no recibió los detalles, pero entiende que hubo *"a substantial advance in classical cryptanalysis of at least one widely deployed public-key cryptosystem"*, es decir, con computadoras comunes y no cuánticas. Lo trata como una amenaza *"immediate but narrow"* contra blancos de alto valor y por actores con muchos recursos. Y el CTO del NCSC británico, Ollie Whitehouse, dijo a periodistas, según [The Record](https://therecord.media/uk-cryptography-cyber-encryption), que el descubrimiento es *"new"* y *"valid"*, que afecta a *"other algorithms in use"* y que es distinto de los papers sobre retículos que publicó Anthropic. También dijo que *"there is no immediate threat"* y que no espera que los delincuentes comunes puedan explotarlo.

El 5 de diciembre, Anthropic y OpenAI confirmaron en [una declaración conjunta](https://www.anthropic.com/news/joint-statement-cryptography) que sus investigadores encontraron esas debilidades probando modelos todavía no publicados, que no afectan a los estándares poscuánticos de NIST y que no son una amenaza inmediata para el público. Tampoco dijeron qué algoritmos son. Ninguna fuente oficial dijo que el algoritmo afectado sea P-256. Mozilla lo pone en su lista de *"weaker cryptosystems"* y dice que está evaluando medidas para dejarlo en la web, sin fecha propia. Entre los navegadores, Chrome es el que puso una fecha; Mozilla todavía no.

## ¿Cómo sé si el certificado de mi sitio encadena a una CA P-256?

**Desde el navegador.** Hacé clic en el ícono que está al lado de la dirección del sitio, abrí los detalles del certificado y mirá cada certificado de la jerarquía, no solo el del sitio. En la clave pública de cada uno, buscá "P-256", "prime256v1" o "ECDSA de 256 bits".
**Desde una terminal.** Con `openssl`, reemplazando `tudominio.com` por el dominio:

```bash
echo | openssl s_client -connect tudominio.com:443 -servername tudominio.com -showcerts 2>/dev/null \
  | awk '/BEGIN CERT/{c++} c{print > ("cert" c ".pem")}'
for f in cert*.pem; do openssl x509 -in "$f" -noout -subject -text | grep -E "subject=|NIST CURVE|Public-Key:"; done
```

El primer certificado de la salida es el del sitio, y su clave no cuenta para esta regla. Si alguno de los siguientes, los intermedios, dice `NIST CURVE: P-256`, la cadena está alcanzada. El servidor casi nunca manda la raíz: para verla, mirá el emisor del último certificado en el navegador.

**Revisá todos los dominios y subdominios**, y también los que maneja otro, como la tienda, el sistema de turnos o la plataforma de correo masivo. Cada uno puede tener un certificado distinto.

## ¿Qué hago si mi sitio tiene un certificado de una CA P-256?

1. **Si el certificado lo maneja tu hosting o tu CDN**, preguntales qué cadena usan y si van a cambiarla antes del 15 de marzo. Lo más probable es que lo resuelvan con una renovación, pero conviene tenerlo por escrito. Qué parte del certificado le toca al hosting y qué parte te toca a vos está en [la guía de seguridad de WordPress para PyMEs](/guia/seguridad-wordpress-pyme-que-cubre-el-hosting).
2. **Si lo manejás vos**, pedí uno nuevo a una CA sin P-256 en la cadena. Según [Let's Encrypt](https://letsencrypt.org/2026/12/03/crypto-algorithms), sus raíces e intermedios ECDSA usan claves de 384 bits, y sus intermedios RSA, de 2048. Si usás Google Trust Services, una renovación hoy ya sale con la cadena RSA por defecto.
3. **Aprovechá para cambiar la clave del sitio.** Chrome recomienda dejar P-256 también ahí, y Let's Encrypt recomienda pedir ECDSA de 384 bits o RSA de 3072. Según ctlogs.dev, Certbot sigue creando claves P-256 si no se le indica otra cosa: el cambio se hace en la próxima renovación con `--key-type ecdsa --elliptic-curve secp384r1`.
4. **Activá el intercambio de claves híbrido poscuántico** si tu servidor o tu CDN lo soportan. Mozilla pide a los operadores de sitios que lo habiliten, y donde no se pueda, que permitan P-384.
5. **Automatizá la renovación.** Mozilla recomienda el protocolo ACME para poder cambiar de certificado rápido. Es la diferencia entre resolver el próximo cambio con una renovación o con una urgencia.
6. **No lo dejes para marzo.** Si el certificado vence antes, la próxima renovación es el momento natural para cambiarlo.

## ¿Quién puede ignorar el aviso de Chrome sobre P-256?

- **Quien tiene toda la cadena en RSA o P-384.** Es el caso de las cadenas de Let's Encrypt, que es la que usa por defecto, por ejemplo, el SSL gratuito de [Hostinger](/producto/hostinger-business) según [nuestra reseña](/resena/resena-hostinger-wordpress-4-meses). Igual conviene revisar la clave del sitio.
- **Quien solo tiene P-256 en la clave del propio sitio.** No entra en la regla de marzo, aunque Chrome recomienda cambiarla.
- **Los visitantes.** No tienen que hacer nada más que mantener el navegador actualizado.

## ¿Qué hacen Firefox, Let's Encrypt y Cloudflare?

**Firefox** no fijó una fecha. Mozilla dijo que va a coordinar con las CA afectadas antes de anunciar un plan, que el 52% de las conexiones TLS que inicia Firefox ya usan cifrado poscuántico y que va a preferir P-384 por encima de X25519 y P-256 donde no haya intercambio híbrido.

**Let's Encrypt** apunta a ofrecer a principios de febrero de 2027, en unos 2 meses, los Merkle Tree Certificates, el formato que va a permitir certificados poscuánticos en la web. **Cloudflare** adelantó 2 años, de 2029 a 2027, su objetivo de ser [completamente poscuántica](https://blog.cloudflare.com/project-quantum-leap/), y dice que el 73% de las conexiones humanas a su red ya va con cifrado poscuántico. Lo que todavía no cambió son los certificados: según Mozilla, aún no hay autoridades certificantes poscuánticas de confianza pública.

Para una PyME, el orden práctico es: la cadena antes del 15 de marzo, la clave del sitio en la próxima renovación y el intercambio híbrido cuando el proveedor lo ofrezca. Si todavía no sabés qué sitios y certificados tiene la empresa, ese inventario es el primer paso de cualquier plan, como explica [la guía de ciberseguridad para PyMEs de LATAM](/guia/guia-ciberseguridad-pymes-latam-2026). Las opciones de hosting que comparamos están en [la sección de hosting y nube](/productos/hostings-y-cloud).

## Preguntas frecuentes sobre Chrome y los certificados P-256

### ¿Desde cuándo Chrome bloquea los certificados de CA con clave P-256?

Según el anuncio de Chrome del 3 de diciembre de 2026, desde el 15 de marzo de 2027. Ese día, los sitios cuyo certificado encadene a una CA con clave ECDSA P-256 van a mostrar una advertencia de pantalla completa.

### ¿Mi certificado de Let's Encrypt está afectado?

Por esta regla, no: según Let's Encrypt, sus raíces e intermedios ECDSA usan claves de 384 bits y sus intermedios RSA, de 2048. Si la clave de tu sitio es P-256, Chrome y Let's Encrypt recomiendan cambiarla en la próxima renovación.

### ¿Rompieron P-256?

Nadie lo confirmó públicamente. Anthropic y OpenAI, que encontraron las debilidades, no dijeron qué algoritmos son. Mozilla entiende que hubo un avance en el criptoanálisis clásico de al menos un sistema de clave pública muy usado, sin decir cuál, y el NCSC británico dice que no hay una amenaza inmediata.

### ¿Los visitantes de un sitio tienen que hacer algo?

No. El cambio lo tiene que hacer quien administra el sitio. Los visitantes solo necesitan mantener el navegador actualizado.
