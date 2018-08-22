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

Si comento todo el código de la autenticación, y simplemente devuelvo true, voy a poder acceder a todo. Otra cosa que puedo hacer es enviar la autenticación cuando llamo a la Api, puedo utilizar `validKey` e `invalidKey` para ver que falle, pero para que llegue a ese punto debo enviar una autenticación con el esquema `Bearer`.

# Clonamos el proyecto
Seguir lo siguiente pasos para clonar

1. Abrimos la consola de git.
2. `$ git clone https://github.com/vbalsamello/webApi.git`
3. `$ cd webApi/`
4. `$ git checkout c8dabbb1be1f015e2ecc57b7dd2bf930edb90115`
5. Abrimos el proyecto clonado.
6. Listo para ejecutar.