<p align="center"><img src="assets/banner.svg" width="100%" alt="Elevation and contours: 22,599 API endpoints for AI agents. agentpopulation.com."></p>

# Elevation and contours API endpoints

**22,599 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 3,413 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Elevation_and_contours_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 22,599.

Selection rule: rows whose title contains one of these words: `elevation, contour, contours, dem, lidar`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Elevation_and_contours_API_Endpoints_AgentPopulation_part01.csv.gz` | 22,599 |
| `data/Elevation_and_contours_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Elevation_and_contours_API_Services_AgentPopulation.csv` | 3,413 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| gis.johnsoncitytn.org | gis.johnsoncitytn.org | 384 |
| cteco.uconn.edu | cteco.uconn.edu | 336 |
| cteco-web1.grove.ad.uconn.edu | cteco-web1.grove.ad.uconn.edu | 336 |
| www.centralilmaps.com | www.centralilmaps.com | 307 |
| gis.maricopa.gov | gis.maricopa.gov | 302 |
| UC Davis Continuing and Professional Education (ArcGIS Online) | services7.arcgis.com | 268 |
| ArcGIS organization 4OouWsRyOft5wqPC | services1.arcgis.com | 256 |
| City of Pearland (ArcGIS Online) | services5.arcgis.com | 248 |
| geonode.communitygis.in | geonode.communitygis.in | 245 |
| public.gis.olmstedcounty.gov | public.gis.olmstedcounty.gov | 224 |

## Examples

- [INSPIRE - Contour line](https://geoservices-vector.irisnet.be/geoserver/inspirevector/ows?Service=WMS&Version=1.3.0&Request=GetCapabilities&Language=eng) · geoservices-vector.irisnet.be · 2026-12-16
- [MTL ELEVATION Areas Merge](https://services-eu1.arcgis.com/kswen6BYexuc1SUk/arcgis/rest/services/Oceanwise/FeatureServer/57/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS Online \| DAERA (ArcGIS Online) · 2026-12-19
- [Contour](https://services8.arcgis.com/JM4RHxw5wMBbHYfE/arcgis/rest/services/Beale_Trail_design_WFL1/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization JM4RHxw5wMBbHYfE · 2026-12-20
- [Elevation\_Contours / Contours2ft\_1680](https://public.gis.olmstedcounty.gov/arcgis/rest/services/Elevation_Contours/MapServer/56/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · public.gis.olmstedcounty.gov · 2026-12-24
- [Hosted/Cook\_County\_Contours\_1ft\_05 / Contours\_1ft\_05](https://gis.gha-engineers.com/arcgiswebadaptor102/rest/services/Hosted/Cook_County_Contours_1ft_05/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.gha-engineers.com · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 21,606, geojson 672, xml 301, csv 20.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
