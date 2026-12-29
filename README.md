<p align="center"><img src="assets/banner.svg" width="100%" alt="Costa Rica: 8,570 API endpoints for AI agents. agentpopulation.com."></p>

# Costa Rica API endpoints

**8,570 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 58 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Costa_Rica_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 8,570.

Selection rule: rows where `country` is `CR` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Costa_Rica_API_Endpoints_AgentPopulation_part01.csv.gz` | 8,570 |
| `data/Costa_Rica_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Costa_Rica_API_Services_AgentPopulation.csv` | 58 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Universidad de Costa Rica (ArcGIS Online) | services8.arcgis.com | 2,204 |
| Geotecnologías S.A. (ArcGIS Online) | services.arcgis.com | 710 |
| Escuela de Geografía Universidad de Costa Rica (ArcGIS Online) | services5.arcgis.com | 510 |
| INFORMATICA (ArcGIS Online) | services7.arcgis.com | 493 |
| GEOCATIE (ArcGIS Online) | services9.arcgis.com | 468 |
| Fresh Del Monte Produce (ArcGIS Online) | services.arcgis.com | 453 |
| Instituto Costarricense de Acueductos y Alcantarillados (ArcGIS Online) | services3.arcgis.com | 451 |
| Ministerio de Seguridad Pública (ArcGIS Online) | services5.arcgis.com | 410 |
| Comisión Nacional de Emergencias (ArcGIS Online) | services8.arcgis.com | 277 |
| Municipalidad de Liberia (ArcGIS Online) | services3.arcgis.com | 275 |

## Examples

- [Area de bosque](https://services5.arcgis.com/2z4587O7iOEhHA5Y/arcgis/rest/services/Cartografia/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Escuela de Geografía Universidad de Costa Rica (ArcGIS Online) · 2026-12-17
- [pop muni cuba](https://services8.arcgis.com/gEjMfQjIBmRHMGao/arcgis/rest/services/pop_muni_cuba/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Universidad de Costa Rica (ArcGIS Online) · 2026-12-17
- [Vista Proyectos Clasificados Diagnóstico](https://services7.arcgis.com/jPk7Cly5Ar5B8dGF/arcgis/rest/services/Proyectos_Clasificados_Diagn%C3%B3stico_2_vista/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Instituto Mixto de Ayuda Social (ArcGIS Online) · 2026-12-19
- [Plan Regulador Mora](https://services6.arcgis.com/OUAKJkhlN8IMfdqD/arcgis/rest/services/Mapa_Zonificacion/FeatureServer/7/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Gobierno Local de Mora (ArcGIS Online) · 2026-12-19
- [ContratacionesControl](https://services5.arcgis.com/O0HjrwhVoKXT72lM/arcgis/rest/services/service_6b1219637f06410e9c73d9465fcce124/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Ministerio de Seguridad Pública (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 8,570.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
