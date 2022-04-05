### Listado general de casos de uso. 

| Código| Nombre corto | Prioridad | 
|-------------------------|---------------|-------------------------|
| [CU01](CU01-crear-tarjeta) | Crear Tarjeta.   | Alta | 
| Campo| Información|
| -----| ---- |
| Nombre | Crear Tarjeta de Crédito |
| Descripción | Se creará una aplicación la cual desde el inicio pedirá los datos del usuario entre estos estará tipo de identificación, nombres completos y el salario actual. Con esto hará que genere una tarjeta ya sea Visa o Master con número de cuenta de 16 dígitos, por consiguiente se generará un cupo del doble o triple de su salario, permitiéndole hacer compras disminuyendo su cupo. |
| Datos entrada| tipo de identificación, nombres completos y el salario actual. |
| Datos salida| fecha de creación |
| Actor | usuario | Cliente
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Autor | Santiago - 26/03/2022 |
| Mockup| ![mockuptarjeta](https://i.picasion.com/pic92/5c9126127b6348868c76336ef117925f.gif)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4.Validar la edad del usuario|
| | 5. Validar que se genere la tarjeta de crédito|
| | 6. Validar la fecha de creación|
| | 7. Validar la cantidad de cupo disponible en la tarjeta |
| | 8. Generar el mensaje de proceso de tarjeta completado|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear tarjeta de crédito|
