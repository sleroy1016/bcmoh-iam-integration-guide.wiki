# Invoking an API protected by the MOH API Gateway

All API that are using the MOH API gateway and MOH OIDC authorization service should conform to the following basic URL pattern:

```code
PROD: https://bchlth.api.gov.bc.ca/{base-service}/{service-name}/{version}/{resource}
NON-PROD https://[evn].bchlth.api.gov.bc.ca/{base-service}/{service-name}/{version}/{resource}
```
## questions
```
 -What about non-prod? Should we adopt the PST/PROD approach from ehealthontario?
 -Should we define and differentiate base domain for  API when accessing from Internet and intranet?  ->check NRS URI standard
 - backend API URI?
 - Should we be more generic and simply conform to the BC gov guideline on API : https://<base domain>/<business function>/<application name>/<plural noun>?
```
Where for this example URL:

- ``https://api.example.gov.bc.ca`` is the base domain for the API endpoints (this is a fictitious example).
- `{base-service}` is the name of the service regrouping the category of service endpoints. Current base-service include: Pharmanet, PLR, PLIS, HCIM, Panorama
- `{service-name}` is the name of the microservice endpoint servicing the resource request.
- `{version}` is the target service version, for example the initial version will be `v1`. NOTE API should conform to the BC Government API Guidelines such as v<Major>.<Minor>.<Patch> but the URI only include the Significant release.
- `{resource}` is the resource path, such as:
  - `MedicationRequest` for Pharmanet, or
  - `Patient` for HCIM , or
  - `Observation` for PLIS

## Example URI

```code
https://api.example.org/PharmaNet/MedStatementService/v1/MedicationStatement/