# OpenHexa installation instructions

The OpenHexa platform is composed of multiple components, each having it own repository: 

- [BLSQ/openhexa-app](https://github.com/BLSQ/openhexa-app): the **App component** (Django app for business logic & API)
- [BLSQ/openhexa-frontend](https://github.com/BLSQ/openhexa-frontend): the **Frontend component**, a React/NextJS application
- [BLSQ/openhexa-notebooks](https://github.com/BLSQ/openhexa-notebooks): the **Notebooks component**, a customized [JupyterHub](https://jupyter.org/hub) setup
- [BLSQ/openhexa-pipelines](https://github.com/BLSQ/openhexa-pipelines): the **Pipelines component**, a series of data pipelines running on [Airflow](https://airflow.apache.org/)

The recommended way to deploy OpenHexa is to use [Kubernetes](http://kubernetes.io/). For a local development install, Docker is enough.

## Development installation

The easiest way to install OpenHexa on a local development machine is to use Docker.

The different component repositories mentioned above contain the instructions for a local installation.

## Deploying OpenHexa

[Kubernetes](https://kubernetes.io/) is the recommended way to deploy OpenHexa.

### Pre-requisites

To deploy OpenHexa, you will need:

- A [Kubernetes](https://kubernetes.io/) cluster
- A [PostgreSQL](https://www.postgresql.org/) server
- A way to provision object storage, such as AWS S3, Google Cloud GCS, or an open-source equivalent

### Deployment

🚧 For now, the different components must be installed separately. We are currently working on a [Helm](https://helm.sh/) chart that will facilitate the deployment of OpenHexa. In the meantime, you will find below a high-level overview of how OpenHexa is deployed on a Kubernetes cluster. Don't hesitate to [reach out](https://github.com/BLSQ/openhexa/discussions) if you need assistance with an OpenHexa deployment.