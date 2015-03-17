# Taxis

***

Secretarías involucradas: 

* SEMOVI

***

Descripción: **Regresa información(placa, marca_modelo, status y fecha de fecha) de los taxis que realizarón la revista vehicular**


URL: **api.labcd.mx/v1/movilidad/taxis/A05601**

Método: **Get**

Parametros: 

* **placa**

Ejemplo respuesta:

    {
    id: 1,
    code: "1",
    placa: "A05601",
    marca_modelo: "VOLKSWAGEN POINTER 2007",
    status: "APROBADO",
    fecha: "2014-12-03T16:12:25.000Z",
    created_at: "2015-03-05T00:57:57.046Z",
    updated_at: "2015-03-05T00:57:57.046Z"
    }

Ejemplo error:

	{
	error: "Vehículo no localizado"
	}

**Actualización**
    Cada que el taxi hace la revista o si es que ya se venció.

**Restricciones:** 
    no