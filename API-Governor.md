## Why API Governor?

API Governor is a policy enforcement layer for APIs. Policies are typically like SLA tiers, Security (authorization) and IP filtering. API Governor is responsible to capture the policies via an API Portal and enforce the policies at run-time via an API Proxy. API Portal is primarily responsible for Developer engagement (subscription management, developer on-boarding, API usage metrics) while API Proxy abstracts the underlying APIs (agnostically irrespective of the API technology stack) to aid in document generation, SLA policy enforcement and API call identification and subsequent authorization.

While, there are a ton of commercial API Mgmt. tools like APIGee, Mashery, 3Scale, MuleSoft and Akana, however there aren't much options for an extensible API Mgmt. framework. 

API Governor is completely built of open source technologies and designed for scale first approach.

## What is the need for API Governor?

Most of the API or service implementations were not designed for an API first approach. API Documentation, Developer engagement, API usage metrics were mostly afterthought and nice to have features as opposed to must have. Also, most often the actual API implementation might be based on a technology stack and a specific implementation on a specific technology stack may limit its API Mgmt. capabilities. For e.g., 