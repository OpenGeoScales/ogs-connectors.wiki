# Introduction

OpenGeoScales datalake stores the different stages of ghg emissions data that have been selected after the exploration phase.


# Structure

ogs-dev/
    ├── data/                       # notebooks for exploring raw data
   	    ├── raw/      
	           ├── ghg-emissions/            # folder for data source 1
	    	                   └── README.md      # Notebook for exploring data source 1
		    └── dataset      # Notebook for exploring data source 
	        └── source 2            # folder for data source 2
	    	    └── README.md1      # Notebook for exploring data source 1
		    └── dataset      # Notebook for exploring data source 2
	    ├── socio-economic 
	    └── geo-ref 

    ogs-dev/
       ├── data/                       # notebooks for exploring raw data
   	       ├── raw        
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
   	       ├── mapped        
	            ├── ghg-emissions           # folder for data source 1
                       ├── source 1            # folder for data source 1
                           └── json file       # Notebook for exploring data source 1
                       ├── source 2            # folder for data source 1
                           └── json file      # Notebook for exploring data source 1
                       ├── source n            # folder for data source 1
               ├── cleaned        
	            ├── ghg-emissions           # folder for data source 1
                       ├── source 1            # folder for data source 1
                           └── json file       # Notebook for exploring data source 1
                       ├── source 2            # folder for data source 1
                           └── json file      # Notebook for exploring data source 1
                       ├── source n            # folder for data source 1


# Roles