## Definición
1. Creamos una clase llamada `Library` para definir el método de validación que utilizaremos.
   * Crearemos dos métodos de validación para usar en los ejemplos: `validKey` e `invalidKey`.
2. Creamos una clase llamada `FilterAuthentication` esta esta clase hereda comportamiento de `AuthorizeAttribute`.
   * En este método puede controlar que hayan enviado una autenticación, que sea del esquema que yo esperaba y finalmente controlar el valor y verificar si puede o no entrar.
   * Por recomendación se devuelven los mensajes con códigos estatus conocidos, 500, 404... etc. y un mensaje personalizado indicando que fallo.

## Uso
Para usar los filtros de autenticación debemos incluirlos en el controlador. Pueden estar al inicio del controlador, para verificar el acceso a cualquier acción o al inicio de la acción para solo autenticar esa acción.

Para ver esto mejor creamos otra Api: `ValuesPrivate` que estará totalmente autenticada.
Ademas en `Values` ponemos la autenticación en la acción `AllPrivate`.

Si trato de acceder a `http://localhost/api/Values/AllPrivate` me tirara el siguiente mensaje de error `{"Error":true,"Message":"Token NOT send"}`. Si ingreso a `http://localhost/api/Values/AllPublic` me mostrara los valores devueltos por la Api.

