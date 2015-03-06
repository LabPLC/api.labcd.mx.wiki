# Testamentos

***

Secretarías involucradas: 

* Consejería Jurídica

***

Descripción: **Regresa información testamentaría dependiendo de los parametros (fecha, semana, municipio, estado, etc).**

### Por Municipo: 
URL: **http://api.labcd.mx/v1/servicios/testamentos?tipo=municipio&nombre_municipio=iztapalapa**

Método: **Get**

Parametros: 

* **tipo**
* **nombre_municipio**

Ejemplo respuesta:

    
### Por Estado Fecha de Captura:     
URL: **http://api.labcd.mx/v1/servicios/testamentos?tipo=edo_fecha_captura&nombre_estado=Mexico&fecha_inicio=2015-01-01&fecha_fin=2015-02-01**

Método: **Get**

Parametros: 

* **tipo**
* **nombre_estado**
* **fecha_inicio**
* **fecha_fin**

Ejemplo respuesta:

    
### Por Estado:     
URL: **http://api.labcd.mx/v1/servicios/testamentos?tipo=estado&nombre_estado=Mexico**

Método: **Get**

Parametros: 

* **tipo**
* **nombre_estado**

Ejemplo respuesta:

    
### Por Fecha nacimiento:  
URL: **http://api.labcd.mx/v1/servicios/testamentos?tipo=fecha_nacimiento_list&fecha_inicio=2015-01-01&fecha_fin=2015-02-01**
Método: **Get**

Parametros: 

* **tipo**
* **fecha_inicio**
* **fecha_fin**

Ejemplo respuesta:

    
### Por Lista:     
URL: **http://api.labcd.mx/v1/servicios/testamentos?tipo=lista&fecha_inicio=2015-01-01&fecha_fin=2015-02-01**

Método: **Get**

Parametros: 

* **tipo**
* **fecha_inicio**
* **fecha_fin**

Ejemplo respuesta:

    
### Por Fecha Conaptura Municipio:     
URL: **http://api.labcd.mx/v1/servicios/testamentos?tipo=edo_fecha_captura&nombre_municipio=iztapalapa&fecha_inicio=2015-01-01&fecha_fin=2015-02-01**

Método: **Get**

Parametros: 

* **tipo**
* **nombre_estado**
* **fecha_inicio**
* **fecha_fin**

Ejemplo respuesta:

    
### Por Lista Semanal:     
URL: **http://api.labcd.mx/v1/servicios/testamentos?tipo=semanas_list&fecha_inicio=2015-01-01&fecha_fin=2015-02-01**

Método: **Get**

Parametros: 

* **tipo**
* **fecha_inicio**
* **fecha_fin**

Ejemplo respuesta:

    
    
        
Ejemplo error:

	{
	error: "URL mal formada"
	}

**Actualización**
    Cada que se genera información testamentaría

**Restricciones:** 
    no