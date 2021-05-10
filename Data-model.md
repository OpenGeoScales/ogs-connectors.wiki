# Data stages

- **Raw data:** In raw folder, data is stored as it is collected from data sources. Fo some cases, such Adgar datasets, modifications may be applied to raw data in order to provide it in an easy to use format.

- **staging:** The staging folder stores data mapped into a specific data model by using the connecteor framework.

- **storage database:**

- **exposure database:**

## Raw data

## Staging data model

### Data model

Staging data corresponds to the first step fro standardizing ghg emissiosn data.
Every dataset is stored in one file composed of n lines, in a way that each line refers to an emission object with respect to a json structure.
The goal here is to store as much as possible information with respect to a normalized schemas while keeping flexibility when data soruces provide specific information.

An emission object is composed of 4 main components:
- **data_source:** Information related to data sources such as name, link, description...
- **geo_component:** Information describing the geographical entity where the emission is referring to such as name, iso-code, geo-scale...
- **date:** The date of the reported emission.
- **emission:** Information describing the emission characteristics: gas, sector, unit, value.

``` json
{
	{
		"data_source": {
			"name": "gcp",
			"link": "url",
		},
		"geo_component": {
			"scale": "Country",
			"name": "france",
			"identifier": {
				"id": "FRA",
				"type": "alpha3"
			}
		},
		"date": "2011-01-01",
		"emission": {
			"gas": "co2",
			"value": 624.0,
			"unit": {
				"unit_used": "Mt co2eq"
			},
			"sector":{
				"sector_origin_name": "Coal",
				"sector_mapped_name": "fossil_emissions_coal"
			}
		}
	},
	{
		"data_source": {
			"name": "gcp",
			"link": "url",
		},
		"geo_component": {
			"scale": "Country",
			"name": "france",
			"identifier": {
				"id": "FRA",
				"type": "alpha3"
			}
		},
		"date": "2012-01-01",
		"emission": {
			"gas": "co2",
			"value": 624.0,
			"unit": {
				"unit_used": "Mt co2eq"
			},
			"sector":{
				"sector_origin_name": "Coal",
				"sector_mapped_name": "fossil_emissions_coal"
			}
		}
	}
}
```

| OGS-field | OGS-field | OGS-field | Obligatory |  Type | Description | Values |
|--- |--- |--- |--- |--- |--------------- |--- |
| data_source |      |   |  Yes  |        |  json object containing information related to the data source ||
| .           | name |  |  Yes  | string | The name of the data sources as defined in the repository structure (e.g. "wri", "cdp"...) | wri, gcp, cdp |
| .           | link |  |  No   | string | Http link to the datasource |  |
| .           | data_source_properties |  |  No   | | json object containing specific data source properties |  |
| .           | .      | scenario |  No   | | The used scenario for filling empty emission values |  |
| .           | .      | description |  No   | | Short description of data source |  |
| geo_component |      |   |  Yes  |        |  json object containing information related to the geographical entity ||
| .           | scale |  |  Yes  | string | Spatial resolution of considered geocomponent based on a defined list | `country-group`; `country`; `city`; `grid` |
| .           | name|  |  Yes  | string | The name of the geocomponent in lower case  | `france`; `italy` |
| .           | identifier |  |  Yes  | string | json object containing pricipal identifier of the geo-component  |  |
| .           | . | geoComponent_datasource_code |  No | string | The identifier of the geocomponent in the datasource reference system  |  |
| date|      |   |  Yes  |     date   |  The date of emissions reporting ||

## Storage database

## Exposure database