# Casos de Uso

## ¿Cómo lo hicimos?

Se paso a implementar una API REST que le de solución al problema presentado en la pestaña [Home](https://github.com/costanzopa/startrek/wiki). Se utilizo el framework [http://spring.io/projects/spring-boot](spring) para manejar de forma optima las llamadas a los servicios rest y almacenamiento en la base de datos.
Mediante un micro servicio se generan las predicciones y se van almacenando en una base de datos NoSql (MongoDb), la cual esta ubicada en la nube mediante [MLab](https://mlab.com/).
También se utilizo [Swagger-UI](https://swagger.io/tools/swagger-ui/) para documentar la API.
Por ultimo se paso a hoster el sistema en la nube mediante la utilización del servicio [Heroku](https://dashboard.heroku.com).


## Utilización

### Swagger

Para poder entender el funcionamiento de la API, podemos hacer uso de la funcionalidad que nos brinda Swagger:

1. Haciendo uso de un browser nos dirigimos a la siguiente url

    https://pc-weatherprediction.herokuapp.com/

2. Hacemos click en API Documentation

     ![Landing Page](https://by3302files.storage.live.com/y4mAyeMjJcQlFY9ehZr7FxXu4X7WU_9qhLm0yYI_Sv6T71GgLxD4-TymXRYIp8pzyccZoBl5NCnqesW0ejFW1U8QkKXlUjVMuhDxQN9fylRw4A6saP20ewJKnUV5yNJuR2tMVRUjz0bngH9V1ivwLAfFMqH6-IHBEvFGMqjlxva8kJ71uHJ05j9Klza7sbv0_wwJwa_ad032ZFCJGGRMwgh4Q/LandPage.png?psid=1&width=1005&height=536)

3. Se nos despliega la pagina principal de la documentación:

![Swagger UI](https://by3302files.storage.live.com/y4mYiHPY-43wkfYzfba_qm-4pETfxAZsOrOCFlPo-4O2kzTtazgVppebOuS-Y9MaCyq-pdN4sFwMkHx6BYPf03BAQfvrNotbbk53ogaHqDcA3-9ZBwIlY-HllOPJVaLouwfC4I4q_M8ki7pwK3RR_Zxj54EEgF5cZWT0U5n10ZOV9tWIGc7SyDFgBVDBl6Mstfv3m5PohuTXu7x8IS2ALtkhA/SwaggerUI.png?psid=1&width=1342&height=492)

3. Visualizamos las operaciones:

![Operaciones](https://by3302files.storage.live.com/y4maYu6obuAWb_Rzba-mN3D86H6WgXMSIiYTSIqhY05PcmaiD8puAAn40suyXxWzJeNOQ0T1AafqBP9J4XPozdVY0VbG6QN3YH0KC83OEO6WIY5Z90TdZ3zhgA2sKfrEc_MaDnofj-He9Jscmkmx-yFdnanyBSI7bVG-hM8AAjAvdci1EsWquXPip2KpOXCUrAehBtEVJmTBEiPs_5SCC0w8Q/Operation.png?psid=1&width=1262&height=487)
 
4. Seleccionamos una operación, por ejemplo List:

![List Operation](https://by3302files.storage.live.com/y4mqchsDJMlqzOEBbxrQ7U9u8IEWoeslw1JPuvBV3znExrt5L1Xp6o_EnZIpQIwRSJVDN-LXkI3cSEougL4u9NsESISiL0yneGAtW2--VU_EVOzxTkoOrMazDZEyoi_zOP-ytbV_asGj08zsTu5FrZlmBfZyGHPjZCZMWGNSMADFN9N-J9I-QTSYMxLpMEfDjK2OTmJfOgE-89Z1x_fgRxDxw/ListOperation.png?psid=1&width=1135&height=487)

5. Le damos a Try it Out

![Try It Out](https://by3302files.storage.live.com/y4m47vEFw7YUiyd9f0P9uut2Q1MwbG5mfKFhZJp-D28DXiMYwW1rDI7Ya9QgiVAQUSCh2Juhs-3jdezWNU7dyScOEA9rg_LjH8T8U_vqkRhmmDBhe7Bv2FSSgoDRg8hO-40U9zO6rtCnVuUz7NXfyBd6hcNC5F4U0HEBBTkuz3SjoMipfe-A3eBMYGec5DFO4mQgop1PZpd0qpbGhdncP5FHA/Execute.png?psid=1&width=1128&height=487)

6. Ejecutamos y observamos los resultados:

![Response Page](https://by3302files.storage.live.com/y4mH4JKyqtS3mKy4WY8Ro80zCb46EVCPu0Ep_mQmNLDDAoPGHQhcJ7yuG7g46rQRzc2-DORpXr_K-YYlLdWuV0HCbfTAw9ihlh46pJFCH1-KLx5icpMM7QW-VYyYYWw6602ybnciLlxT87Do990SGS-uS_Khyg_thvd0lsYz7WL6rAxWj3gHbMCmGn25gSs51Lkm_EspcHI2mcQG-PdFlWV2w/Response.png?psid=1&width=1130&height=501)

### Postman

Se puede hacer uso también de [postman](https://www.getpostman.com/)para realizar las llamadas:

|Método | Llamada | Observaciones|
|---|---|---|
|GET|https://pc-weatherprediction.herokuapp.com/weathers/list|-|
|POST|https://pc-weatherprediction.herokuapp.com/weathers/add|{id: 1,weather: rainy, rainFall: 234.00}|
|GET|https://pc-weatherprediction.herokuapp.com/weathers/countPeriodsOfWeather/{weather}|weather e (normal, rainy, optimal, drought)|
|DELETE|https://pc-weatherprediction.herokuapp.com/weathers/delete/{ID}|ID E (1..3650)|
|GET|https://pc-weatherprediction.herokuapp.com/weathers/maxRainFall|-|
|GET|https://pc-weatherprediction.herokuapp.com/weathers/show/{ID}|ID E (1..3650)|
|PUT|https://pc-weatherprediction.herokuapp.com/weathers/update/|{id: 1,weather: normal, rainFall: 00.00}|
