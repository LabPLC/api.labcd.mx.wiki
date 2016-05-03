# Ecobici

***

Secretarías involucradas: 

* SEDEMA

***

Descripción: **Regresa información(nombre, dirección, estaciones proximas, localización y tipo de estación) de las estaciones de ecobici.**


URL: **api.labcd.mx/v1/movilidad/estaciones-ecobici**

Método: **GET**

Parametros: **NO**

Ejemplo respuesta:

    [
	{
	id: 327,
	name: "327 GEORGIA -PENNSYLVANIA",
	address: "327 - Georgia -Pennsylvania",
	address_number: "S/N",
	zip_code: "3810",
	district_code: "NAP",
	nearby_stations: "313, 314, 326",
	location: "19.38885, -99.17772",
	station_type: "BIKE",
	created_at: "2015-03-05T20:51:33.103Z",
	updated_at: "2015-03-05T22:04:51.198Z"
	},
	{
	id: 170,
	name: "170 OBSERVATORIO ORIENTE-REVOLUCIÓN",
	address: "170 - Observatorio Oriente-Revolución",
	address_number: "S/N",
	zip_code: null,
	district_code: "ESC",
	nearby_stations: "166, 167, 172",
	location: "19.404029, -99.184342",
	station_type: "BIKE",
	created_at: "2015-03-05T20:51:32.871Z",
	updated_at: "2015-03-05T22:04:51.240Z"
	}...
	]	

**Paginado**

Descripción: **Las estaciones se obtienen de 50 en 50**

URL **api.labcd.mx/v1/movilidad/estaciones-ecobici?page=3**

Parametros: 
* **page**



**Actualización**
Cada que se cierre, cambie o cree una nueva estación de ecobici.

**Restricciones:** 
    no
***
	
Descripción: **Regresa información(número de candados disponibles y totales) de las estaciones de ecobici.**


URL: **api.labcd.mx/v1/movilidad/estaciones-ecobici/3**

Método: **GET**

Parametros: **NO**

Ejemplo respuesta:

    {
	id: 3,
	name: "3 REFORMA-INSURGENTES",
	address: "003 - Reforma - Insurgentes",
	address_number: "S/N",
	zip_code: "06500",
	district_code: "1",
	nearby_stations: "8, 20, 86",
	location: "19.431655, -99.158668",
	station_type: "BIKE,TPV",
	created_at: "2015-03-05T20:51:32.241Z",
	updated_at: "2015-03-06T05:22:11.995Z",
	status: "OPN",
	bikes: "19",
	slots: "17"
	}

Ejemplo error:

	{
	error: "Sin respuesta"
	}

**Actualización**
    Cada que se coloca o extrae una bicicleta de la estación.

**Restricciones:** 
    no