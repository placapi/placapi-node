# placapi-node

Cliente oficial de **[PlacApi](https://placapi.com)** para Node.js y TypeScript.

Consulta el **RUNT** por placa, las multas del **SIMIT**, el **SOAT**, la **revisión
tecnomecánica**, el impuesto vehicular, el avalúo **FASECOLDA** y el **pico y placa** de 30
ciudades de Colombia — desde tu backend, en JSON, sin captchas.

Sin dependencias. Requiere Node 18 o superior.

## Instalación

Instala el cliente desde GitHub. El script `prepare` compila el TypeScript durante la instalación.

```bash
npm install github:placapi/placapi-node
```

## Uso

```ts
import { PlacApi } from "@placapi/client";

const placapi = new PlacApi({ apiKey: process.env.PLACAPI_KEY! });

// Ficha del RUNT: marca, línea, modelo, motor, chasis, SOAT y tecnomecánica
const ficha = await placapi.consulta({
  placa: "ABC123",
  docType: "CC",
  docNumber: "1020304050",
});

// Multas del SIMIT: solo necesita la placa
const multas = await placapi.multas({ placa: "ABC123" });

// ¿Tiene pico y placa hoy?
const pyp = await placapi.picoYPlaca({ placa: "ABC123" });
```

La API key se genera en <https://placapi.com/integracion>. El registro trae una consulta de
cortesía para probar sin comprar.

### Qué puedes consultar con la placa

La [ficha del RUNT](https://placapi.com/api-runt-colombia) de `consulta` y el
[avalúo FASECOLDA](https://placapi.com/api-fasecolda-colombia) por placa requieren
el documento del propietario. Si solo tienes la placa, puedes consultar multas con
`multas` o pedir la [ficha sin documento](https://placapi.com/docs/consulta-placa)
con `placapi.call("consulta-placa", { placa: "ABC123" })`.

### Notificaciones rojas de INTERPOL en TypeScript

Con la misma clave puedes probar el [endpoint por nombre](https://placapi.com/docs/notificaciones-internacionales)
en el sandbox con datos ficticios.

```ts
const sandbox = new PlacApi({
  apiKey: process.env.PLACAPI_KEY!,
  baseUrl: "https://sandbox.placapi.com/api",
});
const aviso = await sandbox.call<{ data: { tieneNotificacion: boolean } }>(
  "notificaciones-internacionales", { nombres: "JUAN", apellidos: "PEREZ GOMEZ" },
);
console.log(aviso.data.tieneNotificacion ? "Revisar coincidencias" : "Sin coincidencias públicas");
```

Si la llamada falla, mantén la revisión pendiente. La [guía de INTERPOL](https://placapi.com/api-interpol-colombia)
explica cómo tratar homónimos y qué avisos cubre la consulta.

## Manejo de errores

```ts
import { PlacApi, PlacApiError } from "@placapi/client";

try {
  await placapi.consulta({ placa: "ABC123", docType: "CC", docNumber: "1020304050" });
} catch (e) {
  if (e instanceof PlacApiError) {
    console.error(e.status, e.code, e.message);
    if (e.retriable) { /* 429 o 5xx: reintentar */ }
  }
}
```

| Código | Qué significa | ¿Reintentar? | ¿Cobra? |
|---|---|---|---|
| `200` | Hay datos | — | Depende del endpoint y la caché |
| `404` | La fuente oficial no tiene ese registro | **No**, el resultado sería el mismo | Depende del endpoint |
| `402` | Sin créditos | No, compra saldo | No |
| `429` | Pasaste el límite de 1.000 por minuto | Sí, respetando `Retry-After` | No |
| `502` | La fuente oficial falló (`source_error`) | **Sí**, suele pasar al segundo intento | **No** |

El cliente ya reintenta los 429 y 5xx respetando `Retry-After`, con espera exponencial y tope
de 8 segundos. Se configura con `maxRetries`.

## Barrer muchas placas

No hay endpoint de lote: se hace con llamadas concurrentes contra el endpoint unitario, y así
es como se factura. El límite es **1.000 consultas por minuto por API key**.

```ts
const placas = ["ABC123", "DEF456" /* … */];
const LIMITE = 12; // concurrencia; subir con cuidado y vigilar los 429

const resultados: unknown[] = [];
for (let i = 0; i < placas.length; i += LIMITE) {
  const lote = placas.slice(i, i + LIMITE);
  resultados.push(
    ...(await Promise.all(lote.map((placa) => placapi.multas({ placa }).catch((e) => e)))),
  );
}
```

## Opciones

```ts
new PlacApi({
  apiKey: "pk_live_…",
  timeoutMs: 60_000, // las fuentes oficiales son lentas; no bajarlo sin medir
  maxRetries: 2,
  baseUrl: "https://placapi.com/api",
  fetch: miFetch, // inyectable, útil para tests
});
```

Para probar sin gastar créditos, usa `baseUrl: "https://sandbox.placapi.com/api"` con tu misma API key: responde solo los
[datos de prueba](https://placapi.com/docs/sandbox), uno por cada respuesta posible, y nunca cobra.

## Endpoints con método propio

Vehículo (placa + documento): `consulta` · `consultaFull` · `vehiculoBasico` · `aptoTraspaso` ·
`impuestos` · `perdidaTotal` · `avaluo`

Solo placa: `multas` · `picoYPlaca`

Para consultar garantías con la placa sola, usa `placapi.call("garantias-rgm", { placa: "ABC123" })`.

Persona: `licencia` · `comparendos`

El método `call` permite acceder al [catálogo público](https://placapi.com/docs).
Por ejemplo, para [verificar una empresa por NIT](https://placapi.com/api-rues-colombia)
puedes consultar cada registro por separado.

```ts
const nit = "900123456"; // Ejemplo sin dígito de verificación
await placapi.call("rues", { documento: nit });
await placapi.call("estados-financieros", { nit });
await placapi.call("secop", { documento: nit });
```

Especificación OpenAPI: **[placapi-openapi](https://github.com/placapi/placapi-openapi)** ·
<https://placapi.com/openapi.json>

## Precio

La ficha con placa y documento cuesta 1 crédito, `consulta-full` cuesta 4
(3 si tu cuenta es anterior al 24 de diciembre de 2026) y `consulta-placa` cuesta 10.
El crédito baja por volumen, los créditos **no vencen** y no
hay mensualidad. Tarifas vigentes en <https://placapi.com/comprar>.

## Licencia

MIT. El servicio que consume tiene sus propios [términos](https://placapi.com/terminos).
