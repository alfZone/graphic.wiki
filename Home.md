# Welcome to the GraphicGoogle wiki!

The purpose of this class is to use google graphs in PHP.
All settings are done from google graphics options according to:

`https://developers.google.com/chart/interactive/docs/gallery`

The `testGraphics.php` file is an example of using the class.

![Exemple](https://github.com/alfZone/graphics/blob/main/images/graphics.png)

## Create object

 To create an object use

`//Create the class`

`$gr = new GraphicGoogle();`

## Google configurations

All configuratons are made using the google graphics rules

`//send the options for the graphic - see google graphics for more details

$opt="{
  title: 'As minhas atividades',
  is3D: true,
}";
$gr->setOptions($opt);`

The google graphics js libery is mandatory and can be include os de <head> fo de HTML page.

`<?php echo $gr->includes(); ?>`

The date can be read directely from a json web service. The next exemple show the conection to a web service and the use of field "name" and de value "num".

### json webservice

`[{"num":"360","name":"Administrator","numElements":17},{"num":"1478","name":"António José Lira Ramos Fernandes"},{"num":"19","name":"Carla Gandra"},{"num":"193","name":"Dores P. Silva"},{"num":"163","name":"Graça Cruz"},{"num":"11","name":"Guilherme Martins"},{"num":"5","name":"Helena Rodrigues"},{"num":"1","name":"Luisa Castro"},{"num":"4","name":"Maria Fernanda Martins da Silva"},{"num":"211","name":"Maria Humberto"},{"num":"57","name":"Maria Lima Ferreira"},{"num":"4","name":"Marília Vilas Boas "},{"num":"7","name":"Paulo Jorge Domingues"},{"num":"10","name":"Rafaela Afonso"},{"num":"28","name":"Ricardo Afonso"},{"num":"1","name":"Rosa Pires"},{"num":"5","name":"Sérgio Silva"}]`

`//send the data using json web service`
`$gr->getDataJson("https://esmonserrate.org/public//stats/criadores","name","num");`

The chart is draw using a specific method for each tipe of char. On the above example we draw a pie chart

`<?php echo $gr->piechart('piechart'); ?> `
`<div id="piechart" style="width: 900px; height: 500px;"></div>`





