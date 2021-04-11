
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

```json
[
	{
		"geo_component":
		{
			"geoscale": "sub-national",
			"scale_name": "municipality",
			"geoname": "Fort de France"
		}
		"ghg_emissions":
		[
			{
				"data_source":
				{
					"data_source_name":"ademe"
				}
				"emissions":
				{
					"year": 2018,
					"units": ,
					"scopes":
					{
						"scope 1": 1,
						"scope 2": 1,
						"scope 3": 1
					}
				},
				{
					"year": 2019,
					"units": ,
					"scopes":
					{
						"scope 1": 1,
						"scope 2": 1,
						"scope 3": 1
					}
				}
			}
		]
	}
]
``