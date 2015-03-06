# Pagos

***

Secretarías involucradas: 

* FINANZAS

***

Descripción: **Regresa true o false dependiendo si el pago se ha realizado con exito, en caso de alguna falla muestra el mensaje**


URL: **api.labcd.mx/v1/finanzas/pagos/consulta?lineacaptura=84107XXA05601N4JTM5C&importe=898&fechapago=2015-03-31**

Método: **Get**

Parametros: 

* **lineacaptura**
* **importe**
	* Solo la cntidad sin simbolos ej: 898
* **fechapago**
	* En formato AAAA-MM-DD ej: 2015-03-31

Ejemplo respuesta:

    consulta: {
	pagada: false,
	error: "0",
	error_descripcion: "07 La busqueda no arroja resultado alguno."
	}
	
	consulta: {
	pagada: true,
	}

	

Ejemplo error:

	{
	error: "303",
	error_descripcion: "sin respuesta"
	}	

**Actualización**
    Cada que se consulta una linea de captura nueva.

**Restricciones:** 
    no