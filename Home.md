### Introducción

> HTML y CSS trabajan juntos para lograr mostrar la información de una
> forma agradable con el objetivo de que el navegante se quede en el
> página y acceda a leer, ver y/o escuchar la propuesta.

![](media/image1.png){width="6.301084864391951in"
height="3.4843744531933507in"}\
HTML es un lenguaje de etiquetas (o tags) que estructura la información
que se desea mostrar

### Estructura

> Una página escrita en HTML debe seguir una estructura bien definida
> para poder ser interpretada correctamente por el navegador y así
> obtener el resultado esperado.
>
> Esta estructura o “esqueleto” es obligatoria, debe cumplirse a
> rajatabla e incluye tanto un orden en la escritura de la página como
> también un “diseño” de escritura que contempla la
> identación/tabulación del contenido.

![](media/image2.png){width="5.004944225721784in"
height="4.796874453193351in"}

-   Html: indica al navegador que es un documento del tipo HTML

-   Head/Cabecera: incluye información técnica sobre el documento,
    destinada al navegador.

-   Body/Cuerpo: es el contenido del documento

![](media/image3.jpeg){width="5.905555555555556in"
height="2.118661417322835in"}estructura básica

En cuanto a secciones vemos en la Figura 5 la sección head donde se
incluyen las directivas para el navegador, es decir, aquellas etiquetas
de configuración para el navegador que le van a indicar datos “técnicos”
respecto a la forma en que se espera que se visualice la página.

> Entonces, en head va la información técnica para el navegador, donde
> le indicamos la forma en que debe ser visualizada la información, por
> ejemplo, donde encontrar el archivo CSS que se utiliza en nuestra
> página, qué lenguaje utilizamos en el contenido, cuál es el título a
> mostrar en la pestaña de la página, etc. y en el body va el desarrollo
> de nuestra página web.

![](media/image4.png){width="6.27084864391951in"
height="2.0416666666666665in"}3

