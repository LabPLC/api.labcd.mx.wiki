# Lineas de Captura

***

Secretarías involucradas: 

* FINANZAS

***

Descripción: **Regresa true o false dependiendo si la linea de captura es válida**


URL: **api.labcd.mx/v1/finanzas/linea_captura/84107XXA05601N4JTM5C?importe=898&fecha=2015-03-31**

Método: **Get**

Parametros: 

* **linea de captura**
* **importe**
	* Solo la cntidad sin simbolos ej: 898
* **Fecha**
	* En formato AAAA-MM-DD ej: 2015-03-31

Ejemplo respuesta:

    {
	valida: true
	}
	
	{
	valida: false
	}

	

Ejemplo error:

	{
	error: "falla en consulta"
	}	

**Actualización**
    Cada que se consulta una linea de captura nueva.

**Restricciones:** 
    no