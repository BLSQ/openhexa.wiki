The notebooks component of OpenHexa is a customized [Jupyter](https://jupyter.org/) deployment.

Jupyter is a flexible integrated development environment built around notebooks – documents that combine code, documentation, data and rich visualizations. It provides a fast interactive environment for prototyping and explaining code, exploring and visualizing data, and sharing ideas with others. For more information about the Jupyter stack, please refer to the [official Jupyter documentation](https://docs.jupyter.org/en/latest/).

You can use notebooks in OpenHexa for a variety of purposes, such as :

- Explore and perform a preliminary analysis of a dataset
- Explain and illustrate an algorithm or a data model in a [literate programming](https://en.wikipedia.org/wiki/Literate_programming) fashion
- Prototype a visualization dashboard

There are a few scenarios where you might consider using [OpenHexa data pipelines](https://github.com/BLSQ/openhexa/wiki/User-manual#using-pipelines) instead:

- If you want to allow non-technical users to launch a data processing workflows using a web interface
- If you want to schedule a data workflow to run at specific points in time
- When you need standard software development practices such as version control or unit tests

The OpenHexa notebooks component works as a standard Jupyter environment, with a few nice additions, such as:

- It comes with a lot of pre-installed libraries
- The shared workspace filesystem is accessible in the Jupyter file browser
- The workspace database credentials and the workspaces connections parameters are automatically exposed as environment variables

# Using the workspace filesystem

When launching the notebooks environment, you can see that the Jupyter filesystem displays two directories:

1. The `tmp` directory
1. The `workspace` directory

You can only write data in these two directories: **it is not possible to create files or directories at the root** of the filesystem.

https://github.com/BLSQ/openhexa/assets/690667/8f279c1f-c371-490f-a04f-84a97b028859

## The workspace directory

The `workspace` directory is the shared workspace filesystem, this is where most of your work should take place. The content of this directory corresponds to what you can see in the **Files** tab of the OpenHexa interface (see the [File management in workspaces](https://github.com/BLSQ/openhexa/wiki/User-manual#file-management-in-workspaces) section in the user manual for more information).

The path of this directory is `/home/hexa/workspace`.

https://github.com/BLSQ/openhexa/assets/690667/49e53c15-c251-4283-9450-94ae9bdff9b6

## The tmp directory

⚠️ The `tmp` directory is not persistent - all of its content will be deleted when your Jupyter server shuts down.

The `tmp` directory, as it name suggests, is for temporary data. You can use it as an ephemeral file system for caching or debugging purposes, or for temporary downloads.

The path of this directory is `/home/hexa/tmp`.

In some rare cases, the shared workspace directory can't be used for some write operations. This can happen when using specific libraries. In those situations, you can use the `tmp` folder for writing, and then copy the required files from the `tmp` directory to the `workspace` directory.

## Code samples

Here is a basic example showing how to read / write data to the workspace filesystem in Python:

```python
import pandas as pd

# Read data
df = pd.read_csv("/home/hexa/workspace/covid_data.csv")

# Write data
df = pd.DataFrame({"foo": [1, 2, 3], "bar": [4, 5, 6]})
df.to_csv("/home/hexa/workspace/foobar.csv")
```

The equivalent R example:

```r
# Read data
df <- read.csv("/home/hexa/workspace/covid_data.csv")

# Write data
x          <- 1:10
y          <- letters[1:10]
some_data <- tibble::tibble(x, y)
write.csv(some_data, "foobar.csv")
```

## Implementation and performance considerations

Behind the scenes, the workspace filesystem uses an object storage system (usually [Google Cloud Storage](https://cloud.google.com/storage) buckets) mounted with a [FUSE](https://en.wikipedia.org/wiki/Filesystem_in_Userspace) interface. In most cases, you don't need to worry about this implementation detail. However, while the read and write performance of such a setup is usually satisfactory, you might encounter performance issues when performing a large number of small write or read operations.

One example of such a scenario is opening a file and performing a large number of writes in append mode. If you notice a siginificant execution slowdown while attempting to do this, you might want to consider alternatives:

- Building the file content in-memory and writing it in a single pass
- Using the `tmp` directory for the append writes, and copying the file to the `workspace` directory afterwards

# Using the workspace database

As the workspace database is a standard [PostgreSQL](https://www.postgresql.org/) database, you can use any library that supports PostgreSQL to use it in a notebook.

Your notebook server is launched with a series of environment variables that you can use to build a connection:

- `WORKSPACE_DATABASE_DB_NAME`
- `WORKSPACE_DATABASE_USERNAME`
- `WORKSPACE_DATABASE_PASSWORD`
- `WORKSPACE_DATABASE_PORT`
- `WORKSPACE_DATABASE_HOST`
- `WORKSPACE_DATABASE_URL` (in the `postgresql://username:password@host:port/db_name` format)

https://github.com/BLSQ/openhexa/assets/690667/6bb41ef3-7a04-4d52-8549-ff3548c7a84f

## Code samples

Here is a minimal Python example (with [SQLAlchemy](https://www.sqlalchemy.org/)) to get you started:

```python
import os
import pandas as pd
from sqlalchemy import create_engine

# Create a SQLAlchemy engine
engine = create_engine(os.environ["WORKSPACE_DATABASE_URL"])

# Read data
pd.read_sql("SELECT * FROM covid_data", con=engine)

# Write data
df = pd.DataFrame({"foo": [1, 2, 3], "bar": [4, 5, 6]})
df.to_sql("a_new_table", con=engine, if_exists="replace", index_label="id")
pd.read_sql("SELECT * FROM a_new_table", con=engine)
```

A similar example using R and [DBI](https://dbi.r-dbi.org/):

```r
# Initial connection
library(DBI)
con <- dbConnect(
    RPostgres::Postgres(),
    dbname = Sys.getenv("WORKSPACE_DATABASE_DB_NAME"),
    host = Sys.getenv("WORKSPACE_DATABASE_HOST"),
    port = Sys.getenv("WORKSPACE_DATABASE_PORT"),
    user = Sys.getenv("WORKSPACE_DATABASE_USERNAME"),
    password = Sys.getenv("WORKSPACE_DATABASE_PASSWORD")
)

# Write data
x          <- 1:10
y          <- letters[1:10]
some_data <- tibble::tibble(x, y)
dbWriteTable(con, "another_table", some_data, overwrite=TRUE)
df <- dbReadTable(con, "another_table")
```

# Using connections

Once you have added a new [connection](https://github.com/BLSQ/openhexa/wiki/User-manual#adding-and-managing-connections), you ill be able to access its parameters in your Jupyter environment through environment variables.

⚠️ Connection environment variables are only injected when your Jupyter server starts. If your Jupyter server is already running, you will have to [restart it](https://github.com/BLSQ/openhexa/wiki/Using-notebooks-in-OpenHexa#restarting-your-jupyter-server) to be able to access the environment new variables.

https://github.com/BLSQ/openhexa/assets/690667/eb9aea39-3476-406b-a927-87a15bde504a

## Code samples

Here is how you can access connection parameters using Python:

```python
import os

# the environment variable name can be copy-pasted from the connection detail page
print(os.environ["DHIS2_SIERRA_LEONE_URL"])
```

A similar example using R:

```r
# the environment variable name can be copy-pasted from the connection detail page
print(Sys.getenv("DHIS2_SIERRA_LEONE_URL"))
```

# Restarting your Jupyter server

There are a few situations where you might want to restart your Jupyter server. Here are a couple of example:

- You have added a new [connection](https://github.com/BLSQ/openhexa/wiki/User-manual#adding-and-managing-connections) and you want to use the new environment variables corresponding to the connection parameters (environment variables are injected when your Jupyter server starts)
- Your server is completely stuck and restarting it is your last option

Unfortunately, restarting your Jupyter server is not really straightforward at the moment. This will be improved in the future. 

For now, you will have to:

1. Open the Jupyterhub control panel (`File > Hub Control Panel`, will open in a new window or tab)
1. Find you server in the list of running servers (each server in the list correspond to a workspace ; the server you are looking for is in the "running" state and its name should match the URL in your browser address bar)
1. Click on `stop`
1. Close the Hub Control panel tab, go back to the OpenHexa notebooks screen and reload the page

https://github.com/BLSQ/openhexa/assets/690667/18a6adfe-f44f-4bac-a71f-9127657a19d6

# Tips and tricks

This section contains a few recipes that you might find useful.

## Using the Python s3fs library to interact with a S3 bucket

If you need to browse, download or upload data in an Amazon S3 bucket, the first step is to add a AWS S3 [connection](https://github.com/BLSQ/openhexa/wiki/User-manual#adding-and-managing-connections).

Once you have added the connection, you will be able to interact with the bucket in a Jupyter notebook.

While your OpenHexa Jupyter environment comes with [boto3](https://github.com/boto/boto3) pre-installed, for most operations, using [s3fs](https://github.com/fsspec/s3fs) will be easier (`s3fs` is also pre-installed in your environment).

Here is a basic example showing how to use `s3fs` in an OpenHexa notebook:

```python
import os
import s3fs

# The environment variable names can be copy-pasted from the connection detail page
fs = s3fs.S3FileSystem(key=os.environ["BUCKET_CONNECTION_ACCESS_KEY_ID"], secret=os.environ["BUCKET_CONNECTION_ACCESS_KEY_SECRET"])
bucket_name = os.environ["BUCKET_CONNECTION_BUCKET_NAME"]

# List the files in a directory within the bucket
fs.ls(f"{bucket_name}/data/climate")

# Download all the files from the bucket directory in the workspace filesystem
fs.get(f"{bucket_name}/data/climate", "/home/hexa/workspace/climate_data", recursive=True)
```

## Using the Python gcsfs library to interact with a Google Cloud Storage bucket

If you need to browse, download or upload data in an Google Cloud Storage bucket, the first step is to add a GCS [connection](https://github.com/BLSQ/openhexa/wiki/User-manual#adding-and-managing-connections).

Once you have added the connection, you will be able to interact with the bucket in a Jupyter notebook.

The easiest way to interact with GCS is to use [gcsfs](https://github.com/fsspec/gcsfs) (`gcsfs` is pre-installed in your environment).

Here is a basic example showing how to use `gcsfs` in an OpenHexa notebook:

```python
import gcsfs
import os
import json

# The environment variable names can be copy-pasted from the connection detail page
gcsfs_service_account_key = json.loads(os.environ["BUCKET_CONNECTION_SERVICE_ACCOUNT_KEY"])
fs = gcsfs.GCSFileSystem(token=gcsfs_service_account_key)
bucket_name = os.environ["BUCKET_CONNECTION_BUCKET_NAME"]

# List the files in a directory within the bucket
fs.ls(f"{bucket_name}/data/population")

# Download all the files from the bucket directory in the workspace filesystem
fs.get(f"{bucket_name}/data/population", "/home/hexa/workspace/population_data", recursive=True)
```