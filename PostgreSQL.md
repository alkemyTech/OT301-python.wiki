# Ejemplo de tratamiento de fechas

https://www.postgresqltutorial.com/postgresql-date-functions/postgresql-to_date/

select
	trabajo,
	cia,
	tipo_de_sangre as sangre,
	nombre_de_usuario,
	0 as age,
	fecha_nacimiento ,
	"name",
	sexo,
	direccion,
	correo_electronico,
	TO_DATE(fecha_nacimiento,'YYYY-MM-DD'),
	universidad,
	fecha_de_inscripcion,
	carrera,
	codigo_postal,
	id
from
	public.flores_comahue 
	
where 
	TO_DATE(fecha_nacimiento,'YYYY-MM-DD') > TO_DATE('19770401','YYYYMMDD');

![Captura desde 2022-09-18 16-12-31](https://user-images.githubusercontent.com/89357743/190924489-5a26abb7-e99a-463e-aeaf-2862e2da8b13.png)

