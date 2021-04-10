# Introduction

OpenGeoScales datalake stores the different stages of ghg emissions data that have been selected after the exploration phase.


# Structure

The structure of the first version of OGS datalake respectes the following logic:
- Two main folders distinguishes between to developement work `ogs-dev` and production work `ogs-prd`.
- A `data` folder contains all stored data. For now, only data is stored in ogs-datalake. Maybe in the future, source code or documents will be also integrated.
- A first split of data folder is made by data stage: `raw`--> `mapped` --> `cleaned`
   - `raw`: contains raw data as collected from data providers without any modification, neither in terms of format, structure or content.
   - `mapped`: contains a first stage transformation of raw data by mapping it with a standardized data model. All mapped data are stored in json files with respect to the specification of OGS data model
   - `cleaned`: contains second stage transformation of raw data by implementing needed processing features: cleaning, aggregating, normalizing...
- In each stage, data is stored in different folders splitted first by topics (e.g. `ghg-emissions`, `socio-economic`, `geo-ref`...) and then by data source short names (e.g. `ademe`, `gcp`, `cdp`, `edgar`...)


The following schema presents datalake structure:

    ogs-dev/
       ├── data/                       # notebooks for exploring raw data
   	       ├── raw/        
	            ├── ghg-emissions           # folder for data source 1
                       ├── source 1            # folder for data source 1
                           ├── dataset 1      # Notebook for exploring data source 1
                           └── dataset 2      # Notebook for exploring data source 1
                           └── dataset n      # Notebook for exploring data source 1
                       ├── source 2            # folder for data source 1
                           ├── dataset 1      # Notebook for exploring data source 1
                           └── dataset 2      # Notebook for exploring data source 1
                           └── dataset n      # Notebook for exploring data source 1
                       ├── source n            # folder for data source 1
	            ├── socio-economic 
	            └── geo-ref 
   	       ├── mapped/        
	            ├── ghg-emissions           # folder for data source 1
                       ├── source 1            # folder for data source 1
                           └── json file       # Notebook for exploring data source 1
                       ├── source 2            # folder for data source 1
                           └── json file      # Notebook for exploring data source 1
                       ├── source n            # folder for data source 1
   	       ├── cleaned/        
	            ├── ghg-emissions           # folder for data source 1
                       ├── source 1            # folder for data source 1
                           └── json file       # Notebook for exploring data source 1
                       ├── source 2            # folder for data source 1
                           └── json file      # Notebook for exploring data source 1
                       ├── source n            # folder for data source 1


# Roles

Four groups are defined:
- OGS-Admin-Group
- OGS-Dev-Group
- OGS-FullAccess-Group
- OGS-Prod-Group
