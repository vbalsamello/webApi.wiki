# Clonamos el proyecto
Seguir lo siguiente pasos para clonar

1. Abrimos la consola de git.
2. `$ git clone https://github.com/vbalsamello/webApi.git`
3. `$ cd webApi/`
4. `$ git checkout 989b310c410529d20ee8f352ba683fe5e9801f4c`
5. Abrimos el proyecto clonado.
6. Listo para ejecutar.

# Definir métodos personalizados
Para definir un método con nombre personalizado simplemente utilizamos las etiquetas para dirigir (route) asía el nuevo nombre.

`// GET api/values/all`

`[Route("api/Values/All")]`
`[HttpGet]`
`public IEnumerable<string> All()`
        `{`
            `return new string[] { "value1", "value2" };`
        `}`

El nombre por el que será llamado el método es el que se indica como parámetro de Route.
Podemos definir los siguiente métodos también, que recibiran atributos por parametros:
`[Route("api/Values/All/{valId}/Val")]`
`[HttpGet]`
`public IEnumerable<string> returnVal(string valId)`

`[Route("api/Values/Val")]`
`[HttpGet]`
`public IEnumerable<string> returnVal2(string valId)`

Ambos metodos hacen lo mismo pero se llaman y se pasan los parametros de forma diferente.

Por ejemplo:
* http://localhost/api/Values/Val?valId=99
* http://localhost/api/Values/All/99/Val

Este ejemplo se encuentra en el commit: `2f2de5e6374c2f24bbecdbbea1124179b5f62bb5`
