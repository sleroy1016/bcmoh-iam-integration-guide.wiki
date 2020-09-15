# Invoking an API protected by the MOH API Gateway

All API that are using the MOH API gateway and MOH OIDC authorization service should conform to the following basic URL pattern:

```code
https://{base-domain}/{base-service}/{service-name}/{version}/{resource}
```
NOTE: backend API URI naming is the responsibility of the API product owner and should conform to the API owner organization standards. 

Where for this example URL:
- `{base-domain} is the base domain for the BC Health API endpoints protected by the API gateway. For front-end API serviced by the kong gateway, the base domain should be {evn}.bchlth.api.gov.bc.ca where `{env}` is the environment name servicing the resource request. For production, it should be blank and for non-production it can include the environment name such as PST, QA, TRN
- `{base-service}` is the name of the service regrouping the category of service endpoints. Current base-service include: Pharmanet, PLR, PLIS, HCIM, Panorama
- `{env}` is the environment name servicing the resource request. For production, it should be blank and for non-production it can include the environment name such as PST, QA, TRN
- `{service-name}` is the name of the microservice endpoint servicing the resource request.
- `{version}` is the target service version, for example the initial version will be `v1`. NOTE API should conform to the BC Government API Guidelines such as v<Major>.<Minor>.<Patch> but the URI only include the Significant release.
- `{resource}` is the resource path, such as:
  - `MedicationRequest` for Pharmanet, or
  - `Patient` for HCIM , or
  - `Observation` for PLIS

## Example URI

```code
https://bchlth.api.gov.bc.ca/PharmaNet/MedStatementService/v1/MedicationStatement/