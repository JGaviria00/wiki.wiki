# Daily check update


# Monday

## Request in Prod (Checking Providers FTP) 
### Check
Verify that there are no repressed files in the folder `C:\CEB_Applications \FTPFilesWatcher\FileUpload\`.

Example: https://cebroker.atlassian.net/browse/CEBPRQ-9177

### if didn't work
- https://cebroker.atlassian.net/browse/CEBPRQ-9192

---

## Check cebnow completions report
### Check
Verify is the task was executed propertly and the files were moved to ftp

- Check logs: [GO to ELK cebnow completions report Logs](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data,priority,appName),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:priority,negate:!f,params:(query:ERROR,type:phrase),type:phrase,value:ERROR),query:(match:(priority:(query:ERROR,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:hostName,negate:!f,params:(query:ceb-bdu-provider-schedule-tasks,type:phrase),type:phrase,value:ceb-bdu-provider-schedule-tasks),query:(match:(hostName:(query:ceb-bdu-provider-schedule-tasks,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',desc)))

### Action:
In case of failure. You must rescheduled the execution with the following script:

- https://github.com/cebroker/ceb-providers/blob/master/provider-schedule/scripts/cebNowReportManual/index.js

## Monthly course report

### Check

Verify is the task was executed propertly and the files were moved to ftp
- Check logs: https://share.geckoboard.com/dashboards/MAKH6SAOX5NMHAOA

### Action

- https://trello.com/c/gyQECJMD

# Tuesday

## Check process ImportBoardCourseAdoption
### Check
Verify in the Import Board Courses Weekly Transfer email if there were transfer failures

### Action

in case of failure execute the following card

- https://trello.com/c/zaOgMCFd

---

# Everyday

## Failed jobs in last 24 hours in Daily Dev-support Review (xx/xx/xxxx)
### Check
Verify in the daily support email if in the last 24 hours I fail a job of the Provider Team domain.

### Action
In such a case it is found that a job failure must obtain the logs of the east to identify why this job fails. 

Example https://cebroker.atlassian.net/browse/CEBPRQ-8498

### Provider jobs

[Update this file when you need to add a new job](https://docs.google.com/spreadsheets/d/1nd9E9ugpT6t4U0aCr7Gs2v-UG48d4NyYxCySAmaLWK8/edit#gid=0)

JAX

* BOARD_COURSE_EXPIRE [Link](https://mail.google.com/mail/u/0/#search/BOARD_COURSE_EXPIRE)
* BOARD_PROVIDER_CYCLE_UPDATE [Link](https://mail.google.com/mail/u/0/#search/BOARD_PROVIDER_CYCLE_UPDATE)
* CLEAN_COURSE_CREDIT_TAB [Link](https://mail.google.com/mail/u/0/#search/CLEAN_COURSE_CREDIT_TAB)
* PUBLISH_COURSE_COMPLETED [Link](https://mail.google.com/mail/u/0/#search/PUBLISH_COURSE_COMPLETED)
* UPDATE_PROVIDER_FIELDS [Link](https://mail.google.com/mail/u/0/#search/UPDATE_PROVIDER_FIELDS)
* PROV_EXPIRE_MESSAGE [Link](https://mail.google.com/mail/u/0/#search/PROV_EXPIRE_MESSAGE)
* PROV_EXPIRE [Link](https://mail.google.com/mail/u/0/#search/PROV_EXPIRE)
* PAY_BYCHECK_EXPIRE [Link](https://mail.google.com/mail/u/0/#search/PAY_BYCHECK_EXPIRE)
* REPORTS_SYSTEM_PROV [Link](https://mail.google.com/mail/u/0/#search/REPORTS_SYSTEM_PROV)
* REPORTS_APPROVED_PROV [Link](https://mail.google.com/mail/u/0/#search/REPORTS_APPROVED_PROV)
* PROV_ROSTER_NOTIFICATIONS [Link](https://mail.google.com/mail/u/0/#search/PROV_ROSTER_NOTIFICATIONS)
* TRUNCATE_COURSE_SEARCH_RANDOM [Link](https://mail.google.com/mail/u/0/#search/TRUNCATE_COURSE_SEARCH_RANDOM)
* PROVIDER_RATING_HIS [Link](https://mail.google.com/mail/u/0/#search/PROVIDER_RATING_HIS)
* PROVIDER_AVERAGE_REP [Link](https://mail.google.com/mail/u/0/#search/PROVIDER_AVERAGE_REP)
* WAX_ROSTER_UPLOAD_POST [Link](https://mail.google.com/mail/u/0/#search/WAX_ROSTER_UPLOAD_POST)
* WAX_ES_FILES_GENERATOR [Link](https://mail.google.com/mail/u/0/#search/WAX_ES_FILES_GENERATOR)
* WAX_ROSTER_UPLOAD_HISTORY [Link](https://mail.google.com/mail/u/0/#search/WAX_ROSTER_UPLOAD_HISTORY)
* JOB_MIGRATE_PROVIDERS [Link](https://mail.google.com/mail/u/0/#search/JOB_MIGRATE_PROVIDERS)
* PKG_WORKFLOW_MANAGER [Link](https://mail.google.com/mail/u/0/#search/PKG_WORKFLOW_MANAGER)
* Windows Console App JAX [Link](https://mail.google.com/mail/u/0/#search/Windows+Console+App+JAX)
* Course adoption app ImportBoardCoursesProcess; uses the proc Pkg_Course_Adoption_Api.job_course_adoption

BDU

* RESET_COURSE_MANIPULATION_JOB [Link](https://mail.google.com/mail/u/0/#search/RESET_COURSE_MANIPULATION_JOB)
* COURSE_NOTIFICATIONS [Link](https://mail.google.com/mail/u/0/#search/COURSE_NOTIFICATIONS)
* JOB_APPLICATIONS_DISAPPEARED [Link](https://mail.google.com/mail/u/0/#search/JOB_APPLICATIONS_DISAPPEARED)
* JOB_UPDATE_NOT_OFFERING [Link](https://mail.google.com/mail/u/0/#search/JOB_UPDATE_NOT_OFFERING)

---
## SyncLMS Issues
- Duplicated Issue: 
  - Description: LMS sometimes sends duplicated events to our sqs and the process fail
  - Action: Create this card everyday and check the results are success https://cebroker.atlassian.net/browse/CEBPRQ-1039
- ErrorTimezone Issue: 
  - Description: Due to missmatch in datetime the events could not be processed at middle night
  - How to check: [Go ELK](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(messageEvent.data),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:'appName:%22sync-lms%22%20AND%20%22RPS.COURSE_COMPLETION.SAVED%22%20AND%20%22514%22'),sort:!('@timestamp',desc)))
  - Action: Reschedule the completion event :) 
---

## Check services

### Check
The purpose of the review is confirm apps/sites are working properly, Main validations to do here are:
 - Confirm we Newrelic doesn't register activity for each site/app in the list.
 - look for unusual and important picks in times for each site/app in the list.

On this card you can find the services of the Provider Team domain provider services https://trello.com/c/B5qgltzv/

#### Check services in new relic

- webservices.cebroker.com [Go to Newrelic](https://rpm.newrelic.com/accounts/1823567/applications/88529546/transactions) 

- signup.providers.cebroker.com/api [Go to Newrelic](https://rpm.newrelic.com/accounts/1823567/applications/97607287/transactions) 

- providers.cebroker.com [Go to Newrelic](https://rpm.newrelic.com/accounts/1823567/applications/83635034/transactions) 

- api.cebroker.com/v2 [Go to Newrelic](https://rpm.newrelic.com/accounts/1823567/applications/83634933/transactions#sort_by=slowest)

- ceb-events-gateway-provider-cq-evacuate [Go to Newrelic](https://rpm.newrelic.com/accounts/1823567/applications/218922880/transactions?type=Nodejs&show_browser=false#id=5b224f746865725472616e73616374696f6e2f4e6f64656a732f4556454e54532047415445574159204556414355415445222c22225d)

- ceb-events-gateway-course-cq-evacuate [Go to Newrelic](https://rpm.newrelic.com/accounts/1823567/applications/222600598/transactions?type=Nodejs&show_browser=false#id=5b224f746865725472616e73616374696f6e2f4e6f64656a732f4556454e54532047415445574159204556414355415445222c22225d)



#### Check services in grafana

- api.rosters.providers.cebroker.com [Go to Grafana](https://metrics.cebroker.com/d/nctXdzeZz/provider-core-api-general-dashboard-influxdb?orgId=1&var-range=1m&var-service=All&var-instance=All&var-datacenter=All)

- api.providers.cebroker.com [Go to Grafana](https://metrics.cebroker.com/d/nctXdzeZz/provider-core-api-general-dashboard-influxdb?orgId=1&var-range=1m&var-service=All&var-instance=All&var-datacenter=All)

- api.attachments.providers.cebroker.com [Go to Grafana](https://metrics.cebroker.com/d/nctXdzeZz/provider-api-servers-general-dashboard-influxdb?orgId=1&var-range=10m&var-service=attachment_api&var-instance=All&var-datacenter=All)


###  Action
Request the status of services to the IT team and perform a search that is generating issues in the services.


### Note 
When unusual behavior is found in the services of new relic, it must be contrasted with the ELK information in the time period that the behavior was evidenced.


## Trello
The purpose is check the backlog cards that have a close due date:


- [Go to Damat](https://damat.test.condorlabs.io/reports/5b212ef1b9c8c8ed628b2336/tasksNearToExpire/html)

---
## Metrics

### Check
The purpose of the review is confirm apps/sites are working properly, Main validations to do here are:
 - Confirm we Metrics doesn't register activity for each site/app in the list.
 - look for unusual and important picks in times for each site/app in the list.

--

- Course Mapper [Go to Metrics](https://metrics.cebroker.com/d/zFl_14tGz/course-mapper?orgId=1&from=now-24h&to=now)

- provider-checker [Go to Metrics](https://metrics.cebroker.com/d/vkZBibeik/provider-checker?orgId=1&from=now-24h&to=now)

- course-checker [Go to Metrics](https://metrics.cebroker.com/d/cbSVWxeik/course-checker?orgId=1&from=now-24h&to=now)

- XML Webservice [Go to Metrics](https://metrics.cebroker.com/d/cbAX478mk/roster-posting-service?refresh=1m&orgId=1&from=now-24h&to=now)

- Event Gateway [Go to Metrics](https://metrics.cebroker.com/d/albbqubmk/events-gateway?orgId=1&from=now-24h&to=now)

- Provider Alerts [Go to Metrics](https://metrics.cebroker.com/d/WiDEn27Wz/alerts?orgId=1&from=now-24h&to=now)

- Lms-sync [Go to Metrics](https://metrics.cebroker.com/d/J_F0NWpWk/lms-sync?orgId=1)

- Lms-checker [Go to Metrics](https://metrics.cebroker.com/d/_Ec03zCGk/lms-checker?orgId=1&from=now-24h&to=now)

- Roster api [Go to Metrics](https://metrics.cebroker.com/d/4sbVU4dWz/api-roster-provider-cebroker-com?refresh=1m&orgId=1)

- Attachment api [Go to Metrics](https://metrics.cebroker.com/d/d_WmaKNMz/attachment-api)

- Automation Task [Go to Metrics](https://metrics.cebroker.com/d/njxmH3Inz/helpdesk?orgId=1)


###  Action
Request the status of services to the IT team and perform a search that is generating issues in the services.


### Note 
When unusual behavior is found in the services of metrics, it must be contrasted with the ELK information or new relic in the time period that the behavior was evidenced.

---
## ELK  Errors 
### Check

- Critical errors in https://secure.cebroker.com for last 24 hours: ** [GO to ELK ISF.CEBroker.Web](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,appName,messageEvent.level,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:messageEvent.level,negate:!t,params:(query:Information,type:phrase),type:phrase,value:Information),query:(match:(messageEvent.level:(query:Information,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:ISF.CEBroker.Web,type:phrase),type:phrase,value:ISF.CEBroker.Web),query:(match:(appName:(query:ISF.CEBroker.Web,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',desc))) ** [short](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,appName,messageEvent.level,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:messageEvent.level,negate:!t,params:(query:Information,type:phrase),type:phrase,value:Information),query:(match:(messageEvent.level:(query:Information,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:ISF.CEBroker.Web,type:phrase),type:phrase,value:ISF.CEBroker.Web),query:(match:(appName:(query:ISF.CEBroker.Web,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:'("provider"%20%7C%7C%20"course")%C2%A0%26%26%20!!"Thread%20was%20being%20aborted"%20%26%26%20!!"Object%20reference%20not%20set%20to%20an%20instance%20of%20an%20object"'),sort:!('@timestamp',desc)))

- Critical errors in https://webservices.cebroker.com for last 24 hours: ** [GO to ELK ISF.CEBroker.WebService.XMLProcess](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,appName,messageEvent.level,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:messageEvent.level,negate:!t,params:(query:Information,type:phrase),type:phrase,value:Information),query:(match:(messageEvent.level:(query:Information,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:ISF.CEBroker.WebService.XMLProcess,type:phrase),type:phrase,value:ISF.CEBroker.WebService.XMLProcess),query:(match:(appName:(query:ISF.CEBroker.WebService.XMLProcess,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',desc))) ** [Short](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,appName,messageEvent.level,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:messageEvent.level,negate:!t,params:(query:Information,type:phrase),type:phrase,value:Information),query:(match:(messageEvent.level:(query:Information,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:ISF.CEBroker.WebService.XMLProcess,type:phrase),type:phrase,value:ISF.CEBroker.WebService.XMLProcess),query:(match:(appName:(query:ISF.CEBroker.WebService.XMLProcess,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:'!!"%25%7Bmessage%7D"%20%26%26!!"not%20connected%20to%20ORACLE"%20%26%26%20!!"is%20Not%20Authorized"%20%26%26%20!!"No%20attendee%20information%20provided"%20%26%26%20!!"Error%20searching%20provider"%20%20%26%26%20!!"NOT_FOUND"%20%20%26%26%20!!"Tag%20roster%20not%20found"%20%26%26%20!!"The%20following%20elements%20are%20not%20closed:%20license"%20%26%26%20!!"character%20string%20buffer%20too%20small"'),sort:!('@timestamp',desc)))

- Critical errors in https://api.cebroke.com/v2 for last 24 hours: ** [GO to ELK CEBroker WebAPI v2](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,appName,messageEvent.level,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:messageEvent.level,negate:!t,params:(query:Information,type:phrase),type:phrase,value:Information),query:(match:(messageEvent.level:(query:Information,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:'CEBroker%20WebAPI%20v2',type:phrase),type:phrase,value:'CEBroker%20WebAPI%20v2'),query:(match:(appName:(query:'CEBroker%20WebAPI%20v2',type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',desc))) ** [Short](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,appName,messageEvent.level,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:messageEvent.level,negate:!t,params:(query:Information,type:phrase),type:phrase,value:Information),query:(match:(messageEvent.level:(query:Information,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:'CEBroker%20WebAPI%20v2',type:phrase),type:phrase,value:'CEBroker%20WebAPI%20v2'),query:(match:(appName:(query:'CEBroker%20WebAPI%20v2',type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:'("Providers"%20%7C%7C%20"courses")%20%26%26%20!!"xbw5mZ9DaIaq6iLnI7PVBlVkSY6LZo1v"%20%26%26%20!!"deadlock%20detected%20while%20waiting%20for%20resource"%20%26%26%20!!"The%20Transaction%20reference%20cannot%20be%20empty"'),sort:!('@timestamp',desc)))

- Check HEALTHQA Logs for last 24 hours: ** [GO to ELK  HEALTHQA Logs](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,appName,messageEvent.level,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:messageEvent.level,negate:!t,params:(query:Information,type:phrase),type:phrase,value:Information),query:(match:(messageEvent.level:(query:Information,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:HEALTHQA,type:phrase),type:phrase,value:HEALTHQA),query:(match:(appName:(query:HEALTHQA,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',desc))) ** [Link](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,appName,messageEvent.level,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:messageEvent.level,negate:!t,params:(query:Information,type:phrase),type:phrase,value:Information),query:(match:(messageEvent.level:(query:Information,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:HEALTHQA,type:phrase),type:phrase,value:HEALTHQA),query:(match:(appName:(query:HEALTHQA,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:'!!"character%20string%20buffer%20too%20small"%20%26%26%20!!"The%20board%20doesn!'t%20exist"%20%26%26%20!!"character%20to%20number%20conversion%20error%20at"%20%26%26%20!!"index%20for%20PL%2FSQL%20table%20out%20of%20range%20for%20host%20language%20array%20at%20line"%20%26%26%20!!"no%20data%20found%20at"%20%26%26%20!!"ORA-03113"%20%26%26%20!!"An%20invalid%20character%20was%20found%20in%20text%20content"%20%26%26%20!!"ORA-01422"'),sort:!('@timestamp',desc)))

- Critical errors in https://accounts.cebroker.com Redis Error  `AuthorizationCodeProvider`  for last 24 hours: ** [GO to ELK  CEBroker Accounts Service](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,appName,messageEvent.level,messageEvent.data),filters:!((%27$state%27:(store:appState),meta:(alias:!n,disabled:!f,index:%2787ebc1b0-c196-11e8-ad5e-f9bdcb114973%27,key:messageEvent.level,negate:!t,params:(query:Information,type:phrase),type:phrase,value:Information),query:(match:(messageEvent.level:(query:Information,type:phrase)))),(%27$state%27:(store:appState),meta:(alias:!n,disabled:!f,index:%2787ebc1b0-c196-11e8-ad5e-f9bdcb114973%27,key:appName,negate:!f,params:(query:%27CEBroker%20Accounts%20Service%27,type:phrase),type:phrase,value:%27CEBroker%20Accounts%20Service%27),query:(match:(appName:(query:%27CEBroker%20Accounts%20Service%27,type:phrase)))),(%27$state%27:(store:appState),meta:(alias:!n,disabled:!f,index:%2787ebc1b0-c196-11e8-ad5e-f9bdcb114973%27,key:messageEvent.data,negate:!f,params:(query:AuthorizationCodeProvider,type:phrase),type:phrase,value:AuthorizationCodeProvider),query:(match:(messageEvent.data:(query:AuthorizationCodeProvider,type:phrase))))),index:%2787ebc1b0-c196-11e8-ad5e-f9bdcb114973%27,interval:auto,query:(language:lucene,query:%27%27),sort:!(%27@timestamp%27,desc))) ** [Short](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,appName,messageEvent.level,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:messageEvent.level,negate:!t,params:(query:Information,type:phrase),type:phrase,value:Information),query:(match:(messageEvent.level:(query:Information,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:'CEBroker%20Accounts%20Service',type:phrase),type:phrase,value:'CEBroker%20Accounts%20Service'),query:(match:(appName:(query:'CEBroker%20Accounts%20Service',type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:messageEvent.data,negate:!f,params:(query:AuthorizationCodeProvider,type:phrase),type:phrase,value:AuthorizationCodeProvider),query:(match:(messageEvent.data:(query:AuthorizationCodeProvider,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',desc)))

- Check Ghost Transactions for Provider for last 72 hours: ** [GO to ELK  Ghost Transactions](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(display:Off,pause:!f,value:0),time:(from:now-72h,mode:relative,to:now))&_a=(columns:!(_source),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'cebroker_elk-*',key:messageEvent.level,negate:!f,params:(query:Error,type:phrase),type:phrase,value:Error),query:(match:(messageEvent.level:(query:Error,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'cebroker_elk-*',key:appName,negate:!f,params:(query:'CEBroker%20WebAPI%20v2',type:phrase),type:phrase,value:'CEBroker%20WebAPI%20v2'),query:(match:(appName:(query:'CEBroker%20WebAPI%20v2',type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:h,query:(language:lucene,query:'%22Providers%20Ghost%22'),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f)))) ** [Short](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(display:Off,pause:!f,value:0),time:(from:now-72h,mode:relative,to:now))&_a=(columns:!(_source),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'cebroker_elk-*',key:messageEvent.level,negate:!f,params:(query:Error,type:phrase),type:phrase,value:Error),query:(match:(messageEvent.level:(query:Error,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'cebroker_elk-*',key:appName,negate:!f,params:(query:'CEBroker%20WebAPI%20v2',type:phrase),type:phrase,value:'CEBroker%20WebAPI%20v2'),query:(match:(appName:(query:'CEBroker%20WebAPI%20v2',type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:h,query:(language:lucene,query:'"Providers%20Ghost"'),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f))))

- Check Error `General Errors` in https://webservices.cebroker.com for last 24 hours: ** [GO to ELK  General Errors](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'cebroker_elk-*',key:appName,negate:!f,params:(query:ISF.CEBroker.WebService.XMLProcess,type:phrase),type:phrase,value:ISF.CEBroker.WebService.XMLProcess),query:(match:(appName:(query:ISF.CEBroker.WebService.XMLProcess,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:m,query:(language:lucene,query:'%22ORA-%22%20%7C%7C%20%22Connection%20request%20timed%20out%22%20%7C%7C%20%22EXTERNAL%22'),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f)))) ** [Short](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'cebroker_elk-*',key:appName,negate:!f,params:(query:ISF.CEBroker.WebService.XMLProcess,type:phrase),type:phrase,value:ISF.CEBroker.WebService.XMLProcess),query:(match:(appName:(query:ISF.CEBroker.WebService.XMLProcess,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:m,query:(language:lucene,query:'("ORA-"%20%7C%7C%20"Connection%20request%20timed%20out"%20%7C%7C%20"EXTERNAL")%20%26%26%20!!"GRAPHQL_PARSE_FAILED"%20%26%26%20!!"no%20data%20found"%20%26%26%20!!"not%20connected%20to%20ORACLE"%20%26%26%20!!"character%20string%20buffer%20too%20small"'),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f))))

- Check Error `Throttling Errors` in https://webservices.cebroker.com for last 24 hours: ** [GO to ELK  Throttling Errors](https://elk.cebroker.com/goto/d6f841a0ee209c1daf2c28f0644290c2) ** 

- Critical errors in https://api.rosters.providers.cebroker.com for last 24 hours: ** [GO to ELK roster-posting](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data,appName,priority,messageEvent.level,_id),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:priority,negate:!t,params:(query:INFORMATION,type:phrase),type:phrase,value:INFORMATION),query:(match:(priority:(query:INFORMATION,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:providers-roster-api,type:phrase),type:phrase,value:providers-roster-api),query:(match:(appName:(query:providers-roster-api,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:m,query:(language:lucene,query:''),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f)))) ** [Short](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data,appName,priority,messageEvent.level,_id),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:priority,negate:!t,params:(query:INFORMATION,type:phrase),type:phrase,value:INFORMATION),query:(match:(priority:(query:INFORMATION,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:providers-roster-api,type:phrase),type:phrase,value:providers-roster-api),query:(match:(appName:(query:providers-roster-api,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:m,query:(language:lucene,query:'!!"ERROR_VALIDATING_SCHEMA_JOI"%20%26%26%20!!"ERROR_VALIDATING_SCHEMA_AJV"%20%26%26%20!!"Tag%20roster%20not%20found"%20%26%26%20!!"is%20Not%20Authorized"%20%26%26%20!!"PROVIDER_UPLOAD_ERROR"%20%20%26%26%20!!"ERROR_PUT_HEALTH_TO_INVENTORY"%26%26%20!!"externalError"%20%26%26%20!!"The%20pool%20is%20probably%20full"%20%26%26%20!!"Attendees%20not%20found%20for%20the%20headerId"%20%26%26%20!!"is%20not%20allowed"'),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f))))

- Critical errors in https://api.providers.cebroker.com for last 24 hours: ** [GO to ELK api-providers](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data,appName,priority,messageEvent.level,_id),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:providers-core-api,type:phrase),type:phrase,value:providers-core-api),query:(match:(appName:(query:providers-core-api,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:m,query:(language:lucene,query:''),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f)))) ** [Short](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data,appName,priority,messageEvent.level,_id),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:providers-core-api,type:phrase),type:phrase,value:providers-core-api),query:(match:(appName:(query:providers-core-api,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:messageEvent.level,negate:!t,params:(query:Information,type:phrase),type:phrase,value:Information),query:(match:(messageEvent.level:(query:Information,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:m,query:(language:lucene,query:'!!"is%20required"%20%26%26%20!!"GRAPHQL_PARSE_FAILED"%20%26%26%20!!"already%20exists"%20%20!!"must%20be%20a%20number"%20%26%26%20!!"DeprecationWarning"'),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f))))

- Check Dashboard cache Logs for last 24 hours: ** [GO to ELK  Dashboard cache Logs](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data,priority,appName),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:priority,negate:!f,params:(query:ERROR,type:phrase),type:phrase,value:ERROR),query:(match:(priority:(query:ERROR,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:hostName,negate:!f,params:(query:ceb-bdu-provider-schedule-tasks,type:phrase),type:phrase,value:ceb-bdu-provider-schedule-tasks),query:(match:(hostName:(query:ceb-bdu-provider-schedule-tasks,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',desc))) ** [Short](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data,priority,appName),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:priority,negate:!f,params:(query:ERROR,type:phrase),type:phrase,value:ERROR),query:(match:(priority:(query:ERROR,type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:hostName,negate:!f,params:(query:ceb-bdu-provider-schedule-tasks,type:phrase),type:phrase,value:ceb-bdu-provider-schedule-tasks),query:(match:(hostName:(query:ceb-bdu-provider-schedule-tasks,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:'!!"is%20deprecated"'),sort:!('@timestamp',desc)))


- Logs **AWS Provider Sync** for last 24 hours: ** [GO to ELK /aws/lambda/ceb-providers-sync](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data,appName,messageEvent.level),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:%2Faws%2Flambda%2Fceb-providers-sync-1,type:phrase),type:phrase,value:%2Faws%2Flambda%2Fceb-providers-sync-1),query:(match:(appName:(query:%2Faws%2Flambda%2Fceb-providers-sync-1,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:m,query:(language:lucene,query:''),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f)))) ** [Short](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data,appName,messageEvent.level),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:%2Faws%2Flambda%2Fceb-providers-sync-1,type:phrase),type:phrase,value:%2Faws%2Flambda%2Fceb-providers-sync-1),query:(match:(appName:(query:%2Faws%2Flambda%2Fceb-providers-sync-1,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:m,query:(language:lucene,query:''),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f))))
 
- Check unprocessed messages **LMS SYNC**: ** [Go to ELK unprocessed messages LMS-SYNC](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.level,messageEvent.data),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:'appName:%20%22sync-lms%22%20%26%26%20(%22MSG_NOT_PROCESSED%22%20%7C%7C%20%22LMS.COURSE.FAILED%22%20%7C%7C%20%22ATTENDEE_NOT_FOUND%22)'),sort:!('@timestamp',desc))) ** 

- Check **Course Mapper Worker**: ** [Go to ELK Course Mapper Worker](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(messageEvent.level,messageEvent.data),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:%22course-mapper-worker%22),sort:!('@timestamp',desc))) **

### Action
Get additional information about the error and why it is caused.

---
## Courses Applications Duplicates
### Check
Identify `PENDING` course application when they should be registered because of the autoapproved flag.

Explain [Card duplicate course versions for same board](https://trello.com/c/Ztg8VkNa/23-8-prov-suite-1-duplicate-course-versions-for-same-board-one-pending-one-approved-and-2-pending-version-for-course-that-should-ha#comment-5b64ae14c529836626f14417)

Example https://trello.com/c/ZKEKdQnP

### Action
Send it to QA team and they creates data manipulation cards to fix them.

---
### PENDING

***

Add in the `BG_DEV_SUPPORT_DAILY_REVIEW` job the counts of the roster uploads with errors and those that are pending for each service.



---
## Checkers Review

Our checker are really important components we need to keep track on, there's a slack channel specially to them called **#ceb-prov-checker-prod**; in this channel we get realtime alerts when the checker identifies a data dissmatch, The procedure to support these components will be that starting the day we will need to identify the source of the data missmatch and define a trello card referencing the slack alerts with the enough info that someone is able to start solving the missmatch. 
After all of the alerts are reviewed this card will be posted on the slack channel meaning this behavior that all the previous alerts have been reviewed.

Below there are the ELK querys to review cases

- Data Mismatch in Provider Checker for last 24 hours: ** [GO to ELK Provider Checker](https://elk.cebroker.com/goto/8ca8455ed2382cd45a1e7a739bccb842) **

- Data Mismatch in Course Checker for last 24 hours: ** [GO to ELK Course Checker](https://elk.cebroker.com/goto/c26a17cd6c84cd34d7f2005008a0f6c6) **

### Events deleted
- research the events `deleted`
- research the deleted entities in mongo
- if there is data that was deleted in oracle and not in mongo, the data must be synchronized.

note: if the event `deleted` is from a provider aplications, compare the date of the ELK event with the sync date of the provider aplications. if the deleted event has a longer date, the data must be synchronized.

- Event deleted in Course ** [Go to ELK Event deleted Course](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-6M,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:Event-Gateway---Evacuate,type:phrase),type:phrase,value:Event-Gateway---Evacuate),query:(match:(appName:(query:Event-Gateway---Evacuate,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:m,query:(language:lucene,query:'%22COURSE.APPLICATION.DELETED%22%20%7C%7C%20%22COURSE.BASIC_INFO.DELETED%22%20%7C%7C%20%22COURSE.OFFERING.DELETED%22'),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f)))) **

- Event deleted in provider ** [Go to ELK deleted Provider](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-6M,mode:quick,to:now))&_a=(columns:!(hostName,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:Event-Gateway---Evacuate,type:phrase),type:phrase,value:Event-Gateway---Evacuate),query:(match:(appName:(query:Event-Gateway---Evacuate,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:m,query:(language:lucene,query:'%22PROVIDER.APPLICATION.DELETED%22%20%7C%7C%20%22PROVIDER.BASIC_INFO.DELETED%22%20%20%7C%7C%20%22PROVIDER.USER.DELETED%22'),sort:!('@timestamp',desc),uiState:(vis:(legendOpen:!f)))) **

### Provider evacute

- Provider evacute logs ** [Go to ELK provider evacute logs ](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(appName,hostName,messageEvent.data),filters:!((%27$state%27:(store:appState),meta:(alias:!n,disabled:!f,index:%2787ebc1b0-c196-11e8-ad5e-f9bdcb114973%27,key:appName,negate:!f,params:(query:Event-Gateway---Evacuate,type:phrase),type:phrase,value:Event-Gateway---Evacuate),query:(match:(appName:(query:Event-Gateway---Evacuate,type:phrase))))),index:%2787ebc1b0-c196-11e8-ad5e-f9bdcb114973%27,interval:auto,query:(language:lucene,query:%22prov-cq-evacuate%22),sort:!(%27@timestamp%27,desc))) **

### Course evacuate

- Course evacute logs ** [Go to ELK Course evacute logs ](https://elk.cebroker.com/app/kibana#/discover?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(appName,hostName,messageEvent.data),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',key:appName,negate:!f,params:(query:Event-Gateway---Evacuate,type:phrase),type:phrase,value:Event-Gateway---Evacuate),query:(match:(appName:(query:Event-Gateway---Evacuate,type:phrase))))),index:'87ebc1b0-c196-11e8-ad5e-f9bdcb114973',interval:auto,query:(language:lucene,query:%22course-cq-evacuate%22),sort:!('@timestamp',desc))) **

## Lambda

The purpose of the review is confirm apps/sites are working properly, Main validations to do here are:

- Confirm we Lambda's doesn't register activity for each site/app in the list.
- look for unusual and important picks in times for each site/app in the list.

#### Check

- Provider's Event Gateway: **[Go to AWS](http://cort.as/-IUJA)**
- Provider Sync: **[Go to AWS](http://cort.as/-IUJT)**
- AWS Provider Dashboard: **[Go to AWS](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=CEB-Provider-DailyDevSupport)**








