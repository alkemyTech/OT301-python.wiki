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

