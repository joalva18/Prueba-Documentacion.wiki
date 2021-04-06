## acumulado_distrito
Se almacenarán los datos referentes a la acumulación de todos la información en general con respecto a cada distrito de nuestro país. En esta tabla se tiene control de datos como los casos diarios, cantidad total de casos acumulados, fallecidos, activos, casos del día, órdenes sanitarias y muchos otros más con cada día en específico.

Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
fecha | date | No | Día en el cual se reportan los datos|
codigo_distrito|int|No|Código del distrito|
cantidad|int|Sí|Casos acumulados|
recuperados|int|Sí|Casos recuperados|
fallecidos|int|Sí|Casos de personas fallecidas|
activos|int|Sí|Casos activos|
caso_dia|int|Sí|Casos nuevos|
cant_ord_pers|int|Sí|Cantidad de órdenes sanitarias a personas|
cant_den_pers|int|Sí|Cantidad de denuncias a personas|
cant_ord_est|int|Sí|Cantidad de órdenes sanitarias a locales o establecimientos|
cant_den_est|int|Sí|Cantidad de denuncias a locales o establecimientos|
coef_var|float|Sí|Indica el porcentaje de variación de los casos activos en un distrito por semana, e indica si el distrito presenta variaciones importantes en el tiempo|
ta|int|Sí|Tasa de ataque|
pendiente|int|Sí|Indica el comportamiento de la pendiente de casos activos por covid 19 en el distrito, expresado en un porcentaje|
condicion|varchar|Sí|Nivel de alerta del distrito como amarillo o  naranja|
grupo|varchar|Sí|Índice socio sanitario: muy bajo, bajo, medio, alto, muy alto|
poblacion|int|Sí|Población de un distrito|


## nombre_tabla

Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
 | | | |


