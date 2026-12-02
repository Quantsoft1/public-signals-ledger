## Explorar el ledger de señales

[**Abrir el visor interactivo de datos**](https://literate-eureka-lk65g8q.pages.github.io/)

El EyeQuant Signal Ledger conserva un registro append-only de señales cerradas. Cada evento tiene un `signal_id` estable para poder identificarlo entre releases.

### Datos disponibles

- `ledger/YYYY/MM/DD/events.jsonl`: eventos originales incorporados al ledger.
- `views/<TICKER>.csv`: historial acumulado por ticker, con fechas, precios, variación, `signal_id` y columnas de selección `all_pre`, `t10` y `m05`.
- `views/model-selections.csv`: detalle de qué modelo seleccionó cada señal. Una señal seleccionada por varios modelos aparece una sola vez en el CSV del ticker y una vez por modelo en este archivo.
- Manifiestos y hashes SHA-256: permiten comprobar los archivos incluidos en cada paquete de evidencia.

El ledger incluye señales cerradas seleccionadas por al menos uno de los tres modelos Mini. Las señales incompletas se omiten hasta que tengan los datos de cierre necesarios. Los campos de versión, ejecución y hora de selección quedan vacíos cuando la fuente no los proporciona.

### Releases y evidencia

El ZIP de cada release contiene el ledger y las vistas acumuladas junto con sus manifiestos. El release puede incluir además el bundle de firma Sigstore y la prueba OpenTimestamps. Los drafts no aparecen en el visor; solo se incluyen releases publicados.
