### Descripción
Aplicando la técnica de web scraping en el portal [www.orpha.net](www.orpha.net), se obtiene información útil para la creación de un conjunto de datos en el dominio específico de las enfermedades raras (ER).

### Contexto
Este conjunto de datos se centra en las enfermedades raras con nomenclatura Orphanet. La enfermedad rara puede ser un trastorno, un síndrome de malformación, un síndrome clínico, una anomalía morfológica o biológica o una situación clínica particular que afecta a menos de 5 personas en una población de 10,000. Aproximadamente existen entre 6,000 y 8,000 enfermedades raras conocidas.

Orphanet se encarga de mantener la nomenclatura de las enfermedades raras, esencial para mejorar la visibilidad e impulsar investigaciones que descubran mejores diagnósticos, tratamientos y cuidados para los afectados. Cada enfermedad rara con nomenclatura Orphanet tiene un identificador único y estable, conocido como el número ORPHA.

### Título
Enfermedades raras (nomenclatura Orphanet)

### Descripción del conjunto de datos
El conjunto de datos consta de trece atributos obtenidos de la página web especifica de cada una de las ER, el periodo de tiempo de los datos dependerá de las actualizaciones que se realicen específicamente en cada una y del periodo de ejecución del crawler para extraer la información del portal www.orphanet.com.

| Atributo     | Descripción                                                                 |
|--------------|-----------------------------------------------------------------------------|
| orphan       | Número orphan para identificar unívocamente la ER                           |
| name         | Nombre de la ER                                                             |
| synonyms     | Lista de sinónimos separados por coma                                       |
| prevalence   | Frecuencia de aparición                                                     |
| ageOfOnset   | Edad de inicio (Neonatal, Infancy, Childhood, Adolescent, Adult y All Ages) |
| ICD10        | Codificación de diagnósticos y procedimientos                               |
| OMIM         | Conjunto de reglas básicas sobre herencia                                   |
| UMLS         | Sistema de lenguaje médico unificado                                        |
| MeSH         | Palabras claves de términos médicos                                         |
| MedDRA       | Diccionario Médico para actividades reguladoras                             |
| PubMed       | Enlace a artículos científicos sobre la ER en PubMed (sí existe)            |
| url          | URL correspondiente a la enfermedad                                         |
| last_updated | Última fecha de actualización de la entrada                                 |

<p align="center">
  <img src="https://raw.githubusercontent.com/emmuzoo/orphanetWebScraping/master/rared_diseases_zebra.png"/><br>
  <b>Imagen 1.</b> Enfermedades raras (<a href="https://www.rarediseasereview.org">www.rarediseasereview.org</a>)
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