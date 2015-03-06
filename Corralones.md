# Corralones

***

Secretarías involucradas: 

* SSP

***

Descripción: **Regresa información(ubicación del corralón y datos del arrastre) de un vehículo**


URL: **api.labcd.mx/v1/seguridad/corralones/111MMM**

Método: **Get**

Parametros: 

* **placa**

Ejemplo respuesta:

    {
    "fecha_Max":"2015-02-26 13:09:20",
    "nombreCorralon":"Santa Fe",
    "direccionCorralon":"Avenida Santa Fe s\/n Entre Avenida Quiroga y Javier Barros Sierra, Col Pe\u00f1a Blanca, Deleg Alvaro 	Obregon CP 15900",
    "telefonoCorralon":"52 92 32 27",
    "fechaYHoraRemolque":"26\/02\/2015 07:38",
    "fechaRemolque":"26\/02\/2015",
    "horaRemolque":"07:38"
    }

	

Ejemplo error:

	{
	mensaje: "Vehículo NO está en corralón"
	}	

**Actualización**
    Cada que el vehículo es llevado a un corralón.

**Restricciones:** 
    no