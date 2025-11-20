# Tarea 14
Esta es la tarea 14 de Odoo

## Activacion de modulos requeridos
![Imagen despues de darle al boton de facturacion](image.png)
Tal y como se puede ver aqui ya estan activados los modulos requeridos y ya se hace con los datos de demo
![Prueba modulos activados](image-1.png)

## Apartado 1
Para crear la tabla EmpresasFct lo haremos mediante la siguiente consulta SQL

```sql
create table EmpresasFCT(
	idEmpresa serial primary key,
	nombre varchar(40),
	quiereAlumnos boolean,
	numAlumnos int,
	fechaContacto date
);
```
Con esto podemos confirmar que se ha creado la tabla de forma correcta
![Muestra de la tabla en pgadmin](image-2.png)

