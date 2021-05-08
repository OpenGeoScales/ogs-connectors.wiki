# Data stages

- **Raw data:** In raw folder, data is stored as it is collected from data sources. Fo some cases, such Adgar datasets, modifications may be applied to raw data in order to provide it in an easy to use format.

- **staging:** The staging folder stores data mapped into a specific data model by using the connecteor framework.

- **storage database:**

- **exposure database:**

## Raw data

## Staging data model

### Data model

The staging data model corresponds to the json structure below. 
Every dataset is stored in one file composed of n lines, in a way that each line refers to an emission object with respect to a json structure.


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

| field | field | field |field |  Type |Description | Values |
|--- |--- |--- |--- |--- |--- |--- |
geo_component |          | |      |       |      |   |
_ |  geoscale      |       |  |enum      |   Indicates the scale of emissions estiamtions   | "national"; "sub-national"; "grid"  |
_ |  scale_name      |     | |enum      |   The name of geographical scale based on geoscale refrence    | "country";"region", "municpality"; "grid"  |
_ |  geoname      |      | |string      |   The name of geographical unit as indicated in the data source    |   |
ghg_emissions |          | |      |       |   List of GHG emissions data by data source   |   |
_ |  data_source      |     |  |       |   Information about the data source   |   |
_ |  _      |   data_source_name    ||  String     |   Name of data source as used in the repository   |  "ademe";"owid";"edgar"... |
_ |  emissions      |       |       | |  Information about emissions  |   |
_ |  _      |   year  |   |date    |   Date of reported emission  |   |
_ |  _      |   units  |   | enum    |   used unit for emission estimation  |   |
_ |  _      |   scopes  |     |  |   list of emission estimation by scope  |   |
_ |  _      |   _  | scope_1    | numeric |   Scope 1 emission quantity |   |
_ |  _      |   _  | scope_2    | numeric |   Scope 2 emission quantity |   |
_ |  _      |   _  | scope_3    | numeric |   Scope 3 emission quantity |   |

## Storage database

## Exposure database