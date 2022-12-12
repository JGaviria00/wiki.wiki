
# Identificamos los Headers ID 
En el siguiente [ELK](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:'2022-07-26T15:07:36.332Z',mode:absolute,to:'2022-07-27T15:07:36.333Z'))&_a=(columns:!(hostName,messageEvent.data,appName,priority,messageEvent.level,_id),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:priority,negate:!t,params:(query:INFORMATION,type:phrase),type:phrase,value:INFORMATION),query:(match:(priority:(query:INFORMATION,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:providers-roster-api,type:phrase),type:phrase,value:providers-roster-api),query:(match:(appName:(query:providers-roster-api,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:m,query:(language:lucene,query:%22OLDER_UPLOADS_NO_EVACUATED%22),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f)))) 
[Splunk](https://cebroker.splunkcloud.com/en-US/app/search/search?q=search%20index%3D%22ceb_prod%22%20appName%3D%22providers-roster-api%22%20messageEvent.level%20!%3D%20%22Information%22%20%22OLDER_UPLOADS_NO_EVACUATED%22&display.page.search.mode=smart&dispatch.sample_ratio=1&earliest=-24h%40h&latest=now&workload_pool=standard_perf&sid=1670856107.2643727)

En el primer log tomamos todos los heasersIDs

![image.png](https://i.postimg.cc/V6vJtjYc/image.png)

--- 
# Script

Descargamos el siguiente script [rps-rescheduler](https://github.com/JGaviria00/rps-rescheduler-)
```bach
npm install 
```
Antes de correr el scritp cambiamos el archivo data.json, e ingresamos los headersIDs

![image.png](https://i.postimg.cc/sgGG6PSf/image.png)

y para correr el script usamos 
```bach 
	./bin/run -e prod -f ./data/data.json
```

