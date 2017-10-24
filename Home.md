## Why API Governor?

API Governor is a policy enforcement layer for APIs. Policies are typically like SLA tiers, Security (authorization) and IP filtering. API Governor is responsible to capture the policies via an API Portal and enforce the policies at run-time via an API Proxy. API Portal is primarily responsible for Developer engagement (subscription management, developer on-boarding, API usage metrics) while API Proxy abstracts the underlying APIs (agnostically irrespective of the API technology stack) to aid in document generation, SLA policy enforcement and API call identification and subsequent authorization.

While, there are a ton of commercial API Mgmt. tools like APIGee, Mashery, 3Scale, MuleSoft and Akana, however there aren't much options for an extensible API Mgmt. framework. 

API Governor is completely built of open source technologies and designed for scale first approach.

## What is the need for API Governor?

Most of the API or service implementations were not designed for an API first approach. API Documentation, Developer engagement, API usage metrics were mostly afterthought and nice to have features as opposed to must have. Also, most often the actual API implementation might be based on a technology stack which may limit its API Mgmt. capabilities. For e.g., an API based out of Ruby of Rails would have trouble generating documentation using Swagger as Swagger Core does not support Rails at this time. Such an implementation could use API Governor to extend their API Mgmt. capabilities.

## What is unique about API Governor?

While the below sections details out the complete feature set of this framework, API Governor is built for scale. The complete solution stack is on kubernetes and specific pods for each Microservice, like API Proxy (Tomcat) pod, Redis pod, Logging pod etc.,

The API Portal is built of Liferay, API Proxy with Spring and Tomcat run-time which will be installed and spawned by a button click.

Below are the feature set that will be supported by the API Governor.

1. Developer Portal
  * API Documentation
  * API Test console
  * API Exchange
  * Portal Role and User Mgmt.
  * Register Apps and manage API Keys

2. Governance
  * Design time
    * Security policies
    * SLA
  * Run time
    * Thresholding
    * API Versioning

3. Monitoring
  * API level checks
    * API calls categorization
    * API call errors
  * System level checks
    * CPU
    * Memory
    * Disk
    * Load
    * Network
  * Process/Application Checks
    * Process identification
    * Threading information
    * Memory Utilization
  * Message Flow checks
    * Active clients
    * Request/response messages
    * Response codes
    * Connect failures

4. Dashboard
  * Proxy traffic
    * Plots overall traffic for all of the APIs in an organization
    * Represents the number of API requests and responses
  * Developer engagement
    * Measures the average number of API calls for registered developers during the selected period of time
    * Shows you active and highly active developers
   * Developer Apps
    * Traffic for your top-performing developer apps for the selected time period

5. API Testing
  * Test case execution
   * Group of HTTP calls executed sequentially 
   * Uptime
   * Performance
   * Correctness (policy and function)
  * Test run scheduling
   * Multi environment configuration
   * Location based testing

## Architecture

![](https://layerstak.files.wordpress.com/2017/10/architecture.jpg)

## System Architecture

### API Portal Server
API Portal Server is responsible for developer engagement and API listing. API Portal will be used by the Unify API developers to list and publish their APIs. API Developers will have the ability to subscribe to the APIs listed and get authorized through a process to access these APIs. The APIs will be authorized through OAuth2 protocol.
### API Proxy layer
API Proxy layer is responsible to implement the policies at runtime defined for the API in the API Portal. SLA and Security policies defined in the Portal Server are cached in the API Proxy layer and implemented through spring interceptors. API Proxy will also interface with the Identity provider to authenticate the calls and authorize using OAuth2. Section 1.1.2 details the key service components needed to implement the solution

The solution is spanned out on Google Cloud Platform.

1. API Proxy Layer
* Spring Boot Containerized images on Kubernetes.
* Redis cache on Compute instance
* NoSQL Audit store on Compute instance
* Nginx HTTP LB on Compute instance

2. Developer Portal Layer
* LIFERAY on Compute instance
* User Mgmt using IAM

