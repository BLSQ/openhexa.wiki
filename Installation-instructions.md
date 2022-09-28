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

#### App deployment

The [openhexa-app](https://github.com/BLSQ/openhexa-app) component is a rather standard [Django](https://www.djangoproject.com/) application. Deploying it with Kubernetes consists in:

1. Creating a Kubernetes `Deployment`, a `Service` and exposing it with an `Ingress`
1. Creating a `Deployment` resources for the `datasources_worker` command
1. Creating `CronJob` in Kubernetes for the `environment_sync` and `datasource_sync` commands
1. Creating a `Secret` and a `ConfigMap` for the values required by the app component (see `settings.py` for the parameter reference)

#### Frontend deployment

The [openhexa-frontend](https://github.com/BLSQ/openhexa-frontend) component is a [NextJS](https://nextjs.org/) React application. Deploying it with Kubernetes consists in:

1. Creating a Kubernetes `Deployment`, a `Service` and exposing it with an `Ingress`
1. Creating a `Secret` and a `ConfigMap` for the values required by the app component (see `.env.local.dist` for the parameter reference)

#### Notebooks deployment

The recommended way to deploy the OpenHexa notebooks component is to use the Helm Chart provided by the [Zero To Kubernetes](https://zero-to-jupyterhub.readthedocs.io/en/latest/) project.

#### Pipelines deployment

The recommended way to deploy the OpenHexa pipeline component is to use the Helm Chart provided by [Airflow](https://airflow.apache.org/docs/helm-chart/stable/index.html).