# Welcome to the GraphicAnyChart wiki!

The purpose of this class is to use Any Chart graphs in PHP.
All settings are done from Any Chart graphics options according to:

`https://www.anychart.com/`

The `testGraphics2.php` file is an example of using the class.

![Exemple](https://github.com/alfZone/graphic/blob/main/images/textCloud.JPG)

## Create object

 To create an object use

`//Class constructor`

`$gr = new GraphicAnyChart();`

## AnyChart Graphics configurations

All settings are done using AnyChart graphics rules

`//send options to chart - see AnyChart charts for details`

`$opt="
  // set a chart title
  chart.title('Ativities')
  // set an array of angles at which the words will be laid out
  chart.angles([0, 90])
  // enable a color range
  chart.colorRange(true);
  // set the color range length
  chart.colorRange().length('80%');
";`

`$gr->setOptions($opt);`

## Add AnyChart js library

The AnyChart graphics js library is mandatory and has to be included in the HTML page.

`<?php echo $gr->includes(); ?>`

## Sending the data

Data can be sent directly from a web service which responds in json format. The following example shows connecting to a web service and using the field "name" as a label and the value "num" as a value.

 `+ getDataJson($url,$key,$value,$category="")` - providing a url for a json webservice, a value for the label ($key) and a $value for the value, the data will be available to be used in a graph. The $category option is used to create a group of key in the footer of the graphic.

### Simple data with one label and on value

![pie](https://github.com/alfZone/graphic/blob/main/images/textCloudSimple.JPG)

**json webservice**

`[{"num":"360","name":"Administrator","numElements":17},{"num":"1478","name":"António José Lira Ramos Fernandes"},{"num":"19","name":"Carla Gandra"},{"num":"193","name":"Dores P. Silva"},{"num":"163","name":"Graça Cruz"},{"num":"11","name":"Guilherme Martins"},{"num":"5","name":"Helena Rodrigues"},{"num":"1","name":"Luisa Castro"},{"num":"4","name":"Maria Fernanda Martins da Silva"},{"num":"211","name":"Maria Humberto"},{"num":"57","name":"Maria Lima Ferreira"},{"num":"4","name":"Marília Vilas Boas "},{"num":"7","name":"Paulo Jorge Domingues"},{"num":"10","name":"Rafaela Afonso"},{"num":"28","name":"Ricardo Afonso"},{"num":"1","name":"Rosa Pires"},{"num":"5","name":"Sérgio Silva"}]`

`//Getting data using web service with json format`

`$gr->getDataJson("https://esmonserrate.org/public//stats/criadores","name","num");`

### Chart with categorys

![bars](https://github.com/alfZone/graphic/blob/main/images/textCloud.JPG)

If we want to draw a text cloud chart with footer showing categories, data can be acquired using the same method but providing a category field in json file.

`$gr1->getDataJson(https://esmonserrate.org/public//stats/artigos/meses/seccao","title","num","dataMes");`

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


## Draw the graph

The chart is drawn using a method specific to each chart type. In the following example, we draw a text cloud chart

`<?php echo $gr->tagCloudchart('cloud'); ?> `

`<div id="cloud" style="width: 900px; height: 500px;"></div>`

the other method for charts are:
* `+ tagCloudchart($id)` - draws a bar text cloud chart with the given data and as per the given options. $id is the HTML id

