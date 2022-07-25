### Requisitos

- Tener AWS CLI V2
- Tener estos profiles en .aws/credentials
	```python
	[prod-ec]  
	aws_access_key_id=AKIAI24VEGKE3LDD5KJA  
	aws_secret_access_key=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
	[prod-ceb]  
	aws_access_key_id = AKIAXSX4HT2DT7DRV3DB  
	aws_secret_access_key = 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
	```
---

### Usar el siguiente comando

```bash
aws --profile prod-ec --region us-east-1 lambda invoke --function-name ceb-cwelk-providers-checker-lms-prod --cli-binary-format raw-in-base64-out --payload '{"startDate": "2022-07-25T00:00:00.000Z", "endDate": "2022-07-25T15:00:59.999Z"}' out --log-type Tail --query 'LogResult' --output text |  base64 -d
```

**NOTA**
Recorda cambiar la fecha por el dia y hora que necesitamos el checker.

---