## Background

The sBTC bridge and API applications have been developed so far on two separate stacks for the staging and production environments.

We currently use Linode (Akamai) for the staging build/deployment process and Google Cloud Platform for the production and CI environments. 

This supported the initial prototyping and bootstrapping phase of the Bridge project but maintaining this going forward will dilute the skillsets and focus required to set up a robust CI for the Bridge project.

The CI supports the following;

* Geographical load balancing of client and api applications
* Support for multiple networks (testnet, mainnet)
* Support for full multiple blockchain nodes (stacks, bitcoin)
* Redundancy in the data layer
* Scalability of the API and DB layers
* Backup / restore data features

## Proposal

The suggestion is to move the staging environment into GCP, allowing us to consolidate problem solving and configuration for a single service provider.

The Staging environment will mirror production as far as possible but will be served on a different domain.


## CI Definition

The migration will provide the context for the following;

### Client CI

1. Client deploys on PR merge to `staging` branch assuming all CI checks pass
2. Staging client has stable ssl URL e.g. https://staging.sbtc.world
3. Client deploys on PR merge to `main` branch assuming all CI checks pass
4. Production client has stable ssl URL e.g. https://sbtc.world
5. Staging and production clients are hosted on Cloudflare


### API CI

1. The API node express app runs in GCP Kubernetes cluster
2. The cluster provides scalability, redundancy and availability of the api as needed via configuration.
3. Scalability, redundancy and availability of the db are provided using [Mongo Atlas](https://cloud.mongodb.com/) service provider.
4. GCP supports integration with [Atlas](https://console.cloud.google.com/marketplace/product/mongodb/mdb-atlas-self-service?referrer=search&project=zippy-parity-383915)

Bridge API
Have one each of these “deployments” for mainnet and testnet

Mongodb
Atlas
K8s
Need to check pricing assuming average 1 RPS over a month: $XXX

## Costs

The initial migration of staging from Linode to GCP will be 20 - 30 hours. 

The work has been costed within the scope of CB872 - see https://github.com/stacksgov/Stacks-Grant-Launchpad/issues/872

## Appendix

**Bridge Web**
* Static files
* Can use any service
* Uses GCP Buckets for Production
* Uses CloudFlare for Developer branches
* Load Balancer -> reads Bucket

**Deployment API**
* Dockerfile.api
* Cloud Run or K8s
* CHANGES(mijoco)
* Fork Dockerfile into Dockerfile.api
* Read chain from env variable
* Disable time here

**Deployment Functions**
* Dockerfile.lambda
* Google Lambda or K8s
* CHANGES(mijoco)
* Fork Dockerfile into Dockerfile.timer
* Read chain from env variable
* Disable the http request handler



  
