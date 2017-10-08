# API-REST

## Diagrama de entidades
![Entidades](https://github.com/isragooprez/APAW-ECP2/blob/develop/docs/ECP-article-provider.png)

## Recursos

### Crear un Provider POST /providers
> Permite crear un autor
> Ejemplo: POST /Provider {Eugenio Espejo}

| 	Entrada	|	Respuesta	|	Respuesta si id no existe , id no entero
| 	-----	|	:-------------:	|	-----:
| 	ProviderCompany: String |	ok(200) 	|	String	CREATED	BAD_REQUEST(400)
| 	Comany del Provider	(201)|	{"id":5, "name": "UPM"}	|	 {"error"="AuthorFieldInvalidException"}

### Obtener un Provider GET /providers/{id}
> Permite obtener un provider por su id
> Ejemplo: GET/providers/5

| 	Entrada	|	Respuesta	|	Respuesta si id no existe , id no entero
| 	-----	|	:-------------:	|	-----:
| 		|	 OK (200) {"id":3,"Comapany":"Eugenio Espejo"}	|	BAD_REQUEST(400)  {"error"="ProviderIdNotFoundException"} {"error":"RequestInvalidException"}

### Lista Provider GET /providers
> Permite obtener una lista de proveedores de articulos Ejemplo: GET/providers
> Ejemplo: GET/providers

| 	Entrada	|	Respuesta	|	
| 	-----	|	:-------------:	|	
| 		|	OK (200) [{"comapany":"UPM","adress":"Vallecas"},{"comapany":"CNN","adress":"Balboa"}]	|


