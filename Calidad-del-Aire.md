# Calidad del aire

***

Secretarías involucradas: 

* SEDEMA

***

Descripción: **Regresa información(color y calificación) de la calidad del aire en 7 diferentes puntos, una recomendación y la temperatura en grados.**


URL: **api.labcd.mx/v1/aire/calidad-actual**

Método: **GET**

Parametros: **NO**

Ejemplo respuesta:

    {
     id: 120,
     title: "Sistema de Monitoreo Atmosférico de la Ciudad de México",
     link: "www.calidadaire.df.gob.mx",
     description: "SEDEMA Calidad del aire",
     reporte: 15,
     imagenclima: "clima1_dia",
     gradosclima: 24,
     calairuser: "MALA",
     colairuser: "ff9900",
     iconairuser: "mala",
     colairno: "ff9900",
     calairno: "MALA",
     colairne: "ff9900",
     calairne: "MALA",
     colairce: "ffff00",
     calairce: "REGULAR",
     colairso: "ffff00",
     calairso: "REGULAR",
     colairse: "ff9900",
     calairse: "MALA",
     imgiuvuser: null,
     caliuvuser: "NECESITA PROTECCIÓN",
     coliuvuser: "fff300",
     created_at: "2015-03-05T22:10:26.891Z",
     updated_at: "2015-03-05T22:10:26.891Z"
    }
    
Ejemplo error:

	{
	error: "Sin respuesta"
	}

**Actualización**
    Cada que reporte: cambia, (aproximadamente cada hora).

**Restricciones:** 
    no