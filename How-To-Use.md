# Casos de Uso

## ¿Cómo lo hicimos?

Se paso a implementar una API REST que le de solución al problema presentado en la pestaña [Home](https://github.com/costanzopa/startrek/wiki). Se utilizo el framework spring para manejar de forma optima las llamadas a los servicios rest y almacenamiento en la base de datos.
Mediante un micro servicio se generan las predicciones y se van almacenando en una base de datos NoSql (MongoDb), la cual esta ubicada en la nube mediante [MLab](https://mlab.com/).
También se utilizo [Swagger-UI](https://swagger.io/tools/swagger-ui/) para documentar la API.
Por ultimo se paso a hoster el sistema en la nube mediante la utilización del servicio [Heroku](https://dashboard.heroku.com).


## Utilización

### Swagger

Para poder entender el funcionamiento de la API, podemos hacer uso de la funcionalidad que nos brinda Swagger:

1. https://pc-weatherprediction.herokuapp.com/

 