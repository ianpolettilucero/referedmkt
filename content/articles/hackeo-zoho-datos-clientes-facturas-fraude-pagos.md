---
title: "Hackeo a Zoho: copiaron contactos, facturas y renovaciones de clientes tras engañar a dos empleados"
subtitle: Zoho confirmó el 30 de diciembre que un atacante engañó a 2 empleados de atención al cliente y copió el registro que la empresa lleva de sus clientes, con facturas, pagos y fechas de renovación. Las contraseñas y los datos guardados en las aplicaciones no se tocaron, pero los datos copiados sirven para un fraude de pagos creíble.
excerpt: Zoho confirmó que copiaron datos de facturación de sus clientes tras engañar a dos empleados. Qué se llevaron, qué no, y cómo evitar el fraude de pagos que sigue.
type: news
section: mundo
status: published
category: email-y-antiphishing
author: ian-poletti-lucero
published: 2026-12-31
updated: 2026-12-31
products: []
meta_title: "Hackeo a Zoho: qué datos de clientes copiaron"
meta_description: "Zoho confirmó que copiaron datos de facturación de clientes tras engañar a 2 empleados. Qué se llevaron, qué no y cómo frenar el fraude de pagos que sigue."
---

**Zoho**, la empresa de software de gestión detrás de Zoho CRM, Zoho Books y Zoho Mail, publicó el 30 de diciembre [un aviso de seguridad](https://www.zoho.com/blog/general/security-notice.html), actualizado el 31: un atacante engañó a **2 empleados** de atención al cliente en Estados Unidos, que le entregaron sus credenciales de Zoho, y con ese acceso copió el registro que la empresa lleva de sus clientes. Ahí están los contactos, los productos contratados y el detalle de suscripciones, renovaciones, facturas, pagos y contratos.

Según Zoho, las contraseñas y los tokens de las cuentas no se tocaron, y tampoco los datos que cada empresa guarda en sus aplicaciones: el atacante se llevó lo que Zoho sabe de sus clientes, no lo que los clientes guardan en Zoho. El riesgo que advierte la propia empresa es otro: con esos datos, un estafador puede escribir o llamar citando una factura o una fecha de renovación real y pedir un pago a otra cuenta.

| Si tu empresa | Qué hacer |
|---|---|
| Es cliente de Zoho | Avisar hoy a finanzas y a quien administra la cuenta, y no aceptar cambios de cuenta bancaria o de medio de pago sin verificar por un canal conocido |
| Recibe un pedido de pago que menciona Zoho | Ignorarlo y confirmar por los canales de contacto de Zoho que ya tenías, no por los del mensaje |
| Usa productos de ManageEngine u otra marca de Zoho Corp | Nada por este incidente: están en sistemas separados, según Zoho y ManageEngine |

## ¿Qué pasó en el hackeo a Zoho?

Lo que contó Zoho en su aviso, firmado por Peter Balaji: dos empleados de Estados Unidos, *"both in customer-facing roles"*, cayeron en un ataque de ingeniería social y le dieron al atacante sus credenciales de Zoho. Con ese acceso, el atacante copió *"Zoho's records of our customer interactions"*. Esos empleados, aclara, no tenían acceso a los datos que los clientes guardan en las aplicaciones. Zoho dice que aseguró las dos cuentas, que revisa si hubo otra actividad inusual, que avisó a las fuerzas de seguridad de Estados Unidos y que está notificando directamente a los clientes afectados.

Es el mismo punto de entrada que en [el hackeo a 1Password](/noticia/hackeo-1password-entrevista-trabajo-falsa-github-24-minutos), donde un falso reclutador engañó a un desarrollador: en los dos casos, la puerta fue una persona engañada, no una falla del producto. Y se parece a lo que pasó con [Ivanti ITSM y ClickDimensions](/noticia/ivanti-itsm-clickdimensions-credenciales-clientes-microsoft-365): el problema de un proveedor termina siendo un riesgo para sus clientes.

## ¿Qué datos de clientes de Zoho se copiaron y cuáles no?

Según el aviso, lo que pudo quedar expuesto es:

- El nombre, el cargo, el correo, el teléfono, el nombre y la dirección de la empresa.
- El detalle de la suscripción a Zoho, las renovaciones, las facturas, los pagos y los contratos.
- Los registros de los contactos con los equipos de ventas y de soporte de Zoho.

Y lo que Zoho dice que no se tocó: los datos guardados en las aplicaciones, como los contactos de un CRM, los correos o la contabilidad, y las credenciales, *"like password hashes or tokens"*. El aviso no detalla qué incluye el registro de pagos. [ManageEngine publicó su propio aviso](https://www.manageengine.com/blog/general/manageengine-customers-are-not-affected-by-the-zoho-security-incident.html) para confirmar que ni la empresa ni sus clientes fueron afectados.

```svg
<svg viewBox="0 0 680 316" role="img" aria-label="Qué datos copió el atacante en el hackeo a Zoho y cuáles no, según el aviso de Zoho del 30 de diciembre de 2026. Copiados: nombre, cargo, correo, teléfono, empresa y dirección de los clientes; los detalles de su suscripción, renovaciones, facturas, pagos y contratos; y los registros de sus contactos con ventas y soporte. No tocados: los datos que los clientes guardan en las aplicaciones de Zoho; las credenciales, como hashes de contraseñas y tokens; y los clientes de ManageEngine y de las otras marcas de Zoho Corp, que están en sistemas separados. La marca roja señala lo copiado.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Hackeo a Zoho: qué datos de clientes copiaron y cuáles no</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Según el aviso de Zoho del 30 de diciembre. El rojo marca lo que el atacante se llevó.</text>
  <rect x="16" y="58" width="648" height="105" rx="8" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Copiado: el registro que Zoho lleva de cada cliente: Nombre, cargo, correo, teléfono, empresa y dirección. Suscripción, renovaciones, facturas, pagos y contratos. Los registros de cada contacto con ventas y soporte.</title></rect>
  <text x="32" y="82" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Copiado: el registro que Zoho lleva de cada cliente</text>
  <text x="32" y="104" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Nombre, cargo, correo, teléfono, empresa y dirección.</text>
  <text x="32" y="123" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Suscripción, renovaciones, facturas, pagos y contratos.</text>
  <text x="32" y="142" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Los registros de cada contacto con ventas y soporte.</text>
  <rect x="16" y="177" width="648" height="105" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>No tocado, según Zoho: Los datos que cada empresa guarda en sus aplicaciones: CRM, correo, contabilidad. Las credenciales: hashes de contraseñas y tokens. Los clientes de ManageEngine y de las otras marcas de Zoho Corp.</title></rect>
  <text x="32" y="201" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">No tocado, según Zoho</text>
  <text x="32" y="223" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Los datos que cada empresa guarda en sus aplicaciones: CRM, correo, contabilidad.</text>
  <text x="32" y="242" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Las credenciales: hashes de contraseñas y tokens.</text>
  <text x="32" y="261" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Los clientes de ManageEngine y de las otras marcas de Zoho Corp.</text>
  <text x="20" y="306" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuentes: aviso de seguridad de Zoho del 30 de diciembre de 2026 y aviso de ManageEngine.</text>
</svg>
```

## ¿Para qué sirven los datos robados a Zoho?

Para que un pedido de pago falso parezca verdadero. El aviso lo dice sin vueltas: *"a fake email or call may mention your real invoice or renewal date and ask you to make a payment"*. Y agrega que el estafador puede hacerse pasar por otro, *"such as a supplier or a colleague"*, usando lo que sabe de la empresa.

Es el esquema que el FBI llama BEC, el [fraude del correo corporativo](/guia/glosario-ciberseguridad-pymes): sin malware, solo un mensaje convincente que desvía un pago. Según [el informe anual 2025 del IC3](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf), el centro de denuncias del FBI, el BEC dejó **24.768 denuncias y USD 3.047 millones** en pérdidas solo ese año: un 16% más de denuncias y un 10% más de plata que en 2024, cuando fueron USD 2.770 millones. Son unos **USD 123.000 por denuncia**, en promedio, y más de USD 8.700 millones en los últimos 3 años. En la región también llegan denuncias: entre los 20 países de afuera de Estados Unidos con más denunciantes ante el IC3 en 2025, por todo tipo de delito, están Brasil, con 2.686; Colombia, con 2.222, y México, con 1.654.

Pasó lo mismo con [el hackeo al W3C](/noticia/nu-html-checker-cve-2026-161211-hackeo-w3c-glpi-carel-boss-explotadas), del 19 de diciembre: el atacante pasó 32 horas recorriendo los sistemas y buscó en el correo robado términos de pagos y bancos, y el W3C les pidió a sus contactos confirmar por teléfono cualquier pedido de cambio de datos bancarios.

```svg
<svg viewBox="0 0 680 410" role="img" aria-label="Cómo pasa el hackeo a Zoho de la intrusión al fraude, en 5 pasos. Uno: engañan con ingeniería social a 2 empleados de atención al cliente de Zoho en Estados Unidos. Dos: los empleados entregan su usuario y contraseña de Zoho; ninguno tenía acceso a los datos que guardan los clientes. Tres: el atacante copia el registro de clientes, con contactos, facturas, renovaciones, pagos y contratos. Cuatro: llega a un cliente un correo o una llamada que cita su factura o su renovación real y pide pagar a otra cuenta, cambiar el medio de pago o aprobar un inicio de sesión. Cinco: se frena verificando por un canal conocido antes de pagar. Los pasos 1 a 3 los describe Zoho; el 4 es el riesgo que advierte Zoho; el 5, su recomendación. La marca roja señala el paso 4.">
  <text x="20" y="24" class="ch-title" font-size="13" font-weight="650" fill="currentColor">Hackeo a Zoho: de la intrusión al fraude de pagos</text>
  <text x="20" y="43" class="ch-sub" font-size="11" fill="currentColor" opacity="0.8">Pasos 1 a 3, según Zoho; 4 y 5, el riesgo y la defensa que advierte. El rojo marca el riesgo.</text>
  <rect x="16" y="60" width="648" height="50" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 1: Engañan a 2 empleados de Zoho en Estados Unidos. Ingeniería social contra personal de atención al cliente.</title></rect>
  <text x="40" y="90" class="ch-strong" font-size="15" text-anchor="middle" font-weight="650" fill="currentColor">1</text>
  <text x="64" y="81" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Engañan a 2 empleados de Zoho en Estados Unidos</text>
  <text x="64" y="99" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Ingeniería social contra personal de atención al cliente.</text>
  <path d="M340 112 V123" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <path d="M335 120 L340 125 L345 120" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <rect x="16" y="126" width="648" height="50" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 2: Los empleados entregan su usuario y contraseña de Zoho. Ninguno tenía acceso a los datos guardados por los clientes.</title></rect>
  <text x="40" y="156" class="ch-strong" font-size="15" text-anchor="middle" font-weight="650" fill="currentColor">2</text>
  <text x="64" y="147" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Los empleados entregan su usuario y contraseña de Zoho</text>
  <text x="64" y="165" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Ninguno tenía acceso a los datos guardados por los clientes.</text>
  <path d="M340 178 V189" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <path d="M335 186 L340 191 L345 186" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <rect x="16" y="192" width="648" height="50" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 3: El atacante copia el registro de clientes. Contactos, facturas, renovaciones, pagos y contratos.</title></rect>
  <text x="40" y="222" class="ch-strong" font-size="15" text-anchor="middle" font-weight="650" fill="currentColor">3</text>
  <text x="64" y="213" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">El atacante copia el registro de clientes</text>
  <text x="64" y="231" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Contactos, facturas, renovaciones, pagos y contratos.</text>
  <path d="M340 244 V255" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <path d="M335 252 L340 257 L345 252" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <rect x="16" y="258" width="648" height="50" rx="8" class="ch-box-hi ch-mark" fill="none" stroke="#e23a3a" stroke-width="1.5"><title>Paso 4: Llega un correo o una llamada que cita tu factura real. Pide pagar a otra cuenta, cambiar el medio de pago o aprobar un login.</title></rect>
  <text x="40" y="288" class="ch-strong" font-size="15" text-anchor="middle" font-weight="650" fill="currentColor">4</text>
  <text x="64" y="279" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Llega un correo o una llamada que cita tu factura real</text>
  <text x="64" y="297" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Pide pagar a otra cuenta, cambiar el medio de pago o aprobar un login.</text>
  <path d="M340 310 V321" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <path d="M335 318 L340 323 L345 318" class="ch-axis" stroke="currentColor" stroke-opacity="0.45" fill="none"/>
  <rect x="16" y="324" width="648" height="50" rx="8" class="ch-box ch-mark" fill="none" stroke="currentColor" stroke-opacity="0.4"><title>Paso 5: Se frena verificando por un canal conocido. Antes de pagar, llamar a un número que ya tenías, no al del mensaje.</title></rect>
  <text x="40" y="354" class="ch-strong" font-size="15" text-anchor="middle" font-weight="650" fill="currentColor">5</text>
  <text x="64" y="345" class="ch-strong" font-size="11.5" font-weight="600" fill="currentColor">Se frena verificando por un canal conocido</text>
  <text x="64" y="363" class="ch-label" font-size="10.5" fill="currentColor" opacity="0.8">Antes de pagar, llamar a un número que ya tenías, no al del mensaje.</text>
  <text x="20" y="400" class="ch-note" font-size="9.5" fill="currentColor" opacity="0.65">Fuente: aviso de seguridad de Zoho del 30 de diciembre de 2026, actualizado el 31.</text>
</svg>
```

## ¿Cómo sé si mi empresa está entre los clientes afectados por el hackeo a Zoho?

Por ahora, no hay forma de saberlo desde afuera. Zoho no dice cuántos clientes están afectados, de qué países son, cuándo entró el atacante ni cuánto tiempo tuvo acceso. Solo dice que *"some customers"* están involucrados y que los está contactando directamente. Los dos empleados trabajaban en Estados Unidos, pero el aviso no aclara si el registro copiado incluye a clientes de otras regiones. Al 31 de diciembre, el aviso no aparece en las versiones del blog de Zoho en español para Latinoamérica ni en portugués para Brasil.

Por eso conviene actuar como si la empresa estuviera entre los afectados: lo que hay que hacer no cuesta nada y sirve igual contra cualquier otro intento de fraude de pagos.

## ¿Qué hago si mi empresa usa Zoho?

1. **Avisar hoy a finanzas y a quien administra la cuenta de Zoho.** Es el primer pedido del aviso: *"share this notice with your finance team and the people who manage your Zoho account"*.
2. **No aceptar ningún cambio de cuenta bancaria o de medio de pago que llegue por correo, chat o llamada.** Se confirma llamando a un número que la empresa ya tenía, nunca al que trae el mensaje. Vale para Zoho y para cualquier proveedor.
3. **Conocer lo que Zoho nunca va a pedir**, según su aviso: la contraseña, un código de un solo uso o un código de respaldo por llamada o por correo; que apruebes un inicio de sesión que no empezaste; un pago a una cuenta personal, con tarjetas de regalo o en criptomonedas.
4. **Desconfiar de las llamadas que parezcan venir del número gratuito de Estados Unidos del aviso**, el +1 833 388 2005: Zoho aclara que solo recibe llamadas, así que una llamada desde ese número no es de Zoho. Las consultas van a breach-notification@zohocorp.com o a los teléfonos regionales.
5. **Revisar que las cuentas de Zoho tengan MFA**, y que nadie apruebe un pedido que no inició. Un estafador con datos reales puede intentar robar el acceso, y no todos los MFA aguantan eso: está explicado en [por qué tener MFA no alcanza](/guia/ya-tenes-mfa-y-no-alcanza).
6. **Si ya se hizo una transferencia, llamar al banco en el momento.** La velocidad decide: en 2025, el equipo del IC3 que pide congelar fondos en Estados Unidos logró frenar el **58%** de los USD 1.164 millones que intervino.

El mismo dato sirve para hacerse pasar por tu empresa ante tus clientes. Si tu dominio todavía no tiene DMARC, [la guía de SPF, DKIM y DMARC](/guia/configurar-spf-dkim-dmarc-paso-a-paso) explica cómo cerrarle esa puerta a quien quiera mandar correo en tu nombre. Y para filtrar los intentos que lleguen, está [la comparativa de seguridad de email para pymes](/comparativa/comparativa-seguridad-email-pymes).

## ¿Quién puede ignorar el aviso de Zoho?

Los clientes de **ManageEngine** y de las otras marcas de Zoho Corp, que según Zoho y ManageEngine están en sistemas separados. Zoho tampoco pide cambiar contraseñas: dice que las credenciales no se tocaron. Lo que no conviene ignorar es la parte del fraude, aunque la empresa no sea cliente: el mismo libreto funciona con cualquier proveedor.

## Preguntas frecuentes sobre el hackeo a Zoho

### ¿Se filtraron las contraseñas de Zoho?

No, según Zoho. Las credenciales de las aplicaciones, incluidos los hashes de contraseñas y los tokens, no se vieron afectadas. Los empleados engañados entregaron sus propias credenciales de trabajo, no las de los clientes.

### ¿Quedaron expuestos los datos que guardo en Zoho CRM, Zoho Books o Zoho Mail?

No, según Zoho. El atacante copió el registro que Zoho lleva de sus clientes, con contactos, facturas y renovaciones, no los datos que cada empresa guarda en sus aplicaciones.

### ¿ManageEngine fue afectado por el hackeo a Zoho?

No. ManageEngine confirmó que ni la empresa ni sus clientes fueron afectados, y que no tienen que hacer nada.

### ¿Zoho me va a contactar por el hackeo?

Zoho dice que está notificando directamente a los clientes afectados por otros canales. Pero nunca va a pedir contraseñas, códigos ni pagos a cuentas personales: si un mensaje lo hace, no es de Zoho.
