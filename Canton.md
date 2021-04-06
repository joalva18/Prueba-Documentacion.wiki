## canton
Esta tabla contiene información sobre territorios indígenas, su cantidad de habitantes, el nombre del pueblo, su representación legal y área.

Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
 |ogc_fid |int |Sí |Identificador de objeto geoespacial
|wkb_geometry|geometry|No|Serie de puntos geométricos que conforman la figura del cantón en el mapa.
objectid|int|No|Identificador de objeto geoespacial
cod_prov|varchar|No|Código de la  provincia
cod_cant|varchar|No|Código del cantón
nom_prov|varchar|No|El nombre de la provincia
nom_cant_1|varchar|No|El nombre del cantón 




## datos_pais
Se almacenarán los datos referentes a cada día en específico con respecto a la cantidad de personas hospitalizadas en nuestro país. En la tabla se diferencian los hospitalizados en “salón” a los que se encuentran en Unidad de Cuidados Intensivos y además agrega el índice de positividad.

Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
 | fecha|date | No|Día en el cual se reportan los datos.
casos_salon|int|Sí|Cantidad de personas hospitalizadas en salón.
casos_uci|int|Sí|Cantidad de personas hospitalizadas en una Unidad de Cuidados Intensivos.
indice_positividad|float|Sí|Porcentaje de personas que dan positivo en la prueba de COVID-19 entre todas las personas que se hicieron la prueba


## distrito
Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
 |ogc_fid |int |No |Identificador de objeto geoespacial
wkb_geometry|geometry|Sí|Serie de puntos geométricos que conforman la figura del cantón en el mapa.
objectid|int|Sí|Identificador de objeto geoespacial
cod_prov|varchar|Sí|Código de la provincia
cod_cant|varchar|Sí|Código del cantón
cod_dist|varchar|Sí|Código del distrito (solo distrito, sin prefijo de cantón y provincia).
codigo|varchar|Sí|Código de distrito completo en formato de hilera
nom_prov|varchar|Sí|Nombre de la provincia 
nom_cant|varchar|Sí|Nombre del cantón
nom_dist|varchar|Sí|Nombre del distrito
id|int|Sí|Id del distrito.
codigo_distr|int|Sí|Código del distrito completo en formato numérico.


## hogar
Se almacenarán los datos referentes a un lugar en específico. Dentro de esta tabla se ubican diferentes datos como lo son la provincia, cantón, distrito y la dirección exacta donde se ubica el lugar. Además de esto, se almacenará la latitud y longitud para conocer la ubicación exacta. 
Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
 |provincia |varchar |Sí |Nombre de la provincia
canton|varchar|Sí|Nombre del cantón




















