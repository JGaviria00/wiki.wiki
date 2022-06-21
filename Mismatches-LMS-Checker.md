# Mismatches LMS Checker


[![hi8aN1.md.png](https://iili.io/hi8aN1.md.png)](https://freeimage.host/i/hi8aN1)

Antes de nada verificamos que no sea un falso positivo, primero abrimos estos dos ELKs. 

[LMS sync MSG_NOT_PROCESSED](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.level,messageEvent.data),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:'appName:%20"sync-lms"%20%26%26%20("MSG_NOT_PROCESSED"%20%7C%7C%20"LMS.COURSE.FAILED"%20%7C%7C%20"ATTENDEE_NOT_FOUND")'),sort:!('@timestamp',desc)))

[LMS sync all logs](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.level,messageEvent.data),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:'appName:%20"sync-lms"'),sort:!('@timestamp',desc)))

Aleatoriamente tomamos un mensaje del timpo **MSG_NOT_PROCESSED** y tomamos su **id** con este id filtramos en el segundo ELK y si el primer mensaje es un **MSG_PROCESSED** ese mensaje esta bien, hacemos lo mismo para unos 20 mensajes en diferentes minutos en el tramo que dio error, si todos son falsos positivos no se hace nada, por lo contrario tomamos el siguiente comando en consola. 

```bash
aws --profile prod --region us-east-1 lambda invoke --function-name ceb-cwelk-providers-checker-lms-prod --cli-binary-format raw-in-base64-out --payload '{"startDate": "2022-06-02T00:12:00.000Z", "endDate": "2022-06-02T23:59:00.999Z"}' out --log-type Tail --query 'LogResult' --output text |  base64 -d
``` 

## NOTA: 
Recordar que debemos cambiar **{"startDate": "2022-06-02T00:12:00.000Z", "endDate": "2022-06-02T23:59:00.999Z"}** por la fecha y hora afectada. 
