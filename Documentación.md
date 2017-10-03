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


### Crear un nuevo articulo POST /themes

> Admite varias veces el mismo articulo, pero no llamadas sin articulo o con articulo vacío.

> Ejemplo: POST /artículos {id}


| 	Entrada	|	Respuesta	|	Respuesta sin tema	|
| 	-----	|	:-------------:	|	-----:	|
| 	themeName: String Nombre del tema	|	CREATED (201)	|	{"error"="ThemeFieldInvalidException"}	|


