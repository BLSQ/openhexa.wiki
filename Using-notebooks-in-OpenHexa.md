The notebooks component of OpenHexa is a customized [Jupyter](https://jupyter.org/) deployment.

It works as a standard Jupyter environment, with a few nice additions, such as:

- It comes with a lot of pre-installed libraries
- The shared workspace filesystem is accessible in the Jupyter file browser
- The workspace database credentials and the workspaces connections parameters are automatically exposed as environment variables

# Using the workspace filesystem

When launching the notebooks environment, you can see that the Jupyter filesystem displays two directories:

1. The `tmp` directory
1. The `workspace` directory

You can only write data in these two directories: **it is not possible to create files or directories at the root** of the filesystem.

https://github.com/BLSQ/openhexa/assets/690667/2daf8200-9f03-4eb6-b0e4-6f97eeb97a79

## The workspace directory

The `workspace` directory is the shared workspace filesystem, this is where most of your work should take place. The content of this directory corresponds to what you can see in the **Files** tab of the OpenHexa interface (see the [File management in workspaces](https://github.com/BLSQ/openhexa/wiki/User-manual#file-management-in-workspaces) section in the user manual for more information).

The path of this directory is `/home/hexa/workspace`.

https://github.com/BLSQ/openhexa/assets/690667/88fbe7f2-51df-45f0-b240-31d12e104c98

## The tmp directory

⚠️ The `tmp` directory is not persistent - all of its content will be deleted when your Jupyter server shuts down.

The `tmp` directory, as it name suggests, is for temporary data. You can use it as an ephemeral file system for caching or debugging purposes, or for temporary downloads.

The path of this directory is `/home/hexa/tmp`.

In some rare cases, the shared workspace directory can't be used for some write operations. This can happen when using specific libraries. In those situations, you can use the `tmp` folder for writing, and then copy the required files from the `tmp` directory to the `workspace` directory.

## Code samples

### Python

Here is a basic example showing how to read / write data to the workspace filesystem in Python:

```python
import pandas as pd

# Read data
df = pd.read_csv("/home/hexa/workspace/covid_data.csv")

# Write data
df = pd.DataFrame({"foo": [1, 2, 3], "bar": [4, 5, 6]})
df.to_csv("/home/hexa/workspace/foobar.csv")
```

### R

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

# Using the workspace database

As the workspace database is a standard [PostgreSQL](https://www.postgresql.org/) database, you can use any library that supports PostgreSQL to use it in a notebook.

Your notebook server is launched with a series of environment variables that you can use to build a connection:

- `WORKSPACE_DATABASE_DB_NAME`
- `WORKSPACE_DATABASE_USERNAME`
- `WORKSPACE_DATABASE_PASSWORD`
- `WORKSPACE_DATABASE_PORT`
- `WORKSPACE_DATABASE_HOST`
- `WORKSPACE_DATABASE_URL` (in the `postgresql://username:password@host:port/db_name` format)

https://github.com/BLSQ/openhexa/assets/690667/10c3bf2c-5635-4c5f-a127-873174b4dfbb

## Python example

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

## R Example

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

TBC