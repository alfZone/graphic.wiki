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

### Simple data with one label and on value

**json webservice**

`[{"num":"360","name":"Administrator","numElements":17},{"num":"1478","name":"António José Lira Ramos Fernandes"},{"num":"19","name":"Carla Gandra"},{"num":"193","name":"Dores P. Silva"},{"num":"163","name":"Graça Cruz"},{"num":"11","name":"Guilherme Martins"},{"num":"5","name":"Helena Rodrigues"},{"num":"1","name":"Luisa Castro"},{"num":"4","name":"Maria Fernanda Martins da Silva"},{"num":"211","name":"Maria Humberto"},{"num":"57","name":"Maria Lima Ferreira"},{"num":"4","name":"Marília Vilas Boas "},{"num":"7","name":"Paulo Jorge Domingues"},{"num":"10","name":"Rafaela Afonso"},{"num":"28","name":"Ricardo Afonso"},{"num":"1","name":"Rosa Pires"},{"num":"5","name":"Sérgio Silva"}]`

`//Getting data using web service with json format`

`$gr->getDataJson("https://esmonserrate.org/public//stats/criadores","name","num");`


## draw the graph

The chart is drawn using a method specific to each chart type. In the following example, we draw a pie chart

`<?php echo $gr->piechart('piechart'); ?> `

`<div id="piechart" style="width: 900px; height: 500px;"></div>`





