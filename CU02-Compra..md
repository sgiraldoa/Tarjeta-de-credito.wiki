| Campo| Información|
| -----| ---- |
| Nombre | Realizar compra |
| Descripción | Se deberá ver reflejado que al momento de realizar la compra el valor del cupo de la tarjeta disminuya, mostrando lo que se gasto y lo restante y disponible para el uso, pero lo que no esta permitido es que el valor sea negativo  |
| Datos entrada| Monto del valor de la compra |
| Datos salida| Cantidad del cupo restante |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Autor | Santiago - 26/03/2022 |
| Mockup| ![mockuptarjeta](https://i.picasion.com/pic92/28b2e0401bf3112c205f3aa78a9929aa.gif)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4.Validar que los datos no sean negativos|
| | 5. Generar valor gasto|
| | 6. Generar valor del cupo restante disponible|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. La compra sobrepasa el cupo limite de la tarjeta|
|  | 3.3. Volver a la pantalla de crear tarjeta de crédito|
