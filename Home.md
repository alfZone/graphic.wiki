# Welcome to the GraphicGoogle wiki!

The purpose of this class is to use google graphs in PHP.
All settings are done from google graphics options according to:

`https://developers.google.com/chart/interactive/docs/gallery`

The `testGraphics.php` file is an example of using the class.

![Exemple](https://github.com/alfZone/graphics/blob/main/images/graphics.png)

## Create object

 To create an object use

`//Class constructor`

`$gr = new GraphicGoogle();`

## Google Graphics configurations

All settings are done using google graphics rules

`//send options to chart - see google charts for details`

`$opt="{`
  `title: 'As minhas atividades',`
  `is3D: true,`
`}";`

`$gr->setOptions($opt);`

## Add google js library

The google graphics js library is mandatory and has to be included in the HTML page.

`<?php echo $gr->includes(); ?>`

## Sending the data

Data can be sent directly from a web service which responds in json format. The following example shows connecting to a web service and using the field "name" as a label and the value "num" as a value.

 `+ getDataJson($url,$key,$valueLista, $col="")` - providing a url for a json webservice, a value for the label ($key) and a $valueList for the list of values, the data will be available to be used in a graph. The $col option is used to create a pivot table in which the values ​​of the $col field will be displayed in the columns

### Simple data with one label and on value

![pie](https://github.com/alfZone/graphics/blob/main/images/pie.JPG)

**json webservice**

`[{"num":"360","name":"Administrator","numElements":17},{"num":"1478","name":"António José Lira Ramos Fernandes"},{"num":"19","name":"Carla Gandra"},{"num":"193","name":"Dores P. Silva"},{"num":"163","name":"Graça Cruz"},{"num":"11","name":"Guilherme Martins"},{"num":"5","name":"Helena Rodrigues"},{"num":"1","name":"Luisa Castro"},{"num":"4","name":"Maria Fernanda Martins da Silva"},{"num":"211","name":"Maria Humberto"},{"num":"57","name":"Maria Lima Ferreira"},{"num":"4","name":"Marília Vilas Boas "},{"num":"7","name":"Paulo Jorge Domingues"},{"num":"10","name":"Rafaela Afonso"},{"num":"28","name":"Ricardo Afonso"},{"num":"1","name":"Rosa Pires"},{"num":"5","name":"Sérgio Silva"}]`

`//Getting data using web service with json format`

`$gr->getDataJson("https://esmonserrate.org/public//stats/criadores","name","num");`

### Chart with two or more series

![bars](https://github.com/alfZone/graphics/blob/main/images/multiBars.JPG)

If we want to draw a graph with multiple series, data can be acquired using the same method but providing a list of fields in json file.

`$grc->getDataJson("https://esmonserrate.org/public//stats/criadores/2ultimos","name","Três Anos antes,Dois Anos antes,Ultimo Ano,Ano Atual");`

**json webservice**

`[{"created_by":"62","name":"Administrator","Três Anos antes":"63","Dois Anos antes":"63","Ultimo Ano":"67","Ano Atual":"4","numElements":17},{"created_by":"67","name":"António José Lira Ramos Fernandes","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"73","Ano Atual":"23"},{"created_by":"70","name":"Guilherme Martins","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"0","Ano Atual":"0"},{"created_by":"72","name":"Maria Fernanda Martins da Silva","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"0","Ano Atual":"0"},{"created_by":"73","name":"Helena Rodrigues","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"0","Ano Atual":"0"},{"created_by":"75","name":"Paulo Jorge Domingues","Três Anos antes":"1","Dois Anos antes":"1","Ultimo Ano":"0","Ano Atual":"0"},{"created_by":"76","name":"Luisa Castro","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"0","Ano Atual":"0"},{"created_by":"77","name":"Maria Humberto","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"0","Ano Atual":"0"},{"created_by":"80","name":"Graça Cruz","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"0","Ano Atual":"0"},{"created_by":"81","name":"Maria Lima Ferreira","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"0","Ano Atual":"0"},{"created_by":"82","name":"Sérgio Silva","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"0","Ano Atual":"0"},{"created_by":"83","name":"Carla Gandra","Três Anos antes":"2","Dois Anos antes":"2","Ultimo Ano":"9","Ano Atual":"0"},{"created_by":"106","name":"Dores P. Silva","Três Anos antes":"61","Dois Anos antes":"61","Ultimo Ano":"35","Ano Atual":"0"},{"created_by":"107","name":"Marília Vilas Boas ","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"4","Ano Atual":"0"},{"created_by":"108","name":"Rafaela Afonso","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"6","Ano Atual":"4"},{"created_by":"110","name":"Rosa Pires","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"0","Ano Atual":"1"},{"created_by":"111","name":"Ricardo Afonso","Três Anos antes":"0","Dois Anos antes":"0","Ultimo Ano":"15","Ano Atual":"13"}]`

### Create a graphc with a pivot table

If we want to cross series in a table, we don't need to pre-prepare the json file. We send the $col parameter that corresponds to the value we want in the columns and the class builds the pivot table.

`$gr->getDataJson("https://esmonserrate.org/public//stats/artigos/meses/seccao","dataMes","num","title");`

![area pivot](https://github.com/alfZone/graphics/blob/main/images/area.JPG)

**json webservice**

`[
{"dataMes":"2022-04","title":"Notícias e Eventos","num":"6","numElements":24},
{"dataMes":"2022-03","title":"Notícias e Eventos","num":"10"},
{"dataMes":"2022-03","title":"Oferta formativa","num":"4"},
{"dataMes":"2022-03","title":"Aplicações","num":"1"},
{"dataMes":"2022-02","title":"Documentos","num":"1"},
{"dataMes":"2022-02","title":"Biblioteca Escolar","num":"1"},
{"dataMes":"2022-02","title":"Notícias e Eventos","num":"13"},
{"dataMes":"2022-02","title":"SPO","num":"1"},
{"dataMes":"2022-02","title":"Aplicações","num":"1"},
{"dataMes":"2022-01","title":"Biblioteca Escolar","num":"2"},
{"dataMes":"2022-01","title":"Notícias e Eventos","num":"4"},
{"dataMes":"2022-01","title":"Aplicações","num":"1"},
{"dataMes":"2021-12","title":"Biblioteca Escolar","num":"1"},
{"dataMes":"2021-12","title":"Notícias e Eventos","num":"15"},
{"dataMes":"2021-12","title":"Oferta formativa","num":"1"},
{"dataMes":"2021-11","title":"Documentos","num":"11"},
{"dataMes":"2021-11","title":"Notícias e Eventos","num":"15"},
{"dataMes":"2021-11","title":"Oferta formativa","num":"41"},
{"dataMes":"2021-11","title":"Equipa de Avaliação Interna e Promoção da Qualidade (EAIPQ)","num":"8"},
{"dataMes":"2021-11","title":"Aplicações","num":"14"},
{"dataMes":"2021-11","title":"Contactos","num":"9"},
{"dataMes":"2021-10","title":"Biblioteca Escolar","num":"5"},
{"dataMes":"2021-10","title":"Notícias e Eventos","num":"13"},
{"dataMes":"2021-09","title":"Notícias e Eventos","num":"6"}
]`

**pivot table**

`[['dataMes','Notícias e Eventos','Oferta formativa','Aplicações','Documentos','Biblioteca Escolar','SPO','Equipa de Avaliação Interna e Promoção da Qualidade (EAIPQ)','Contactos'],['2022-04',6,0,0,0,0,0,0,0],['2022-03',10,4,1,0,0,0,0,0],['2022-02',13,0,1,1,1,1,0,0],['2022-01',4,0,1,0,2,0,0,0],['2021-12',15,1,0,0,1,0,0,0],['2021-11',15,41,14,11,0,0,8,9],['2021-10',13,0,0,0,5,0,0,0],['2021-09',6,0,0,0,0,0,0,0]]);`


## draw the graph

The chart is drawn using a method specific to each chart type. In the following example, we draw a pie chart

`<?php echo $gr->piechart('piechart'); ?> `

`<div id="piechart" style="width: 900px; height: 500px;"></div>`

the other method for charts are:
`* + barchart($id) - draws a bar chart with the given data and as per the given options. $id is the HTML id`
   `+ candlestickChar($id) - draws a candlestick chart with the given data and according to the given options. $id is the HTML code`
   `+ comboChart($id) - Draws a combo tchart with the given data and according to the given options. $id is the HTML code`
   `+ corechart($id) - draws a area chart with the given data and according to the given options. $id is the HTML code`
   `+ gauge($id) - draws a graph with pressure gauges with the given data and according to the given options. $id is the HTML code`
   `+ piechart($id) - draws a pie chart with the given data and as per the given options. $id is the HTML id`



