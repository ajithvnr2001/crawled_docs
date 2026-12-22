---
url: https://docs.comfy.org/es/development/comfy-router/pricing/
title: Precios de Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:52:08.236493+00:00
---

# Precios de Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/pricing/

Models

# Precios de Comfy Router

Copiar páginaCopiar página

Cómo cobra Comfy Router las llamadas a modelos desde los créditos del espacio de trabajo al precio de lista del creador y dónde ver los precios actuales.

Copiar páginaCopiar página

Comfy Router cobra el precio de lista del creador del modelo. Cada llamada se cobra de los créditos de tu espacio de trabajo, y 211 créditos = 1 USD.

**Los precios de Comfy Router se han trasladado a[router.comfy.org](https://router.comfy.org).** Consulta allí los precios actuales y compara modelos.

## Ver los precios de Router en router.comfy.org

Precios actuales por modelo de Comfy Router.

Que un precio no esté publicado no significa que el uso sea gratuito. Para conocer los datos de facturación de cada modelo, como si se cobra un rechazo por política, lee el campo `billing` de `GET /v2/models` o de la respuesta de detalle del modelo. Ese campo no incluye precios. Para estimar el precio de una llamada concreta antes de ejecutarla, usa `POST /v2/models/{provider}/{model}/estimate`. Consulta [Facturación](https://docs.comfy.org/es/development/comfy-router/billing) y la [referencia de la API](https://docs.comfy.org/es/development/comfy-router/reference).

Última modificación el 19 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/pricing.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/pricing)

[Todos los modelos](https://docs.comfy.org/es/development/comfy-router/models)[Proveedores de servicio](https://docs.comfy.org/es/development/comfy-router/providers)
