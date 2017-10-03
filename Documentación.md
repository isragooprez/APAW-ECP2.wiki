# Introducción 
## Diagrama de entidades
![Entidades](https://github.com/isragooprez/APAW-ECP2/blob/develop/docs/ECP-article-provider.png)
## Recursos

| ID    | Recurso           | Descripción|
| ----- |:-------------:| -----:|
| 1     |     GET          |       |
| 2     |     POST          |       |
| 3     |     GET          |       |
| 4     |     PUT        |       |
| 3     |     DELETE       |       |
| 3     |      GET         |       |


### Obtener un articulo GET /article/{id}

> Admite varias veces el mismo articulo, pero no llamadas sin articulo o con articulo vacío.

> Ejemplo: GET/articles/5

| 	Entrada	|	Respuesta	|	Respuesta si id no existe , id no entero
| 	-----	|	:-------------:	|	-----:
| 		|	ok(200) 	|	BAD_REQUEST(400) {"error":"ArticleNotFoundExeption"}
| 		|	{"id":5, "name": "UPM"}	|	 {"error":"Request InvalidExeption"}

