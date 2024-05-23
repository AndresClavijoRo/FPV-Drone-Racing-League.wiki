# FPV Drone Racing League

## Integrantes - Grupo 08

|Nombre|Correo|
|---|---|
|Fabio Camilo López Castellanos| <fc.lopez@uniandes.edu.co> |
|Wilson Andres Alarcon Cuchigay| <w.alarconc@uniandes.edu.co> |
|Jairo Ivan Bernal Acosta| <ji.bernal27@uniandes.edu.co> |
|Andres Clavijo Rodriguez| <a.clavijo1@uniandes.edu.co> |

## Entrega 1

* [URL Repositorio](https://github.com/AndresClavijoRo/FPV-Drone-Racing-League)
* [E1 - Arquitectura de la aplicación](./assets/Entrega_1/E1_Arquitectura_de_la_aplicacion.pdf)
* [E1 - Plan de análisis de capacidad](./assets/Entrega_1/E1_Plan_de_analisis_de_capacidad.pdf)
* [Documentación API postman](https://documenter.getpostman.com/view/11604273/2sA3BhfvA3)
* [Video Sustentación](https://uniandes.sharepoint.com/:v:/s/Desarrollodesoftwareenlanube362/EcCD3pg0jedHhmO8dErUiDcBRSAGMOVm2vW-la8qulGWpA?e=xQT64W)

## Entrega 2

* [E2 - Arquitectura de la aplicación](./assets/Entrega_2/E2_G8_Arquitectura_de_la_aplicacion.pdf)
* [E2 - Análisis de capacidad](./assets/Entrega_2/E2_G8_Analisis_de_capacidad.pdf)
* [E2 - Video Sustentación](https://uniandes.sharepoint.com/:v:/s/Desarrollodesoftwareenlanube362/EajbROB9fqhKm2eBhkM6cHMBdUQGYN9oXVvzLJ4O1uoskg?e=0bXRJH)

## Entrega 3

* [E3 - Arquitectura de la aplicación](./assets/Entrega_3/E3_G8_Arquitectura_de_la_aplicacion.pdf)
* [E3 - Análisis de capacidad](./assets/Entrega_3/E3_G8_Analisis_de_capacidad.pdf)
* [E3 - Video Sustentación](https://uniandes.sharepoint.com/:v:/s/Desarrollodesoftwareenlanube362/ES8sJvgZu31HpHXS6v6p7AcBRtApMBKD6xKWHXtL29q7Hg?e=GGfe4e)

## Entrega 4

* [E4 - Arquitectura de la aplicación](./assets/Entrega_4/E4_G8_Arquitectura_de_la_aplicacion.pdf)
* [E4 - Análisis de capacidad](./assets/Entrega_4/E4_G8_Analisis_de_capacidad.pdf)
* [E4 - Video Sustentación](https://uniandes.sharepoint.com/:v:/s/Desarrollodesoftwareenlanube362/EQ3dJE-CGw9JgK6tjua7sn8Bkdd6xBpfWmNSgtAPKPui1w?e=cWOJHq)

## Entrega 5

* [E5 - Arquitectura de la aplicación](./assets/Entrega_5/E5_G8_Arquitectura_de_la_aplicacion.pdf)
* [E5 - Análisis de capacidad](./assets/Entrega_5/E5_G8_Analisis_de_capacidad.pdf)
* [E5 - Video Sustentación](https://uniandes.sharepoint.com/:v:/s/Desarrollodesoftwareenlanube362/EdAT6qYnfjpLr3wsEqyKkXIBXPb14Y1hN38mmjZoGKgg7A?e=LfzKMk)

## Instrucciones de despliegue

### Ejecución Entrega 01

Para ejecutar el programa usar
```docker compose up```

Esto expondra la aplicación en el puerto `8080`

### Documentación API

la documentación la encuentra en [Postman](https://documenter.getpostman.com/view/11604273/2sA3BhfvA3)

### Ejecución Entrega 02

Correr el servicio web
```sudo docker compose -f docker-compose-web-server.yaml  up --build```

Correr el worker
```sudo docker compose -f worker-docker-compose.yml  up --build```

Correr pruebas de esters para el wroker
```sudo docker compose -f worker-load-tests.yml  up --build```
