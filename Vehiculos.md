# Vehículos

***

Secretarías involucradas: 

* SEMOVI
* SEDEMA
* FINANZAS

***

Descripción: **Regresa información(Datos del auto, infracciones, verificaciones y tenensias) de un vehículo**


URL: **api.labcd.mx/v1/movilidad/vehiculos/111MMM**

Método: **Get**

Parametros: 

* **placa**

Ejemplo respuesta:

    {
	vehicle: {
	id: 7,
	placa: "111MMM",
	fechas_adeudo_tenecia: "2012,2013,2014,2015",
	tiene_adeudo_tenencia: "1",
	created_at: "2015-03-06T08:07:11.834Z",
	updated_at: "2015-03-06T08:07:11.834Z"
	},
	verifications: [
	{
	id: 36,
	vin: "9BWA37424XT014112",
	marca: "VW",
	submarca: "POINTER_STATION_WAGON",
	modelo: "1999",
	combustible: "GASOLINA",
	certificado: "82797290",
	cancelado: "NO",
	vigencia: "2012-05-31",
	verificentro: "9045",
	linea: "2",
	fecha_verificacion: "2011-11-28",
	hora_verificacion: "08:16:45",
	resultado: "DOS",
	causa_rechazo: "NO APLICA",
	equipo_gdf: "1",
	created_at: "2015-03-06T08:07:11.873Z",
	updated_at: "2015-03-06T08:07:11.873Z",
	id_vehicle: 7
	},
	{
	id: 37,
	vin: "9BWA37424XT014112",
	marca: "VW",
	submarca: "POINTER_STATION_WAGON",
	modelo: "1999",
	combustible: "GASOLINA",
	certificado: "74758959",
	cancelado: "NO",
	vigencia: "2011-06-01",
	verificentro: "9045",
	linea: "2",
	fecha_verificacion: "2010-11-21",
	hora_verificacion: "09:54:00",
	resultado: "DOS",
	causa_rechazo: "NO APLICA",
	equipo_gdf: "0",
	created_at: "2015-03-06T08:07:11.906Z",
	updated_at: "2015-03-06T08:07:11.906Z",
	id_vehicle: 7
	},
	{
	id: 38,
	vin: "9BWA37424XT014112",
	marca: "VW",
	submarca: "POINTER_STATION_WAGON",
	modelo: "1999",
	combustible: "GASOLINA",
	certificado: "78925594",
	cancelado: "NO",
	vigencia: "2011-12-01",
	verificentro: "9045",
	linea: "2",
	fecha_verificacion: "2011-05-30",
	hora_verificacion: "19:04:00",
	resultado: "DOS",
	causa_rechazo: "NO APLICA",
	equipo_gdf: "0",
	created_at: "2015-03-06T08:07:11.915Z",
	updated_at: "2015-03-06T08:07:11.915Z",
	id_vehicle: 7
	}
	],
	infractions: [
	{
	id: 13,
	folio: "04122205534",
	fecha: "2012-01-04",
	situacion: "No pagada",
	motivo: "POR NO AJUSTARSE EL CINTUR&Oacute;N DE SEGURIDAD Y ASEGURARSE QUE LOS DEM&Aacute;S PASAJEROS TAMBI&Eacute;N SE LO 	AJUSTEN, CUANDO SE TRATE DE MENORES DE 12 A&Ntilde;OS O PERSONAS CON DISCAPACIDAD, DEBER&Aacute;N SER TRANSPORTADOS 	UTILIZANDO LOS SISTEMAS DE RETENCI&Oacute;N PERTINENTES.",
	fundamento: "Art&iacute;culo: 5, Fracci&oacute;n: VI, Parrafo: , Inciso: ",
	sancion: "5 d&iacute;as de salario m&iacute;nimo",
	created_at: "2015-03-06T08:07:11.849Z",
	updated_at: "2015-03-06T08:07:11.849Z",
	id_vehicle: 7
	},
	{
	id: 14,
	folio: "04090985179",
	fecha: "2009-03-05",
	situacion: "Pagada",
	motivo: "POR ESTACIONARSE EN ACCESOS Y SALIDAS, &Aacute;REAS DE CIRCULACI&Oacute;N Y ZONAS DE ASCENSO Y DESCENSO DE PASAJE 	EN LAS TERMINALES DEL TRANSPORTE COLECTIVO METRO",
	fundamento: "Art&iacute;culo: 12, Fracci&oacute;n: VIII, Parrafo: , Inciso: ",
	sancion: "5 d&iacute;as de salario m&iacute;nimo",
	created_at: "2015-03-06T08:07:11.856Z",
	updated_at: "2015-03-06T08:07:11.856Z",
	id_vehicle: 7
	},
	{
	id: 15,
	folio: "03012985976",
	fecha: "2009-11-06",
	situacion: "Pagada",
	motivo: "POR NO RESPETAR LOS L&Iacute;MITES DE VELOCIDAD ESTABLECIDOS EN V&Iacute;AS PRIMARIAS, EN CASO DE NO HABER 	SE&Ntilde;ALAMIENTO LA VELOCIDAD M&Aacute;XIMA SER&Aacute; DE 70 KIL&Oacute;METROS POR HORA",
	fundamento: "Art&iacute;culo: 5, Fracci&oacute;n: V, Parrafo: , Inciso: A",
	sancion: "5 d&iacute;as de salario m&iacute;nimo",
	created_at: "2015-03-06T08:07:11.864Z",
	updated_at: "2015-03-06T08:07:11.864Z",
	id_vehicle: 7
	}
	]


Ejemplo error:

	{
	error: "Vehículo no localizado"
	}

**Actualización**
    Cada que el vehículo es infraccionado, verifica o tiene algun adeudo.

**Restricciones:** 
    no