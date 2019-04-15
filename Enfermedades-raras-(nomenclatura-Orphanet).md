### Contexto
Este conjunto de datos se centra en las enfermedades raras con nomenclatura Orphanet. La enfermedad rara puede ser un trastorno, un síndrome de malformación, un síndrome clínico, una anomalía morfológica o biológica o una situación clínica particular que afecta a menos de 5 personas en una población de 10,000. Aproximadamente existen entre 6,000 y 8,000 enfermedades raras conocidas.

Orphanet se encarga de mantener la nomenclatura de las enfermedades raras (ER), esencial para mejorar la visibilidad e impulsar investigaciones que descubran mejores diagnósticos, tratamientos y cuidados para los afectados. Cada enfermedad rara con nomenclatura Orphanet tiene un identificador único y estable, conocido como el número ORPHA.

El portal de Orphanet [www.orpha.net](https://www.orpha.net) permite obtener a los usuarios acceder a la información de las ERs además de los genes, signos y síntomas, discapacidades asociadas a las ERs a través de un formulario de búsqueda.

### Título
Para este trabajo el nombre del dataset será: “**Enfermedades raras**”. El nombre es el que mejore define el contenido del dataset.

### Descripción del Dataset
Para realizar esta trabajo se aplica la técnica de web scraping en la página de [búsqueda de enfermedades raras](https://www.orpha.net/consor/cgi-bin/Disease_Search.php?lng=ES&search=Disease_Search_List) para recuperar la información asociada a cada ER. El software utilizado en este trabajo es: Python 3.7 [10] y Scrapy [12]. Scrapy es un Framework de código abierto y colaborativo para extraer datos de sitios web. Para instalar Scrapy abrimos una ventana de línea de comandos y ejecutamos el siguiente comando.

En primer lugar, para el rastreador creado con Scrapy respetan el archivo robots.txt se configura la siguiente opción en el fichero setting.py:

ROBOTSTXT_OBEY = True

Luego, cada vez que el rastreador intente descargar una página desde una URL no permitida, verá un mensaje como este:

DEBUG: Forbidden by robots.txt: GET http://website.com/login

Con esta configuración de un rastreador cortes procedemos a recopilar la información de enfermedades raras desde Orphanet. Así, en la página de "**búsqueda de ERs**" accedemos a cada uno de los enlaces de la lista alfabética (ALPHABETICAL LIST) de ERs. Cada enlace mostrará una página con un listado de ER. Seguimos cada enlace para acceder a la información particular de cada ER. En la Figura 1 se puede ver los enlaces que se siguen en la página de búsqueda de ERs.

<br>
<p align="center">
  <img src="https://raw.githubusercontent.com/emmuzoo/orphanetWebScraping/master/alphabetical_list.PNG"/><br>
  <b>Imagen 1.</b> Listado alfabético
</p>
<br>
<br>

En cada página de una ER se recupera la siguiente información:
1. Se recupera el nombre de la enfermedad del título de página.
2. Se recupera la información de la ER (OrphanNum, Synonyms, Prevalence, Age Of Onset, ICD10, OMIM, UMLS MeSH, GARD , MedDRA,) de la sección "ORPHA:<OrphaNum>". Donde OrphaNum es el número orphan de un ER.
3. Se recupera el enlace a PubMed del enlace "Publications in PubMed" en la sección "Additional information".
4. Se recupera el enlace de la página actual de la ER.

Los acrónimos ICD10 [3], OMIM [7], UMLS [14], MeSH [5], GARD [1] y MedDRA [4] hacen referencia a bases de datos, tesauros biomédicos. En las Figuras 2 y 3 se muestra la información que se recupera de cada página de una ER y la Tabla 1 de descripción de los campos.

<p align="center">
<img src="https://raw.githubusercontent.com/emmuzoo/orphanetWebScraping/master/disease.PNG"/>
<img src="https://raw.githubusercontent.com/emmuzoo/orphanetWebScraping/master/aditional_information.PNG"/><br>
  <b>Imagen 2. y 3.</b> Campos recolectado de la pagina de la enfermedad rara "Toxic oil syndrome"
</p>
<br>

### Representación gráfica
En primer lugar, para crear un proyecto con Scrapy en la línea de comandos ejecutamos lo siguiente:

scrapy startproject orphanetCrawler

Renombramos el directorio "orphanetCrawler" a "orphanetWebScraping". Posteriormente para crear el spider en la línea de comandos ejecutamos lo siguiente:

cd orphanetWebScraping

scrapy genspider -t crawl orphanet www.orpha.net

Como resultado obtenemos la siguiente estructura de directorios y ficheros:

orphanetCrawler

	scrapy.cfg

	orphanetCrawler

		__init__.py

		exporters.py		#ExportadoraCSV

		items.py

		middlewares.py

		pipelines.py

		settings.py			#Configuración

		spiders				#Directorioderastreadores

			orphanet.py		#Rastreador

Los ficheros importantes para la construcción del dataset son los siguientes:
1.	En el fichero setting.py configuramos el comportamiento cortés del rastreador con la siguiente opción: ROBOTSTXT_OBEY = True.
2.	En el fichero items.py se establecen los campos que va a tener el dataset.
3.	 En el fichero exporters.py está el código que exporta la información recolectada a un dataset en formato CSV.
4.	En el fichero orphanet.py está el código del rastreador que recupera la información de las ERs desde del portal de Orphanet.

Para crear el dataset ejecutamos en la línea de comandos lo siguiente:

scrapy crawl orphanet -o report.csv -t csv -s LOG_FILE=orphanCrawl.log

En la Figura 4 se muestra el proceso global de web scraping de este trabajo y en la Figura 5 se muestra la imagen que representa el dataset construido.

<p align="center">
  <img src="https://raw.githubusercontent.com/emmuzoo/orphanetWebScraping/master/OrphanetScraper.jpg"/><br>
  <b>Imagen 5.</b> Proceso de web.
</p>


<p align="center">
  <img src="https://raw.githubusercontent.com/emmuzoo/orphanetWebScraping/master/rared_diseases_zebra.png"/><br>
  <b>Imagen 4.</b> Enfermedades raras (<a href="https://www.rarediseasereview.org">www.rarediseasereview.org</a>)
</p>

### Contenido
El conjunto de datos consta de quince atributos y 9346 enfermedades obtenidos desde las página web de cada una de las ER, el período de tiempo de los datos dependerá de las actualizaciones que se realicen específicamente en cada una y del periodo de ejecución del crawler para extraer la información del portal www.orphanet.com.

|   No.   | Atributo     | Descripción                                                                 |
|---|--------------|-----------------------------------------------------------------------------|
| 1 | orphan       | Número orphan para identificar unívocamente la ER                           |
| 2 | name         | Nombre de la ER                                                             |
| 3 | synonyms     | Lista de sinónimos separados por coma                                       |
| 4 | prevalence   | Frecuencia de aparición                                                     |
| 5 | inheritance  | Herencia                                                                    |
| 6 | ageOfOnset   | Edad de inicio (Neonatal, Infancy, Childhood, Adolescent, Adult y All Ages) |
| 7 | ICD10        | Codificación de diagnósticos y procedimientos                               |
| 8 | OMIM         | Conjunto de reglas básicas sobre herencia                                   |
| 9 | UMLS         | Sistema de lenguaje médico unificado                                        |
| 10 | MeSH         | Palabras claves de términos médicos                                         |
| 11 | GARD         |Identificador de Centro de información sobre enfermedades genéticas y raras. |
| 12 | MedDRA       | Diccionario Médico para actividades reguladoras                             |
| 13 | PubMed       | Enlace a artículos científicos sobre la ER en PubMed (sí existe)            |
| 14 | url          | URL correspondiente a la enfermedad                                         |
| 15 | last_updated | Última fecha de actualización de la entrada                                 |

<p align="center">
   <b>Tabla 1.</b> Descripción de campos del dataset.
</p>
El dataset generado es un fichero en formato CSV donde las columnas están separadas por un punto y coma; y el valor de cada columna está encerrado por comillas dobles. Los campos únicos campos obligatorios son orphan, name y url. El resto de los campos son opcionales ya que dependen si la página recolectado dispone de algún valor. Cuando los valores de los campos no vienen informados se representan con el carácter guion “-” esto sucede principalmente con aquellos que se obtienen de la información principal.

El dataset actual no ha pasado por un proceso de limpieza de datos. Por tanto, se identifican las siguientes tareas para el proceso de limpieza de datos:
1. Extraer el número del campo “orphan” para ello se tendría que eliminar la cadena “ORPHA:”.
2. Cambiar el carácter guion “-” por “”.
3. Eliminar caracteres extraños o caracteres especiales de html. Por ejemplo, “&nbsp;”.

### Agradecimientos
El propietario de los datos es Orphanet. Agradecemos el compromiso de mantener la nomenclatura para las enfermedades raras y así mejorar la visibilidad de las mismas.

### Inspiración
Una de las consecuencias de la baja incidencia de las ERs en la población global es la falta de apoyo y la
carencia de recursos para impulsar investigaciones que descubran mejores diagnósticos, tratamientos y cuidados para pacientes que padecen este tipo de enfermedades. La recopilación de un dataset para el ámbito de la investigación académica puede ser relevante.

En el presente dataset tiene los siguientes objetivos:
1. Recopilar los posibles sinónimos, edad de inicio y frecuencia de aparición de cada enfermedad rara.
2. Mostrar la relación entre la nomenclatura de orphanet y otras bases de datos biomédicas como: ICD10, OMIM, UMLS, MeSH, GARD y MedDRA.
3. Mostrar el enlace a PubMed que contienen los artículos científicos relacionados con una ER en particular.


### Licencia
Publicado bajo licencia **CC BY-NC_SA 4.0** por los siguientes motivos:
1. Se debe reconocer y citar la obra del autor, reconociendo el trabajo y las aportaciones originales.
2. Solo para fines no comerciales, ya que las enfermedades raras carecen de recursos suficientes para realizar investigación y desarrollo.
3. La publicación de obras se hará bajo una licencia idéntica a la licencia que regula la obra original, por lo que se perpetua la filosofía del autor.

| Contribuciones              | Firma                      |
|-----------------------------|----------------------------|
| Investigaciones previas     | Edison Muzo; Jorge de León |
| Redacción de las respuestas | Edison Muzo; Jorge de León |
| Desarrollo código           | Edison Muzo; Jorge de León |

<p align="center">
   <b>Tabla 2.</b> Grupo de Práctica.
</p>

### Recursos
1. [Portal Web "Orphanet"](https://www.orpha.net)
2. [Códificación ICD10](https://www.cms.gov/Medicare/Coding/ICD9ProviderDiagnosticCodes/index.html?redirect=/ICD9ProviderDiagnosticCodes/08_ICD10.asp)
3. [Herencia Mendeliana en el Hombre (OMIM)](https://es.wikipedia.org/wiki/Herencia_Mendeliana_en_el_Hombre)
4. [Motor de Búsqueda "PubMed"](https://www.ncbi.nlm.nih.gov/pubmed/)
5. [Dictionario Médico para Actividaes Regularias (MeDRA)](https://www.meddra.org/)
6. [Sistema de Lenguaje Médico Unificado (UMLS)](https://www.nlm.nih.gov/research/umls/)
7. [Encabezados de Temas Médicos (MeSH)](https://www.ncbi.nlm.nih.gov/mesh)