# Tope402

**Un agente que compra datos solo con x402, dentro de un presupuesto y un tope por compra, y deja un registro auditable de cada pago.**

Proyecto final del bootcamp **Código 402: Agentes que pagan** (BAF México × Programa de Embajadores de Stellar) · Track: **Agente que paga** · Stellar **testnet** (dinero de prueba, sin valor real).

---

## El problema

Los agentes de IA van a necesitar **comprar** cosas por su cuenta: datos, consultas, servicios. Con x402 ya pueden pagar por uso, sin suscripción ni API key. Pero darle dinero a un programa autónomo plantea una pregunta de negocio:

> ¿Cómo le das autonomía de gasto a un agente **sin perder el control**?

Si no hay reglas, un agente con un error, engañado por una API maliciosa o atrapado en un bucle puede gastar de más o pagar precios absurdos.

## La solución

Tope402 aplica al agente la misma lógica de una **tarjeta corporativa bien diseñada**:

| Control | Qué hace |
|---|---|
| **Wallet propia** | El agente usa una cuenta separada con un presupuesto chico. El dueño nunca le entrega su cuenta principal. |
| **Tope por compra** | Si un producto cuesta más que el tope, el agente lo rechaza **antes de firmar**: no se crea ninguna transacción. |
| **Presupuesto total** | El agente lleva la cuenta de lo gastado y se detiene antes de pasarse. |
| **Registro auditable** | Cada decisión (compra o rechazo) queda en `gastos.json`, con el hash del pago cuando lo hubo. |

## Demo

Presupuesto **0.03 USDC**, tope **0.02 USDC** por compra, y una tienda de datos que cobra con x402:

```
🤖 Agente GCMRN2AG...MUNJE4
   Presupuesto 0.03 USDC · tope 0.02 USDC por compra

✅ /tipo-cambio      · 0.01 USDC · comprado
✅ /tasa-referencia  · 0.01 USDC · comprado
⛔ /reporte-pro      · 0.10 USDC · rechazado: supera el tope por compra (0.02 USDC)
✅ /tipo-cambio      · 0.01 USDC · comprado
⛔ /tasa-referencia  · 0.01 USDC · rechazado: se pasaría del presupuesto (0.03 USDC; ya gastó 0.03)

📒 Resumen: gastó 0.03 de 0.03 USDC · 3 compras · 2 rechazadas · registro en gastos.json
```

El agente tomó las cinco decisiones solo. Nadie aprobó ningún pago: el dueño solo definió las reglas al inicio.

## Cómo funciona

```
Agente ── pide el dato ──────────────▶ Tienda (x402)
Agente ◀── 402: "cuesta 0.01 USDC" ─── Tienda
Agente: ¿cabe en el tope? ¿alcanza el presupuesto?
   ├─ No → rechaza sin firmar y lo registra
   └─ Sí → firma el pago y vuelve a pedir ──▶ Tienda ──▶ Facilitador ──▶ Stellar
Agente ◀── 200 + el dato ──────────── Tienda
```

## Estructura

Todo el código está en [`partes/gyolavoz/`](partes/gyolavoz/README.md):

| Archivo | Rol |
|---|---|
| `crear-agente.js` | Crea la wallet del agente y el dueño le transfiere su presupuesto (0.10 USDC) |
| `politica.js` | Las reglas de gasto: una función pura que decide si se paga o no |
| `tienda.js` | API de ejemplo con 3 productos a distinto precio (0.01, 0.01 y 0.10 USDC), que cobra con x402 |
| `agente.js` | El agente: pregunta el precio, consulta la política, paga con x402 y registra |
| `politica.test.js` | 5 pruebas de la política (sin red): nunca supera el presupuesto ni el tope |
| `gastos.json` | Registro de la última corrida |

> Los datos que vende la tienda son **de ejemplo**: el foco del proyecto es la capa de pago y control, no el contenido.

## Cómo correrlo

Requiere Node.js 22.12 o superior y un `.env` (ver `.env.example`) con una cuenta de testnet que tenga USDC de prueba.

```bash
npm install
node --env-file=.env partes/gyolavoz/crear-agente.js   # wallet del agente con 0.10 USDC
node --env-file=.env partes/gyolavoz/tienda.js &        # tienda de datos en el puerto 3001
node --env-file=.env partes/gyolavoz/agente.js          # el agente compra según su política
npm test                                                 # pruebas de la política
```

Se puede cambiar la política al ejecutar: `PRESUPUESTO=0.05 TOPE=0.01 node --env-file=.env partes/gyolavoz/agente.js`

## Evidencia

Cada pago del agente es público y verificable en la red. Ejemplo, la primera compra de la demo:

- [`cf2926a9...58fed22`](https://stellar.expert/explorer/testnet/tx/cf2926a9181aba39fb6201f27d59886ac17d71cc74fa3a20779bac66a58fed22): transferencia de 0.01 USDC de la wallet del agente a la cuenta del dueño.

Los hashes de todos los pagos de la demo están en [`partes/gyolavoz/README.md`](partes/gyolavoz/README.md).

## Límites y próximos pasos

- **El agente sigue reglas, no usa IA.** Tope402 es la capa de pagos y control. El siguiente paso es conectar un agente de IA encima que decida **qué** comprar, mientras la política sigue decidiendo **cuánto** puede gastar.
- **El presupuesto vive en el código.** Con las smart accounts y políticas de OpenZeppelin en Stellar, el límite de gasto podría vivir en la cuenta misma, como una regla del contrato.
- **Presupuesto por periodo.** Hoy el presupuesto es por ejecución; un producto real necesitaría límites diarios o mensuales persistentes.
- **Testnet.** Todo corre con dinero de prueba. Llevarlo a mainnet implica fondeo real en USDC y revisar el marco regulatorio de cada país.

## Stack

JavaScript (Node.js) · [x402](https://developers.stellar.org/docs/build/agentic-payments/x402) 2.30.0 · Express 5.3.0 · `@stellar/stellar-sdk` 17.4.0 · Stellar testnet

## Autor

**Yoshio Cántaro Calderón** · [@gyolavoz](https://github.com/gyolavoz)
