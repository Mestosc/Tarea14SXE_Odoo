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

## Apartado 2
Creacion de una serie de empresas en la tabla de EmpresasFCT
```sql
INSERT INTO empresasfct (nombre, quiereAlumnos, numAlumnos, fechaContacto)
VALUES 
('TechSolutions S.L.', true, 3, '2025-01-15');

INSERT INTO empresasfct (nombre, quiereAlumnos, numAlumnos, fechaContacto)
VALUES 
('LogiTrans Servicios', false, 0, '2025-02-03');

INSERT INTO empresasfct (nombre, quiereAlumnos, numAlumnos, fechaContacto)
VALUES 
('Innovación Digital SA', true, 2, '2025-03-21');

INSERT INTO empresasfct (nombre, quiereAlumnos, numAlumnos, fechaContacto)
VALUES 
('GlobalFoods Export', false, 0, '2025-04-10');

INSERT INTO empresasfct (nombre, quiereAlumnos, numAlumnos, fechaContacto)
VALUES 
('SoftDev Canarias', true, 1, '2025-02-28');
```
Estos son los datos una vez introducidos en la base de datos

![Muestra de como son los datos una vez introducidos](image-3.png)

## Apartado 3
Aqui hay que hacer una consulta de todos los elementos ordenados por fecha

Para que me salgan primero las fechas más recientes hago esto

```sql
select * from empresasfct order by fechacontacto desc;
```

Al hacer la consulta aparece esto

![Resultado de la consulta de ver empresasFct con criterios](image-4.png)

## Apartado 4

Obtencion de informacion sobre Contactos con nombre y nombre comercial de la empresa, con ciudad que no sea Tracy

```sql
select name,commercial_company_name from res_partner where city != 'Tracy' order by commercial_company_name;
```

![Muestra de como es la consulta](image-5.png)

## Apartado 5

Obtener empresas proveedoras que han emitido algun reembolso

```sql
select rp.name,am.name,am.invoice_date,am.amount_untaxed from account_move am join res_partner rp on am.partner_id = rp.id where am.move_type = 'in_refund';
```

![resultado de la consulta](image-9.png)

## Apartado 6

Obtener un listado de empresas clientes 

```sql
select rp.name, count(am.id),sum(am.amount_untaxed) from res_partner rp join account_move am on am.partner_id = rp.id where am.move_type='out_invoice' and am.state = 'posted' group by rp.id,rp.name having count(am.id)>2;
```

![imagen del resultado de la consulta](image-8.png)

## Apartado 7

Actualzar correo electronico @bilbao.example.com a @bilbao.bizkaia.neus, para eso usamos la siguiente consulta sql,
![correos de bilbao.example.com](image-6.png)
```sql
UPDATE res_partner SET email = regexp_replace(email, '@.*$', '@bilbao.bizkaia.neus') where email like '%bilbao.example.com'
```
Esta parte de ```regexp_replace``` me lo dio una IA ya que buscaba como hacer que al actualizar reemplazara solo la parte que queria de lo que ya habia ya que aunque ene este caso los emails eran info@bilbao.example.com no siempre tiene por que ser info así que esto proporciona un metodo más robusto para hacer la actualizacion de datos
![resultado consulta actualizar](image-7.png)