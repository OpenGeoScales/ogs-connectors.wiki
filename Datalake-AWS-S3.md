# Introduction

OpenGeoScales datalake stores the different stages of ghg emissions data that have been selected after the exploration phase.


# Datalake Organization

The first version of OGS datalake is organized as follows:
- Two main folders distinguishes between to developement work `ogs-dev` and production work `ogs-prd`.
- A `data` folder contains all stored data. For now, only data is stored in ogs-datalake. Maybe in the future, source code or documents will be also integrated.
- A first split of data folder is made by data stage: `raw`--> `stagingf` 
   - `raw`: contains raw data as collected from data providers without any modification, neither in terms of format, structure or content.
   - `staging`: contains a first stage transformation of raw data by mapping it with a standardized data schema. All mapped data are stored in json files with respect to the specification of OGS staging data model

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
   	       ├── staging/        
	            ├── ghg-emissions           # folder for data source 1
                       ├── source 1            # folder for data source 1
                           └── json file       # Notebook for exploring data source 1
                       ├── source 2            # folder for data source 1
                           └── json file      # Notebook for exploring data source 1
                       ├── source n            # folder for data source 1



# S3 connexion with python

# S3 connexion with R

