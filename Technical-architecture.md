OpenHEXA is a data integration platform composed of a series of components:

- The **OpenHEXA backend**, usually called [`openhexa-app`](https://github.com/BLSQ/openhexa-app) for historical reasons, a Python/Django application providing a GraphQL API, a data pipelines orchestration engine and user management capabilities
- The **OpenHEXA frontend** ([`openhexa-frontend`](https://github.com/BLSQ/openhexa-frontend)), a Typescript/React/Next.js application providing the OpenHEXA user interface
- The **OpenHEXA notebooks** environment (see [`openhexa-notebooks`](https://github.com/BLSQ/openhexa-notebooks)), a heavily customized JupyterHub/JupyterLab setup

In terms of data storage, we have to make a distinction between:

- **Application data storage**, which resides in a PostgreSQL database
- **Workspace storage** or "user storage" (see [User manual](https://github.com/BLSQ/openhexa/wiki/User-manual#about-workspaces) for more information about workspaces), which is stored either in PosgtreSQL databases or in Object Storage buckets (Google Cloud Storage, AWS S3 or Minio)

When running code using Jupyter notebooks or OpenHEXA data pipelines, technical users can leverage the **OpenHEXA Python SDK** to interact with the OpenHEXA backend (see [`openhexa-sdk-python`](https://github.com/BLSQ/openhexa-sdk-python)).

Notebooks and data pipelines typically run in containers using one of our Docker images (see [`openhexa-docker-images`](https://github.com/BLSQ/openhexa-docker-images)).

The whole OpenHEXA stack is meant to be deployed in a **Kubernetes cluster**, so that notebooks and pipelines run in isolated environments and to leverage the auto-scaling capabilities offered by Kubernetes.

![OpenHEXA Architecture@2x (1)](https://github.com/BLSQ/openhexa/assets/690667/72d03501-d194-4602-a1e3-e6123dc6e084)

