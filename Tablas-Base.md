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

## datos_distrito
Esta tabla contiene datos socioeconómicos de los habitantes del distrito actual.
Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
codigo_distrito|numeric|Sí|Código del distrito actual|
poblacion|int|No|Número de habitantes|
pob_am|float|No|Población adulta mayor|
pob_pobre|float|No|Población en pobreza|

## denuncia_911
Esta tabla contiene datos sobre las denuncias de Covid 19 en cada distrito
Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
consecutivo|int|Sí|Denuncias consecutivas en un distrito|
cod_dist|numeric|No|Código del distrito actual|
direccion|varchar|No|Dirección de donde se realizó la denuncia|
fecha|date|No|Fecha en que se hizo la denuncia|
cantidad|int|No|Cantidad de denuncias en el distrito|

## escenario
Esta tabla ilustra las predicciones o proyecciones de casos activos de covid 19 en una fecha específica.
Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
fecha|date|Sí|Fecha en el que se lleva a cabo los escenarios|
optimista|float|No|Predicción del menor número de contagios para la fecha|
pesimista|float|No|Predicción del mayor número de contagios para la fecha|

## morbilidad_distrito
Esta tabla contiene la tasa de morbilidad del distrito actual
Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
codigo_distrito|numeric|No|Código del distrito|
morbilidad|float|No|Cantidad de personas que se enferman en el distrito en relación a la población total|

## poblado
Esta tabla contiene la cantidad de habitantes de un pueblo, cantón y provincia específico; así como sus coordenadas.
Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
ogc_fid|int|Sí|Identificador de objeto geoespacial|
wkb_geometry|geometry|No|Serie de puntos geométricos que conforman la figura del poblado en el mapa|
objectid|int|No|Identificador de objeto geoespacial|
poblac_|int|No|Identificador de poblado|
provincia|varchar|No|Provincia actual|
canton|varchar|No|Cantón actual|
pueblo|varchar|No|Pueblo actual|
poblac_id|int|No|Identificador de poblado|
x|float|No|Coordenada x|
y|float|No|Coordenada y|

## provincia
Esta tabla contiene información de la provincia actual y sus dimensiones en el mapa de Costa Rica.
Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
ogc_fid|int|Sí|Identificador de objeto geoespacial|
wkb_geometry|geometry|No|Serie de puntos geométricos que conforman la figura de la provincia en el mapa|
fid|int|No|Identificador de objeto geoespacial|
nprovincia|varchar|No|Nombre de la provincia|
num_canto|float|No|Número de cantones que posee|
cod_prov|float|No|Código de la provincia|
shape_length|float|No|Largo de la figura|
shape_area|float|No|Área de la figura|

## nombre_tabla
Nombre        | Tipo de Dato | Permite nulos | Descripción
:-----------------------:|:-----------------------:|:-----------------------:|:-----------------------:
||||


