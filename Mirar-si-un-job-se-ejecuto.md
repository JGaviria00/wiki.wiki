
# Identificar el JOB

Para identificar que job es podemos revisar la siguiente [tabla](https://docs.google.com/spreadsheets/d/1nd9E9ugpT6t4U0aCr7Gs2v-UG48d4NyYxCySAmaLWK8/edit#gid=0).

Luego podemos ejecutar las siguientes consultas. 
``` sql
select *
from dba_scheduler_jobs sj
where sj.job_name in ('PROV_EXPIRE');

select *
from dba_scheduler_job_log sjl
where sjl.job_name in ('PROV_EXPIRE')
order by sjl.log_date desc;

select jld.*
from dba_scheduler_job_log jl
inner join dba_scheduler_job_run_details jld
on jl.log_id=jld.log_id
where jl.job_name in('PROV_EXPIRE')
order by jl.log_date desc;
```
 NOTA: cambiamos PROV_EXPIRE por el nombre del JOB. 

