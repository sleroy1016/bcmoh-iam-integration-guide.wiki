Welcome to the MOH IAM integration guide wiki!

This guide is intended for intended for developers, integration specialists and architects that want to integrate with Ministry OIDC authorization service.

The scenario covered in this guide is currently limited to Point of Service ( POS) applications connecting to Ministry API protected by the [API gateway from DataBC powered by kong](https://developer.gov.bc.ca/API-Gateway-(powered-by-Kong-CE))  and sending HL7v2 messages security over https.  In this case, the user is not part of the MOH ID federation and access right to the API is granted to the POS application itself. The API is thus protected by a oauth client credential flow , is confidential and requires to be enrolled on its own right to get access to the API.

##insert image from p40 from ppt once on new wiki
[[wiki-images/credential-flow-pattern.JPG]]
 

API must conform to the BC government API guideline found [here](https://github.com/bcgov/api-guidelines)

The draft standards defined for this scenario include:
 - URI standard
 - scope and audience standard
 - message security standard
 - access token guidelines for the client credential flow
 - message header and message correlation guidelines
 - error handling and response standard

