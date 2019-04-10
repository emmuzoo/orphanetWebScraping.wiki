### Descripción
Aplicando la técnica de web scraping en el portal [www.orpha.net](www.orpha.net), se obtiene información útil para la creación de un conjunto de datos en el dominio específico de las enfermedades raras (ER).

### Contexto
Este conjunto de datos se centra en las enfermedades raras con nomenclatura Orphanet. La enfermedad rara puede ser un trastorno, un síndrome de malformación, un síndrome clínico, una anomalía morfológica o biológica o una situación clínica particular que afecta a menos de 5 personas en una población de 10,000. Aproximadamente existen entre 6,000 y 8,000 enfermedades raras conocidas.

Orphanet se encarga de mantener la nomenclatura de las enfermedades raras, esencial para mejorar la visibilidad e impulsar investigaciones que descubran mejores diagnósticos, tratamientos y cuidados para los afectados. Cada enfermedad rara con nomenclatura Orphanet tiene un identificador único y estable, conocido como el número ORPHA.

### Título
Enfermedades raras (nomenclatura Orphanet)

### Descripción del conjunto de datos
<table>
  <tr><td><b>Atributo</b></td><td><b>Descripción</b></td></tr>
  <tr><td>orphan</td><td>Número orphan para identificar unívocamente la ER</td></tr>
  <tr><td>name</td><td>Nombre de la ER</td></tr>
  <tr><td>synonyms</td><td>Lista de sinónimos separados por coma</td></tr>
  <tr><td>inheritance</td><td>La herencia de la ER sì existe</td></tr>
  <tr><td>prevalence</td><td>Frecuencia de aparición</td></tr>
  <tr><td>ageOfOnset</td><td>Edad de inicio (Neonatal, Infancy, Childhood, Adolescent, Adult y All Ages)</td></tr>
  <tr><td>ICD10</td><td>Codificación de diagnósticos y procedimientos.</td></tr>
  <tr><td>OMIM</td><td>Conjunto de reglas básicas sobre herencia</td></tr>
  <tr><td>UMLS</td><td>Sistema de lenguaje médico unificado</td></tr>
  <tr><td>MeSH</td><td>Palabras claves de términos médicos</td></tr>
  <tr><td>MedDRA</td><td>Diccionario Médico para actividades reguladoras</td></tr>
  <tr><td>PubMed</td><td>Enlace a PubMed sí existe</td></tr>
  <tr><td>url</td><td>URL correspondiente a la enfermedad</td></tr>
  <tr><td>last_updated</td><td>Última fecha de actualización de la entrada</td></tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/emmuzoo/orphanetWebScraping/master/rared_diseases_zebra.png"/><br>
  <b>Imagen 1.</b> Enfermedades raras (<a href="https://www.rarediseasereview.org">www.rarediseasereview.org</a>)
</p>


***
### Recursos
1. [Portal Web "Orpha net"](https://www.orpha.net)
2. [Códificación ICD10](https://www.cms.gov/Medicare/Coding/ICD9ProviderDiagnosticCodes/index.html?redirect=/ICD9ProviderDiagnosticCodes/08_ICD10.asp)
3. [Herencia Mendeliana en el Hombre (OMIM)](https://es.wikipedia.org/wiki/Herencia_Mendeliana_en_el_Hombre)