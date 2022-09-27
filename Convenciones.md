Acá desarrollaremos las convenciones acordadas para el proyecto.

# **Convención para nombrar archivos**
### Sentencias SQL
Se colocará grupo-letra-siglas de la universidad y localidad para distinguirla facilmente.
Si algun nombres llevara tilde la omitiremos en esos casos. Omitir articulos de conexión.

EJ: universidad de Flores que pertence al grupo A seria GAUFlores
    Universidad Nacional de Río Cuarto del grupo F sería GFUNRioCuarto

### DAG ETL
Se colocará grupo-letra-siglas de la universidad y localidad, seguido por "_dag_elt.py" para diferenciar de otros csv.

EJ: GFUNRioCuarto_dag_etl.py

# **Convención para nombrar carpetas**

OT301-python

   -airflow

      -assets

      -dags

      -datasets
      
      -files

      -include

   -bigdata

      -datasets

      -libs

# **Convencion para el nombre de la base de datos**

### conexion con base de datos
se llamara 'alkemy_db'

### conexion para S3
se llamara 'aws_s3_bucket'

### csv generados
Se colocará grupo-letra-siglas de la universidad y localidad, seguido por "_select.csv" para diferenciar el dag realizado.

EJ: GFUNRioCuarto_select.csv

### txt generados
Se colocará grupo-letra-siglas de la universidad y localidad, seguido por "_process.txt" para diferenciar el dag realizado.

EJ: GFUNRioCuarto_process.txt