> Las etiquetas estructurales son pocas y sirven para indicarle al
> navegador el tipo de archivo que está recibiendo (al fin de cuentas
> una páginas web es un archivo!).
>
> En la Figura 7 podemos apreciar 3 etiquetas:
>
> &lt;!DOCTYPE html&gt; esta etiqueta perteneciente a HTML 5 es la
> etiqueta de declaración de tipo de documento y determina el modo de
> visualización del documento (no ahondaremos en ello, solo es necesario
> saber que es una etiqueta obligatoria y necesaria para mantener la
> compatibilidad de nuestra página web con HTML 5)
>
> &lt;html&gt; y &lt;/html&gt; estas 2 etiquetas obligatorias indican el
> comienzo y la finalización del código HTML de nuestra página web.
> &lt;html&gt; debe ir justo después de la etiqueta
>
> &lt;!DOCTYPE html&gt; antes que cualquier otra línea de código
> (exceptuando &lt;!DOCTYPE html&gt;. Y la etiqueta &lt;/html&gt; es la
> etiqueta de finalización del documento, por lo tanto será la última
> línea de código de nuestra página web.

#### **Etiquetas**

> Una etiqu eta HTML es un tipo de componente básico del lenguaje HTML
> que delimita una región a la cual se le aplicará las directivas de
> visualización que contenga dicha etiqueta.
>
> La mayoría de las etiquetas envuelven a su región con 2 componentes
> denominados etiqueta de apertura y etiqueta de cierre
>
> La etiqueta de apertura se encuentra comprendida entre &lt;&gt;
>
> La etiqueta de cierre se encuentra comprendida entre &lt;/&gt;, es
> decir, que se agrega delante del nombre de la etiqueta una /
>
> A su vez, una etiqueta puede contener en su región a otras etiquetas
> armando una verdadera estructura “árbol” con ramas y subramas. De
> hecho un documento HTML puede ser visto como un “árbol” de etiquetas
> HTML! Por ejemplo, en la figura 7 podemos ver que dentro de las
> etiquetas de &lt;head&gt;&lt;/head&gt; se encuentra la etiqueta
> &lt;title&gt;&lt;/title&gt;.

#### Elemento HTML

![](media/image5.jpeg){width="6.2423545494313215in"
height="1.9390616797900262in"}

#### Resumen:

-   Son fragmentos de texto rodeados por &lt; &gt;

-   Se utilizan para escribir código HTML

-   HTML existen etiquetas de apertura y etiquetas de cierre, tienen la
    forma:

> &lt;etiqueta&gt; &lt;/etiqueta&gt;. Donde &lt;etiqueta&gt; es la
> etiqueta de apertura y &lt;/etiqueta&gt; es la etiqueta de cierre
> indicada por la diagonal

-   HTML tiene definidas gran variedad de etiquetas para distintos usos.

-   Son marcaciones hechas en el documento, que señalan una porción de
    éste como un elemento

### Cómo escribir y ejecutar código HTML

Instalar visual studio code con live server

Etiquetas más utilizadas
========================

### Etiquetas estructurales

  --------------------------------------------------------------------------------------------------------------------------------------------------------
  > Etiqueta                      > Descripción                                                                   > Ejemplo
  ------------------------------- ------------------------------------------------------------------------------- ----------------------------------------
  > &lt;!doctype html&gt;         > Indica que el documento es del tipo HTML 5                                    

  > &lt;html&gt;&lt;/html&gt;     > Es la raíz del documento. Todos los demás elementos están contenidos en el.   

  > &lt;head&gt;&lt;/head         > Es la sección en la cual se incorporan los metadatos del documento            
  >                                                                                                               
  > &gt;                                                                                                          

  > &lt;title&gt;&lt;/title&gt;   > Título del documento                                                          > &lt;title&gt;Mi página&lt;/title&gt;

  > &lt;body&gt;&lt;/body         > Es la raíz del contenido visible al usuario                                   
  >                                                                                                               
  > &gt;                                                                                                          
  --------------------------------------------------------------------------------------------------------------------------------------------------------

> Como ya hemos visto, las etiquetas estructurales se utilizan para la
> creación del documento HTML.

Las etiquetas de texto, que al igual que todas las que veremos a
continuación, se utilizan en la sección BODY del documento

### Etiquetas de texto

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  > Etiqueta                         > Descripción                                                                                    > Ejemplo
  ---------------------------------- ------------------------------------------------------------------------------------------------ ----------------------------------------------------
  > &lt;h1&gt;&lt;/h1&gt;            > Encabezados desde el tipo 1, al 6. Cada documento HTML debe contener un único encabezado h1.   > &lt;h2&gt;El subtítulo&lt;/h2&gt;
  >                                                                                                                                   
  > …                                                                                                                                 
  >                                                                                                                                   
  > &lt;h6&gt;&lt;/h6&gt;                                                                                                             

  > &lt;p&gt;&lt;/p&gt;              > Párrafo                                                                                        > &lt;p&gt;Este es un párrafo&lt;/p&gt;

  > &lt;blockquote&gt;               > Texto citado desde una fuente externa                                                          > &lt;blockquote&gt;Lorem ipsum&lt;/blockquote&gt;
  >                                                                                                                                   
  > &lt;/blockquote&gt;                                                                                                               

  > &lt;em&gt;&lt;/em&gt;            > Texto enfatizado                                                                               > &lt;em&gt;Enfatizado&lt;/em&gt;

  > &lt;strong&gt;&lt;/stro ng&gt;   > Texto importante (mayor énfasis)                                                               > &lt;strong&gt;Importante&lt;/strong&gt;
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Etiquetas de lista

  --------------------------------------------------------------------------------------------------------
  > Etiqueta                > Descripción                                  > Ejemplo
  ------------------------- ---------------------------------------------- -------------------------------
  > &lt;ul&gt;&lt;/ul&gt;   > Lista desordenada (con viñetas)              > &lt;ul&gt;
                                                                           >
                                                                           > &lt;li&gt;Item 1&lt;/li&gt;
                                                                           >
                                                                           > &lt;/ul&gt;

  > &lt;ol&gt;&lt;/ol&gt;   > Lista ordenada (con numeración)              > &lt;ol&gt;
                                                                           >
                                                                           > &lt;li&gt;Item 1&lt;/li&gt;
                                                                           >
                                                                           > &lt;/ol&gt;

  > &lt;li&gt;&lt;/li&gt;   > Item de una lista (ordenada o desordenada)   
  --------------------------------------------------------------------------------------------------------

### Etiquetas de enlace

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  > Etiqueta              > Descripción                                                                                                   > Ejemplo
  ----------------------- --------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------
  > &lt;a&gt;&lt;/a&gt;   > Enlace a un recurso (puede ser otro documento html, una imagen, un PDF, etc)                                  > &lt;a href=”&lt;url del recurso&gt;”&gt;Texto a mostrar al usuario&lt;/a&gt;

  > &lt;img&gt;           > Muestra una imagen en el documento. La imagen NO está en el documento, sino que se “enlaza” desde el mismo.   > &lt;img src=”&lt;url de la imagen&gt;”
                                                                                                                                          >
                                                                                                                                          > /&gt;
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

> **&lt;img src=”pwm/clase04/newSorbetes/images/logo.svg” alt=”logo de
> la empresa”&gt; img** es el nombre de la etiqueta (tag) que se utiliza
> para mostrar imágenes.

**src y alt** son atributos. Los atributos “ayudan” a la etiqueta para
que puedan cumplir su función ya que sola no podría. En este caso, el
atributo src permite indicar la ruta y nombre del archivo que la
etiqueta img va a tener que mostrar

#### Ruta relativa

> Depende del lugar donde se encuentra el archivo html que contiene la
> etiqueta con este atributo. La ruta del archivo (en este caso la
> imagen) se declara teniendo como punto de partida la ubicación del
> archivo desde el que se llama a la etiqueta. Si el archivo se
> encuentra en una subcarpeta, se indica directamente el nombre de la
> subcarpeta y sigue la ruta (como muestra el ejemplo, “pwm” es una
> subcarpeta de la ubicación del archivo html). Si el archivo se
> encuentra en ubicaciones superiores al origen del llamado (carpeta
> donde esta el html) entonces se sube de nivel mediante la expresión
> “../” y se utilizan tantos ../ como niveles haya que subir.

![](media/image6.png){width="2.8481649168853895in"
height="3.3593744531933507in"}

&lt;img src=”../static/images/gnu-head-mini.png” alt=”mi primer
imagen”&gt;

#### Ruta absoluta

> Las rutas absolutas se empiezan desde el origen de carpetas, si el
> sistema operativo utilizado es un Windows, generalmente será la unidad
> de disco C:\\
>
> ![](media/image7.png){width="2.5833333333333335in"
> height="2.15625in"}Así que en lugar de empezar desde la ubicación del
> archivo html, se comienza desde la raíz. El problema con este tipo de
> especificación de ruta es que el origen puede cambiar dependiendo de
> la computadora donde se encuentre el sitio web con lo que es más
> probable que haya que hacer grandes modificaciones al migrar el
> proyecto desde la computadora de desarrollo hacia el ambiente
> productivo.

![](media/image8.jpeg){width="4.708333333333333in"
height="1.6652777777777779in"}

> *Ejemplo*

#### &lt;a&gt;&lt;/a&gt;

> La etiqueta &lt;a&gt;&lt;/a&gt; se utiliza para crear enlaces entre
> diferentes páginas y también entre diferentes secciones de una misma
> página (anclas).
>
> Requiere de un atributo para poder hacer su trabajo, el mismo es href
> y será el encargado de indicar la dirección url o ancla al cual se
> debe dirigir el navegador cuando el usuario hace clic sobre el enlace.
>
> Enlaces a otras páginas
>
> **&lt;a [href=”http://www.google.com](http://www.google.com/)”&gt;Ir a
> Google&lt;/a&gt;**

#### Anclas

> Un ancla es un elemento (etiqueta) identificada con un id al que hace
> referencia un enlace (&lt;a&gt;&lt;/a&gt;) con el objetivo de
> permitirle al usuario moverse por el sitio sin necesidad de scroll.
>
> Pasos para crear un ancla y enlace al ancla

1.  Identificar al elemento ancla con un id: &lt;h2
    id=”subtitulo1”&gt;Subtítulo 1&lt;/h2&gt;

2.  Crear el enlace al ancla: &lt;a href=”\#subtitulo1”&gt;Ir al
    subtítulo 1&lt;/a&gt;

### Etiquetas de tablas

  ---------------------------------------------------------------------------------------------------------------------------------
  > Etiqueta                  > Descripción                                                      > Ejemplo
  --------------------------- ------------------------------------------------------------------ ----------------------------------
  > &lt;table&gt;&lt;/table   > Indica el comienzo y fin de una tabla                            

  > &gt;                                                                                         

  > &lt;tr&gt;&lt;/tr&gt;     > Indica el comienzo y fin de una fila (va dentro del tag table)   > &lt;table&gt;
                                                                                                 >
                                                                                                 > &lt;tr&gt;&lt;/tr&gt;
                                                                                                 >
                                                                                                 > &lt;/table&gt;

  > &lt;td&gt;&lt;/td&gt;     > Indica el comienzo y fin de una columna (va dentro del tag tr)   > &lt;table&gt;
                                                                                                 >
                                                                                                 > &lt;tr&gt;
                                                                                                 >
                                                                                                 > &lt;td&gt;Columna 1&lt;/td&gt;
                                                                                                 >
                                                                                                 > &lt;/tr&gt;
                                                                                                 >
                                                                                                 > &lt;/table&gt;

  > &lt;th&gt;&lt;/th&gt;     > Igual que td, pero para columnas del encabezado                  
  ---------------------------------------------------------------------------------------------------------------------------------

> Las tablas son muy utilizadas para mostrar información. Una tabla está
> formada por un conjunto de etiquetas como se puede apreciar, valga la
> redundancia, en la tabla precedente.

### Etiquetas contenedoras

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------
  > Etiqueta                    > Descripción                                                                        > Ejemplo
  ----------------------------- ------------------------------------------------------------------------------------ ------------------------------------------------
  > &lt;div&gt;&lt;/div&gt;     > Es una división del documento, sin una semántica específica, es un contenedor de   > &lt;div&gt;Este es un
                                                                                                                     >
                                                                                                                     > &lt;a&gt;enlace&lt;/a&gt;&lt;/div&gt;

                                > otros elementos.                                                                   

  > &lt;span&gt;&lt;/span&gt;   > Es un contenedor genérico sin un significado semántico en particular.              > &lt;span&gt;Es un contenedor que puede tener
                                                                                                                     >
                                                                                                                     > &lt;a&gt;enlace&lt;/a&gt;&lt;/span&gt;
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Etiquetas contenedoras

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------
  > Etiqueta                    > Descripción                                                                        > Ejemplo
  ----------------------------- ------------------------------------------------------------------------------------ ------------------------------------------------
  > &lt;div&gt;&lt;/div&gt;     > Es una división del documento, sin una semántica específica, es un contenedor de   > &lt;div&gt;Este es un
                                                                                                                     >
                                                                                                                     > &lt;a&gt;enlace&lt;/a&gt;&lt;/div&gt;

  > &lt;span&gt;&lt;/span&gt;   > Es un contenedor genérico sin un significado semántico en particular.              > &lt;span&gt;Es un contenedor que puede tener
                                                                                                                     >
                                                                                                                     > &lt;a&gt;enlace&lt;/a&gt;&lt;/span&gt;
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------

> Las etiquetas contenedoras son muy utilizadas ya que permiten dividir
> (y a la vez agrupar) el código. Estas divisiones luego son
> aprovechadas para agregar diseño mediante hojas de estilo y también
> interacción mediante la programación javascript.

###  Atributos

> Sobre atributos ya adelantamos algo cuando aprendimos sobre las
> etiquetas de enlaces e imágenes. Los atributos trabajan junto a las
> etiquetas para ampliar y/o complementar su funcionamiento.
>
> En el caso de los atributos src y href, permiten que las etiquetas img
> y a puedan ubicar el recurso al que hacen referencia. Sin embargo, no
> son las únicas etiquetas que se
>
> benefician al incluir estos atributos, a continuación algunos
> ejemplos:

#### &lt;link rel="stylesheet" href="main.css"&gt;

#### &lt;script src="programa.js"&gt;&lt;/script&gt;

> Esta es otra etiqueta que se utiliza en el head y sirve para declarar
> el archivo de javascript que se utilizará en la página. En este caso
> se utiliza el atributo src indicando el nombre y ruta del archivo js.

#### Class

> Una clase es la definición de un estilo que puede aplicarse a
> etiquetas html. Casi cualquier tipo de etiqueta puede incluir una o
> varias clases.
>
> Una clase puede ser incluída en más de una etiqueta y una etiqueta
> puede tener más de una clase asociada.
>
> La clase indica un determinado comportamiento estético que tendrán los
> elementos que la utilicen.

![](media/image9.jpeg){width="5.905555555555556in"
height="5.9545395888014in"}

> Luego dentro del archivo de hoja de estilo, cada class se indicará con
> un punto delante:
>
> .footer {
>
> …
>
> }
>
> Pero esto lo veremos más adelante.

#### id

> El atributo id identifica a una etiqueta en particular y tiene varios
> usos. Por un lado como vimos al hablar de anclas, puede ser utilizado
> para identificar un ancla. Además se utiliza en css (hoja de estilo)
> para agregar estilo a una etiqueta determinada y finalmente se suele
> utilizar en javascript, también para identificar a un elemento.

![](media/image10.jpeg){width="5.905555555555556in"
height="5.463629702537183in"}

Fundamentos de las hoja de estilos CSS
======================================

> Una hoja de estilo CSS es un documento (archivo) que contiene los
> estilos que se van a utilizar en una o varias páginas web. En ella se
> detallan los estilos a aplicar a las diferentes etiquetas, ids y
> clases.

#### &lt;link rel="stylesheet" href="style.css"&gt;

![](media/image11.jpeg){width="6.297781058617673in"
height="1.265832239720035in"}

> ***Estructura básica de una hoja de estilos CSS***

![](media/image12.jpeg){width="5.03751968503937in" height="2.85in"}

-   Una hoja de estilo CSS puede contener una o varias Reglas CSS

-   Una Regla CSS puede contener uno o varias declaraciones

-   Cada declaración es una dupla clave-valor finalizada por un ;

-   Todas las declaraciones pertenecientes a un selector deben ir
    envueltas o contenidas en {}

-   Todo, absolutamente todo debe escribirse en minúsculas

![](media/image13.jpeg){width="4.5047779965004375in"
height="2.496874453193351in"}

#### Selectores

> Existe al menos 3 tipos de selectores:

-   Nombre de etiqueta html (directamente)

-   Clase (con .)

-   Id (con \#)

> Cuando el selector corresponde al nombre de una etiqueta html se
> escribe directamente. Cuando el selector corresponde al nombre de una
> clase debe estar antecedido por un punto (.). Ejemplo .nav
>
> Cuando el selector corresponde al nombre de un id debe estar
> antecedido por un numeral (\#) Ejemplo \#articulo

![](media/image14.jpeg){width="5.905555555555556in"
height="4.9811603237095365in"}

Principales estilos
===================

> Hay muchísimos estilos y en las Unidades 3 y 4 vamos a profundizar en
> muchos de ellos pero para empezar, vamos a conocer algunos estilos que
> permiten dar forma a textos y color al fondo de un elemento.

-   font-size: se utiliza para indicar el tamaño de la fuente. Se puede
    expresar tanto en unidades de medida absolutas como relativas. Las
    unidades absolutas son las que no dependen de ningún otro valor, por
    ejemplo píxel (px), centímetros (cm), milímetros (mm), etc. Las
    unidades de medida relativas, dependen del valor que tomen otros
    elementos, por ejemplo porcentaje del contenedor (%), cantidad de
    veces el tamaño de la letra por defecto (em), etc.

-   font-family: establece la fuente a utilizar, por ejemplo, Arial,
    Time New Roman, etc.

-   color: sirve para indicar el color de la fuente a utilizar. El color
    se puede expresar por su nombre para algunos casos, en hexadecimal
    o rgb.

-   background-color: color del fondo. Se aplica tanto a la página en
    general como a cada elemento en particular.

-   width: ancho del elemento, usualmente se indica en % o px.

-   height: altura del elemento.

-   text-align: alineación del texto. Puede ser left, center o right.

> En la imagen 25 hay algunas implementadas algunas de las propiedades.
