# INTRODUCCIÓN A DATA MINING CON RAPIDMINER 

- [x] Documentar conceptos básicos
- [ ] Documentar ejemplos



**PRINCIPAL REFERENCIA**

[RapidMiner: Data Mining Use Cases and Business Analytics Applications](http://libgen.io/get.php?md5=8f129cd6eb7db4e307cb14e38aaf36e5)  

Mas libros para tener a mano.  
- [Predictive Analytics and Data Mining: Concepts and Practice with RapidMiner](http://libgen.io/get.php?md5=af1be6b44232c7a8e1fe1ebee8842180)  
- [Exploring Data with RapidMiner](http://libgen.io/get.php?md5=ee570a1c2da554cc98dd75e10b05057f)  

# Rapidminer
[Descargar Rapidminer Community Edition]( https://rapidminer.com/products/comparison/)

### Roles en Rapidminer
|Rol|Definicion|
|----|---|
|regular| Attributes without a special role, i.e. those which simply describe the examples are called regular attributes and just leave out the role designation in most cases. Regular attributes are used as input variables for learning tasks.|
|id	| This is a special role, it acts as id attribute for the ExampleSet and it is usually unique in every example of the ExampleSet. The id role is used to clearly identify the examples of concerned ExampleSet. In this case the attribute adopts the role of an identifier and is called ID for short. Unique ids can be given to all the examples using the Generate ID operator.|
|label	| This is a special role, it acts as a target attribute for learning |operators e.g. the Decision Tree operator. Labels identify the examples in any way and they must be predicted for new examples that are not yet characterized in such a manner. The label is also called 'goal variable'. Target attribute  target variable|
|prediction	| This is a special role, it acts as predicted attribute of a learning scheme. For example when a predictive model is learnt through any learning operator and then it is applied using the Apply Model operator, in the output we have a new attribute with role prediction which holds the values of label predicted by the given model. The label and prediction attributes are also used for evaluating the performance of a model.|
|cluster|	 This is a special role, it indicates the membership of an example of the ExampleSet to a particular cluster. For example, the output of the k-Mean operator adds a column with cluster role.|
|weight	| This is a special role, it indicates the weight of the examples with regard to the label. Weights are used in learning processes to give different importance to examples with different weights. Attribute weights are used in numerous operators e.g. the Select By Weights operator. Weights can also be used in evaluating the performance of models e.g. the Performance operator has a use example weights parameter to consider the weight of examples during the performance evaluation process.|
|batch	| This is a special role, it indicates the membership to an example batch.|
|user defined|	 Any role can be provided by directly typing in the textbox instead of selecting a role from the dropdown menu. If 'ignore' is written in the textbox, that attribute will be ignored by the coming operators in the process. This is also a special role, thus it needs to be unique. To ignore multiple attributes unique roles can be assigned like ignore01, ignore02, igonre03 and so on.|

# Conceptos  
|x|Definicion|
|----|---|
|Concept |= Clase|
|Example|= Objeto|
### Clasificación de Modelos I
|x|Definicion|
|----|---|
|SUPERVISADOS|Existe una variable TARGET a predecir.Conocemos el resultado de donde queremos llegar, pero no el camino de cómo conseguirlo Ej Modelos de OCR en scanners.|
|NO-SUPERVISADOS	| No existe ninguna variable a predecir.Conocemos el camino y los datos históricos pero no conocemos el resultado futuro. Ej predicción de la demanda, predicción de la Bolsa de Comercio.|
|SEMI-SUPERVISADOS	 |Muchas veces se conoce la etiqueta (valor que toma la variable TARGET a predecir) de algunos casos en el set de datos. Pero no de otros. Generalmente MUCHOS casos sin etiquetar, y POCOS casos con etiquetas.De esta manera es posible clasificar aquellos casos sin etiquetas en base a aquellos pocos que se encuentran etiquetados. |

### Clasificación de Modelos II
|x|Definicion|
|----|---|
|Cluster Analysis (Descriptive)	| Segmenta elementos que son “similares en algún sentido  Se aplica ampliamente en Marketing y Empresas, que desean  segmentar el comportamiento de sus clientes y productos en  el mercado y realizar marketing directo y personalizado.  |
|Classification y Regression (Predictive Analytics)	|Es la tarea de generalizar una estructura de datos ya conocida,  para luego aplicar nueva data a ser clasificada.  Todos los modelos y software de anti-spam conocidos aplican  estas técnicas. Un mail se clasifica como SPAM o NO-SPAM .|
|Association|	  Método para descubrir nuevas relaciones entre variables de  una gran base de datos.  Ampliamente utilizada en supermercados por ejemplo y en  publicidad. Distribución de productos. |

### Algoritmos
|x|Definicion|
|----|---|
|Árboles de Decisión|	Es un modelo de predicción donde se  construyen diagramas lógicos en formas de  hojas, leyéndose de arriba hacia abajo,  hasta llegar a una decisión.  En el ámbito empresarial, se puede decir que  son diagramas de decisiones secuenciales que  muestran posibles resultados.|
|Redes Neuronales|Simulan en funcionamiento del cerebro  humano. Pueden encontrar patrones y segmentar base  de datos.  Ejemplos conocidos - Modelos de OCR en  scanners, detección de anomalías. |
|Inferencia Bayesiana| Generan modelos ampliamente utilizados en la Teoría de la Decisión.En base a evidencias (nuestros datos) intenta predecir de que una hipótesis sea cierta. Por ejemplo si alguien va a morir de un determinado tumor, si un cliente va a comprar un producto o no. Se utiliza el Teorema de Bayes.|
|Regresión Logística	| Ampliamente utilizada en Modelos de Scoring,  específicamente en análisis de riesgos, sector crediticio  y en Argentina lo utiliza el VERAZ.  Genera modelos de predicción basados en la  probabilidad que suceda un evento, ajustando los datos  a la función logística.|

![Algoritmos](http://web.utk.edu/~wfeng1/html/_images/mlalgs.png)
http://web.utk.edu/~wfeng1/html/algsummary.html

### Text Mining  
[Tutoriales introductorios]( http://vancouverdata.blogspot.com.ar/2010/11/text-analytics-with-rapidminer-loading.html)







# Data Viz
![Data visualization](http://img.labnol.org/di/data-chart-type.png)  
http://www.datavizcatalogue.com/
 