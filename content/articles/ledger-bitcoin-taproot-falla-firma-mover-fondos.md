---
title: "Ledger: una falla de firma expone claves privadas de cuentas Bitcoin Taproot y de 7 apps más"
subtitle: "Ledger pide actualizar y mover los fondos de las cuentas Taproot (bc1p) que enviaron bitcoin con su app anterior a la 2.6.0. La causa es un sesgo en el azar de su kit de desarrollo, que también afecta a Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi y Solar. La frase de recuperación no está comprometida."
excerpt: "Una falla en el kit de Ledger expone claves de cuentas Bitcoin Taproot y de 7 apps. Cómo saber si te toca, por qué actualizar no alcanza y en qué orden mover los fondos."
type: news
status: published
category: fundamentos-y-educacion
author: ian-poletti-lucero
published: 2026-12-13
updated: 2026-12-16
products: []
meta_title: "Ledger Taproot: actualizar y mover los fondos"
meta_description: "Una falla de Ledger expone claves privadas de cuentas Bitcoin Taproot (bc1p) y de 7 apps más. Cómo saber si te toca y en qué orden actualizar y mover fondos."
---

**Ledger**, el fabricante de billeteras físicas de criptomonedas, publicó el 11 de diciembre un [aviso de seguridad para Bitcoin Taproot](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot) que pide algo poco habitual: no solo actualizar, sino **mover los fondos**. Si enviaste bitcoin desde una cuenta Taproot, con direcciones que empiezan con `bc1p`, usando la app de Bitcoin anterior a la **2.6.0**, *"your whole account may be at risk"*. El mismo día, en [las notas de Ledger OS](https://support.ledger.com/article/360014980580-zd), sumó otras 7 apps afectadas por el mismo origen.

La frase de recuperación de 24 palabras **no está afectada**. Lo que está en riesgo son las claves de las cuentas que ya firmaron transacciones con las versiones vulnerables.

**Actualización del 16 de diciembre:** Ledger publicó su [informe técnico](https://www.ledger.com/blog-os-randomness-signatures-technical-report): el error estaba en una función de Ledger OS, `cx_bn_rng()`, que devolvía números cuyos 6 bits más bajos eran siempre iguales. Y un estudio académico recuperó 678 claves privadas de Bitcoin Taproot con un patrón parecido, que guardaban casi todo el dinero de las claves que encontró. Ni el estudio ni Ledger dicen que esas claves sean de dispositivos Ledger. Los detalles están más abajo.

| Si tenés | Qué hacer |
|---|---|
| Cuenta Bitcoin Taproot (`bc1p`) que envió bitcoin con la app anterior a la 2.6.0 | Actualizar la app de Bitcoin a la 2.6.0 y después mover toda la cuenta |
| Ledger Nano S, el modelo original, con fondos en Taproot | Mover ya los fondos a una cuenta Native SegWit (`bc1q`) |
| Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi o Solar | Actualizar Ledger OS, reinstalar las apps y mover los fondos de direcciones con muchas firmas |
| Cuentas `bc1q`, que empiezan con 3 o Legacy | Nada urgente: no están en riesgo |
| Taproot que solo recibió bitcoin | Nada urgente: no está en riesgo |

## ¿Qué falla tienen los dispositivos Ledger y por qué expone claves privadas?

Para firmar una transacción, algunos esquemas de firma necesitan un número aleatorio nuevo cada vez. Según Ledger, el chip seguro del dispositivo genera bien ese azar, pero una función de su kit de desarrollo, el código común que usan las apps para firmar, lo convertía al rango necesario de forma **apenas sesgada**. Ledger lo describe como un problema en *"a randomness API of the Ledger SDK"*. En su informe técnico precisó que la función, `cx_bn_rng()`, está en Ledger OS y devolvía valores cuyos *"6 lowest bits were always 000001"*: al armar el número, dejaba en cero una parte que tendría que haber llenado con azar.

Un sesgo chico parece inofensivo, pero cada firma queda publicada para siempre en la cadena de bloques. Con suficientes firmas de la misma clave, ese sesgo alcanza para calcular la clave privada. Ledger no dio un número de cuántas firmas hacen falta.

```svg
<svg viewBox="0 0 680 260" role="img" aria-label="Por qué la falla de Ledger expone claves privadas, según Ledger. Primero, el chip seguro del dispositivo genera un número aleatorio, y ese generador no es la causa. Segundo, el kit de desarrollo de Ledger convierte ese número al rango que pide cada firma, y ahí los valores quedan apenas sesgados. Tercero, cada firma queda publicada para siempre en la cadena de bloques. Cuarto, con suficientes firmas de la misma clave, el sesgo alcanza para calcular la clave privada. Por eso actualizar no protege una cuenta que ya firmó: hay que mover los fondos a una clave nueva. La marca roja señala el segundo paso, el que corrige la actualización.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Ledger: de un número apenas sesgado a una clave privada expuesta</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según Ledger. El rojo marca el paso que corrige la actualización.</text>
  <rect x="16" y="66" width="150" height="62" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Chip seguro: genera el azar: bien</title></rect>
  <text x="91" y="92" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Chip seguro</text>
  <text x="91" y="110" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">genera el azar: bien</text>
  <path d="M168 97 H178 M173 92 L178 97 L173 102" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="182" y="66" width="150" height="62" rx="6" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Kit de Ledger: lo convierte sesgado</title></rect>
  <text x="257" y="92" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Kit de Ledger</text>
  <text x="257" y="110" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">lo convierte sesgado</text>
  <path d="M334 97 H344 M339 92 L344 97 L339 102" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="348" y="66" width="150" height="62" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Cada firma: queda pública</title></rect>
  <text x="423" y="92" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Cada firma</text>
  <text x="423" y="110" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">queda pública</text>
  <path d="M500 97 H510 M505 92 L510 97 L505 102" class="ch-arrow" stroke="currentColor" stroke-opacity="0.5" fill="none"/>
  <rect x="514" y="66" width="150" height="62" rx="6" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Muchas firmas: revelan la clave</title></rect>
  <text x="589" y="92" class="ch-strong" font-size="11" text-anchor="middle" font-weight="600" fill="currentColor">Muchas firmas</text>
  <text x="589" y="110" class="ch-label" font-size="10.5" text-anchor="middle" fill="currentColor" opacity="0.8">revelan la clave</text>
  <text x="20" y="162" class="ch-strong" font-size="11" font-weight="600" fill="currentColor">La actualización corrige las firmas nuevas, no las que ya están en la cadena de bloques.</text>
  <text x="20" y="184" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Por eso Ledger pide actualizar primero y después mover los fondos a una clave nueva.</text>
  <text x="20" y="204" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">La frase de recuperación de 24 palabras no está afectada.</text>
  <text x="20" y="246" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: notas de Ledger OS y guía de Ledger sobre Bitcoin Taproot, 11 de diciembre de 2026.</text>
</svg>
```

Por eso el orden importa. La actualización corrige las firmas que se hagan desde ahora, pero no borra las que ya están en la cadena: una clave que firmó con la versión vulnerable sigue expuesta. La única protección es llevar los fondos a una clave nueva. Es otra falla en la forma de usar la criptografía, en la línea de las que motivaron [el pedido de la NSA de migrar a algoritmos poscuánticos](/noticia/nsa-criptografia-poscuantica-migrar-ya-descubrimientos-ia) hace 11 días y [el cambio de Chrome con los certificados P-256](/noticia/chrome-p-256-certificados-ca-15-marzo-2027): el algoritmo puede estar bien y la implementación, no.

## ¿A quién afecta la falla de Ledger?

En Bitcoin, el riesgo se limita a las **cuentas Taproot** que **enviaron** bitcoin con la app anterior a la 2.6.0. Taproot es el formato de direcciones que empiezan con `bc1p`, activo en la red de Bitcoin desde noviembre de 2021, hace 5 años. Ledger aclara que no están en riesgo las cuentas Native SegWit (`bc1q`), las SegWit que empiezan con 3, las Legacy, ni las Taproot que solo recibieron. Saber qué tipo de cuenta tenés lleva un par de minutos en Ledger Wallet, según la guía de la empresa.

Además, las notas de Ledger OS de diciembre listan como afectadas las apps de **Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi y Solar**. Ahí la indicación es mover los fondos si firmaste muchas transacciones desde la misma dirección.

```svg
<svg viewBox="0 0 680 330" role="img" aria-label="Qué cuentas de Ledger están en riesgo y cuáles no, según Ledger. En riesgo: las cuentas Bitcoin Taproot, con direcciones que empiezan con bc1p, que enviaron bitcoin con la app de Bitcoin anterior a la 2.6.0, y en ese caso toda la cuenta; y las direcciones que firmaron muchas transacciones con alguna de las apps Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi o Solar. No están en riesgo: la frase de recuperación de 24 palabras, las cuentas Native SegWit, que empiezan con bc1q, las SegWit que empiezan con 3, las Legacy, y las cuentas Taproot que solo recibieron bitcoin. La marca roja señala el bloque en riesgo.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Ledger: qué cuentas están en riesgo y cuáles no</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según Ledger. El rojo marca lo que hay que mover después de actualizar.</text>
  <rect x="16" y="58" width="648" height="105" rx="8" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>En riesgo: actualizar y después mover los fondos</title></rect>
  <text x="32" y="82" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">En riesgo: actualizar y después mover los fondos</text>
  <text x="32" y="104" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Cuentas Bitcoin Taproot (bc1p) que enviaron con la app de Bitcoin anterior a la 2.6.0: toda la cuenta.</text>
  <text x="32" y="123" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Direcciones con muchas firmas en Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi o Solar.</text>
  <text x="32" y="142" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Una cuenta que ya firmó sigue expuesta aunque se actualice.</text>
  <rect x="16" y="177" width="648" height="124" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>No están en riesgo</title></rect>
  <text x="32" y="201" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">No están en riesgo</text>
  <text x="32" y="223" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">La frase de recuperación de 24 palabras.</text>
  <text x="32" y="242" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Cuentas Native SegWit (bc1q), SegWit (empiezan con 3) y Legacy.</text>
  <text x="32" y="261" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Cuentas Taproot que solo recibieron bitcoin.</text>
  <text x="32" y="280" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Igual conviene actualizar Ledger OS y las apps.</text>
  <text x="20" y="322" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: guía de Ledger sobre Bitcoin Taproot y notas de Ledger OS, 11 de diciembre de 2026.</text>
</svg>
```

Los modelos con instrucciones de actualización son Nano S Plus, Nano X, Nano Gen5, Flex y Stax. Las notas confirman, por ejemplo, Ledger OS 2.8.2 para Nano X y 1.7.2 para Nano S Plus, publicadas el 11 de diciembre. El Nano S original tiene una instrucción distinta, que se explica abajo.

## ¿Ya están robando con la falla de Ledger?

Hay señales, pero sin cifras firmes. Según [The Hacker News](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html), Ledger dijo haber encontrado alrededor de 1 BTC en transacciones *"consistent with potential exploitation"*, y dos empresas externas hablan de bastante más: una cuenta cientos de direcciones Taproot vaciadas. El aviso público que disparó todo lo hizo Robert Clarke, cofundador de Satflow, que contó haber ayudado durante varios días a personas cuyas cuentas Taproot se habían vaciado. Según la cronología del informe de Ledger, Clarke le escribió el 10 de diciembre a las 20:00, hora de Europa central, lo publicó en X a las 23:32, y Ledger emitió su primer aviso unas 11 horas después.

No pudimos ver la publicación de Ledger con esas cifras, y la cadena de bloques no muestra qué dispositivo firmó cada transacción: los conteos externos se basan en patrones de retiro y en reportes de los dueños. Lo que sí está confirmado en las páginas de Ledger es la indicación de mover los fondos *"today"*.

El 11 de diciembre, seis investigadores de instituciones alemanas publicaron [un estudio](https://arxiv.org/abs/2612.18307), aceptado en la conferencia NDSS 2027, que analizó más de 10.000 millones de firmas digitales. Recuperaron 410.566 claves privadas que guardaban unos 6,6 millones de dólares, casi todo en **678 claves de Bitcoin Taproot**, con el 98% de los fondos. Según The Hacker News, los números de un solo uso de esas firmas tenían los 6 bits más bajos fijos, como el error que describe Ledger, pero ni el estudio ni Ledger vinculan esas claves con sus dispositivos. Los investigadores dicen que no usaron ni publicaron las claves.

## ¿Qué hago si tengo un Ledger con Bitcoin Taproot?

La guía de Ledger da los pasos en este orden, y el orden importa:

1. **Actualizá la app de Bitcoin a la 2.6.0 desde Ledger Wallet.** Si para eso hace falta actualizar Ledger OS, hacelo primero y confirmá en la pantalla del dispositivo que la actualización es auténtica.
2. **Recién después, mové los fondos Taproot.** Lo recomendado es una frase de recuperación nueva, generada en el dispositivo ya actualizado. Como mínimo, otra cuenta de Bitcoin o una dirección `bc1q`. Ledger aclara que pasarlos a la siguiente dirección de la misma cuenta Taproot **no alcanza**.
3. **Verificá siempre la dirección de destino en la pantalla del dispositivo**, no solo en la computadora.
4. **Si tenés un Nano S original**, mové ya los fondos Taproot a una cuenta Native SegWit (`bc1q`), con una comisión alta para que se confirme rápido, y no vuelvas a usar Taproot en esa cuenta.
5. **Si tenés Ordinals, Inscriptions o Runes**, movelos primero a una frase de recuperación nueva con una billetera que los soporte, y después el resto del bitcoin. Ledger advierte que, si no, se pueden perder para siempre.
6. **Dejá de reutilizar direcciones.** Ledger recomienda no hacerlo, porque cada reutilización suma firmas sobre la misma clave.

## ¿Qué hago si uso Kaspa, Qtum u otra de las 7 apps afectadas en Ledger?

Según las notas de Ledger OS: instalá la actualización de Ledger OS y verificala en la pantalla del dispositivo, reinstalá las apps y comprobá que cada una quede en la última versión. Si firmaste muchas transacciones desde la misma dirección con alguna de las apps afectadas, mové esos fondos a una cuenta nueva creada **después** de actualizar.

Si una empresa guarda parte de su tesorería en criptomonedas con un Ledger, este es un caso para revisar hoy, con quien tenga acceso al dispositivo y a la frase de recuperación.

## ¿Cómo evito las estafas que van a aprovechar el aviso de Ledger?

Un aviso que pide mover fondos con urgencia es el mejor anzuelo para una estafa. Ledger lo deja escrito en sus notas: *"Ledger will never DM you, send you an update link or ask for your 24 words."* Las actualizaciones se instalan solo desde Ledger Wallet.

- **Nadie legítimo te va a pedir la frase de recuperación.** Ni Ledger, ni soporte, ni una página que prometa "verificar" tu cuenta.
- **Desconfiá de mensajes que te apuren** con un enlace para actualizar o mover fondos, aunque usen el logo de Ledger. La urgencia es el recurso de casi todo engaño, como en [el phishing de EvilTokens con el código de dispositivo de Microsoft 365](/noticia/eviltokens-microsoft-365-phishing-codigo-de-dispositivo). Las campañas que copian a empresas conocidas, como [FaceStealer con reuniones falsas de Zoom y Teams](/noticia/facestealer-fbi-zoom-teams-falsos-corea-del-norte), apuntan justamente a quienes tienen criptomonedas.
- **Comprá los dispositivos en canales oficiales.** En su página de problemas abiertos, Ledger mantiene desde octubre, hace 2 meses, una investigación por pérdidas de fondos de clientes del sudeste asiático que compraron a un revendedor, y pidió a quienes le compraron en los últimos 90 días que no configuren el equipo.

El robo más grande de criptomonedas que cubrimos, [el hackeo a Binance](/noticia/hackeo-binance-6300-millones-tradertraitor-devops), empezó por la notebook comprometida de un ingeniero, no por una falla de la cadena de bloques: la seguridad de las criptomonedas casi siempre se rompe alrededor, no en el centro.

## ¿Quién puede ignorar el aviso de Ledger?

- **Quien no tiene un Ledger.** Es una falla del kit de desarrollo de Ledger, no de Bitcoin ni de Taproot en general.
- **Quien solo usa cuentas `bc1q`, SegWit que empiezan con 3 o Legacy**, sin las 7 apps afectadas. Igual conviene actualizar Ledger OS.
- **Quien tiene Taproot pero nunca envió bitcoin desde esa cuenta.** Ledger dice que las cuentas que solo recibieron no están en riesgo.

Como en [el incidente de 1Password](/noticia/1password-hackeo-github-datos-cuentas-no-bovedas), lo que se protegió bien —acá, la frase de recuperación— no alcanza si la clave ya quedó expuesta por otro lado. El orden general de prioridades está en [la guía de ciberseguridad para PyMEs de LATAM](/guia/guia-ciberseguridad-pymes-latam-2026).

## Preguntas frecuentes sobre la falla de Ledger con Bitcoin Taproot

### ¿Qué versión de la app de Bitcoin de Ledger corrige la falla de Taproot?

La 2.6.0, publicada el 12 de noviembre de 2026; en el Nano S original, la equivalente salió el 11 de diciembre. Hay que instalarla desde Ledger Wallet y, después, mover los fondos de las cuentas Taproot que enviaron bitcoin con una versión anterior.

### ¿Mi frase de recuperación de Ledger está comprometida?

No. Ledger dice que la frase de recuperación de 24 palabras no está afectada. Lo que puede quedar expuesto es la clave de una cuenta que ya firmó con la versión vulnerable.

### ¿Alcanza con actualizar mi Ledger?

No, si la cuenta ya firmó transacciones con la versión vulnerable. Las firmas viejas siguen públicas en la cadena de bloques, así que hay que mover los fondos a una clave nueva.

### ¿Cómo sé si mi cuenta de Bitcoin en Ledger es Taproot?

Por la dirección: las cuentas Taproot tienen direcciones que empiezan con `bc1p`. Las que empiezan con `bc1q`, con 3 o con 1 no están afectadas.
