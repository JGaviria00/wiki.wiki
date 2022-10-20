
# Steps to fish MSG_NOT_PROCESSED

Este Support es para solucionar esta alerta:

![image.png](https://i.postimg.cc/PJJZZBbn/image.png)
---

La idea es reducir esta gráfica a que marque cero.
---
![image.png](https://i.postimg.cc/c1vBvnFg/image.png)

Dashboard: https://metrics.cebroker.com/d/zFl_14tGz/course-mapper?orgId=1&from=now-24h&to=now


## 1. Login a AWS con la cuenta de EC

## 2. Cambiar la región a N. Virginia y dirigirnos a SQS

## 3. Buscar ceb-provider-mapper y entrar

## 4. Clickear en Send and receive message

## 5. Hacemos un poll for message

## 6. Identificamos que mensajes estaban pegados.

En este paso verificamos cuales son los mensajes que tienen más de 10 Receive count, y los eliminamos.

![image.png](https://i.postimg.cc/fbg5PjHs/image.png)

## 5. Repetimos el número de veces que sea necesario hasta que la alerta desaparezca


