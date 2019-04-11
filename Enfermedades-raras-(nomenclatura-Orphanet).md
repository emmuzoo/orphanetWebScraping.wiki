### Contexto
Este conjunto de datos se centra en las enfermedades raras con nomenclatura Orphanet. La enfermedad rara puede ser un trastorno, un síndrome de malformación, un síndrome clínico, una anomalía morfológica o biológica o una situación clínica particular que afecta a menos de 5 personas en una población de 10,000. Aproximadamente existen entre 6,000 y 8,000 enfermedades raras conocidas.

Orphanet se encarga de mantener la nomenclatura de las enfermedades raras (ER), esencial para mejorar la visibilidad e impulsar investigaciones que descubran mejores diagnósticos, tratamientos y cuidados para los afectados. Cada enfermedad rara con nomenclatura Orphanet tiene un identificador único y estable, conocido como el número ORPHA.

El portal de Orphanet [www.orpha.net](https://www.orpha.net) permite obtener a los usuarios acceder a la información de las ERs además de los genes, signos y síntomas, discapacidades asociadas a las ERs a través de un formulario de búsqueda.

### Título
Enfermedades raras (nomenclatura Orphanet)

### Descripción
Para realizar esta trabajo se aplica la técnica de web scraping en la página de [búsqueda de enfermedades raras](https://www.orpha.net/consor/cgi-bin/Disease_Search.php?lng=ES&search=Disease_Search_List) para recuperar la información asociada a cada ER.

En la página de "**búsqueda de ERs**" se accedemos a cada uno de los enlaces de la lista alfabética (ALPHABETICAL LIST) de ERs.
Cada enlace mostrará una página con un listado de ER. Seguimos cada enlace para acceder a la información particular de cada ER. 

En la página de cada ER se recupera la siguiente información.
1. Se recupera el nombre de la enfermedad del título de página.
2. Se recupera la información de la ER (OrphanNum, Synonyms, Prevalence, Age Of Onset, ICD10, OMIM, UMLS MeSH, MedDRA,) de la sección "ORPHA:<OrphaNum>". Donde OrphaNum es el número orphan de un ER.
3. Se recupera el enlace a PubMed del enlace "Publications in PubMed" en la sección "Additional information".
4. Se recupera el enlace de la página actual de la ER.

<p align="center">
  <img src="https://raw.githubusercontent.com/emmuzoo/orphanetWebScraping/master/alphabetical_list.png"/><br>
  <b>Imagen 1.</b> Listado alfabético <br>
<img src="https://raw.githubusercontent.com/emmuzoo/orphanetWebScraping/master/disease.png"/><br>
  <b>Imagen 2.</b> Campos recolectados de la pagina de la enfermedad rara "Toxic oil syndrome"<br>
<img src="https://raw.githubusercontent.com/emmuzoo/orphanetWebScraping/master/aditional_information.png"/><br>
  <b>Imagen 3.</b> Campos recolectado del apartado "Additional information" de la enfermedad rara "Toxic oil syndrome"
</p>
### Descripción del conjunto de datos
El conjunto de datos consta de trece atributos obtenidos de la página web especifica de cada una de las ER, el periodo de tiempo de los datos dependerá de las actualizaciones que se realicen específicamente en cada una y del periodo de ejecución del crawler para extraer la información del portal www.orphanet.com.

|   No.   | Atributo     | Descripción                                                                 |
|---|--------------|-----------------------------------------------------------------------------|
| 1 | orphan       | Número orphan para identificar unívocamente la ER                           |
| 2 | name         | Nombre de la ER                                                             |
| 3 | synonyms     | Lista de sinónimos separados por coma                                       |
| 4 | prevalence   | Frecuencia de aparición                                                     |
| 5 | ageOfOnset   | Edad de inicio (Neonatal, Infancy, Childhood, Adolescent, Adult y All Ages) |
| 6 | ICD10        | Codificación de diagnósticos y procedimientos                               |
| 7 | OMIM         | Conjunto de reglas básicas sobre herencia                                   |
| 8 | UMLS         | Sistema de lenguaje médico unificado                                        |
| 9 | MeSH         | Palabras claves de términos médicos                                         |
| 10 | MedDRA       | Diccionario Médico para actividades reguladoras                             |
| 11 | PubMed       | Enlace a artículos científicos sobre la ER en PubMed (sí existe)            |
| 12 | url          | URL correspondiente a la enfermedad                                         |
| 13 | last_updated | Última fecha de actualización de la entrada                                 |

<p align="center">
  <img src="https://raw.githubusercontent.com/emmuzoo/orphanetWebScraping/master/rared_diseases_zebra.png"/><br>
  <b>Imagen 4.</b> Enfermedades raras (<a href="https://www.rarediseasereview.org">www.rarediseasereview.org</a>)
</p>

### Agradecimientos
El propietario de los datos es Orphanet. Agradecemos el compromiso de mantener la nomenclatura para las enfermedades raras y así mejorar la visibilidad de las mismas.

### Inspiración
Explique por qué es interesante este conjunto de datos y qué preguntas se pretenden responder.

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

***
### Recursos
1. [Portal Web "Orphanet"](https://www.orpha.net)
2. [Códificación ICD10](https://www.cms.gov/Medicare/Coding/ICD9ProviderDiagnosticCodes/index.html?redirect=/ICD9ProviderDiagnosticCodes/08_ICD10.asp)
3. [Herencia Mendeliana en el Hombre (OMIM)](https://es.wikipedia.org/wiki/Herencia_Mendeliana_en_el_Hombre)
4. [Motor de Búsqueda "PubMed"](https://www.ncbi.nlm.nih.gov/pubmed/)
5. [Dictionario Médico para Actividaes Regularias (MeDRA)](https://www.meddra.org/)
6. [Sistema de Lenguaje Médico Unificado (UMLS)](https://www.nlm.nih.gov/research/umls/)
7. [Encabezados de Temas Médicos (MeSH)](https://www.ncbi.nlm.nih.gov/mesh)