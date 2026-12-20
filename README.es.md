# ARA 3151 · Preparación por caducidad

![ARA 3151](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Distribuir la demanda entre lotes vigentes por fecha de caducidad para cada SKU.

El `agent.py` original, `examples/`, `test_agent.py` y `.github/workflows/agent.yml` de la primera versión de este repositorio se **mantuvo sin cambios**; este complemento añade la interfaz web, READMEs trilingües separados, changelog, licencia, banner y pruebas de la interfaz.

## Interfaz web

Abre `index.html` en el navegador (o el sitio de GitHub Pages cuando se publique). Edita las filas, pulsa **Calcular** y lee las decisiones. Las filas y la preferencia de idioma quedan solo en tu navegador (`localStorage`); sin cuenta y nada se envía.

## Campos de entrada

| JSON | Campos de entrada | |
|---|---|---|
| `sku` | SKU | texto no vacío |
| `lot` | Lote | texto no vacío |
| `days_left` | Días restantes | entero (puede ser negativo) |
| `units` | Unidades | entero ≥ 0 |
| `demand` | Demanda | entero ≥ 0 |

## Cómo ejecutar

```sh
python agent.py --lang es examples/input.json
python agent.py --schema
python agent.py --lang es --jsonl < batches.jsonl
python -m unittest -v
node tests/run.mjs
```

## Decisiones del ejemplo incluido

[examples/input.json](examples/input.json) → [examples/expected.json](examples/expected.json)

```json
[
  {
    "sku": "X",
    "lot": "early",
    "pick": 4
  },
  {
    "sku": "X",
    "lot": "late",
    "pick": 2
  }
]
```

## GitHub Actions

En **Actions → Run agent → Run workflow**, elige el idioma y pega un lote JSON. Deja el campo vacío para ejecutar el ejemplo. Descarga el artefacto `decisions` para obtener la salida.

## Límites honestos

Es una calculadora determinista pequeña, no un sistema de inventario: no se conecta a ningún ERP, transportista o marketplace, no valida contra stock real, y las decisiones valen lo que valgan las filas escritas. Los valores monetarios son centavos enteros donde el campo lo indica.
