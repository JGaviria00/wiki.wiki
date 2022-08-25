Para mapping subject area solo falta correr este script en produccion, asi se crea la carta: 

## Cart:


Run in mongo - authorization mapping subject area.


Hey guys could you please run this query? 

 
`db.getCollection('settingsproviders').updateOne({ name: "mappingSubjectArea" },{$addToSet: { 'providers': 21322 } })`

 
Thanks.


NOTA: el id provider en este caso es 21322 este se debe cambiar. 

