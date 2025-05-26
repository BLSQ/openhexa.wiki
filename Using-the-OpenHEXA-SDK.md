The OpenHEXA Python SDK is a tool that helps you write code for the OpenHEXA platform.

It is particularly useful to write OpenHEXA data pipelines, but can also be used in the OpenHEXA notebooks environment.

# Getting started

The OpenHEXA SDK is installed by default in your OpenHEXA notebooks environment (see [Using notebooks in OpenHEXA](https://github.com/BLSQ/openhexa/wiki/Using-notebooks-in-OpenHEXA) for more information).

If you only want to use it in Jupyter notebooks, you don't have to install anything yourself.

If you want to run OpenHEXA pipelines locally, please refer to the [Writing OpenHEXA pipelines](https://github.com/BLSQ/openhexa/wiki/Writing-OpenHEXA-pipelines) guide for installation instructions.

# Reading and writing files

In your notebook and pipeline environment, two directories are exposed:

1. The `workspace` directory
1. The `tmp` directory

## The workspace directory

The `workspace` directory is the shared workspace filesystem, this is where most of your work should take place. The content of this directory corresponds to what you can see in the **Files** tab of the OpenHEXA interface (see the [File management in workspaces](https://github.com/BLSQ/openhexa/wiki/User-manual#file-management-in-workspaces) section in the user manual for more information).

The workspace filesystem is mounted as a regular filesystem in your notebook and pipeline environments - in other words, there is nothing special to do to work with workspace files (although there are some performance considerations to keep in mind, see below).

The SDK provides a simple property on the `workspace` global object to get the workspace filesystem path: `workspace.files_path`. We recommend that you use this property when writing or reading files, instead of relying on hard-coded paths or relative paths.

Here is a simple example:

```python
from openhexa.sdk import workspace
import pandas as pd

# Read data
df = pd.read_csv(f"{workspace.files_path}/covid_data.csv")

# Write data
df = pd.DataFrame({"foo": [1, 2, 3], "bar": [4, 5, 6]})
df.to_csv(f"{workspace.files_path}/foobar.csv")
```

## The tmp directory

⚠️ The `tmp` directory is not persistent - all of its content will be deleted when your Jupyter server shuts down.

The `tmp` directory, as it name suggests, is for temporary data. You can use it as an ephemeral file system for caching or debugging purposes, or for temporary downloads.

Additionally, in some rare cases, the shared workspace directory can't be used for some write operations. This can happen when using specific libraries. In those situations, you can use the `tmp` folder for writing, and then copy the required files from the `tmp` directory to the `workspace` directory.

You can get the absolute path to the `tmp` directory using the `workspace.tmp_path` property.

## Implementation and performance considerations

Behind the scenes, the workspace filesystem uses an object storage system (usually [Google Cloud Storage](https://cloud.google.com/storage) buckets) mounted with a [FUSE](https://en.wikipedia.org/wiki/Filesystem_in_Userspace) interface. In most cases, you don't need to worry about this implementation detail. However, while the read and write performance of such a setup is usually satisfactory, you might encounter performance issues when performing a large number of small write or read operations.

One example of such a scenario is opening a file and performing a large number of writes in append mode. If you notice a significant execution slowdown while attempting to do this, you might want to consider alternatives:

- Building the file content in-memory and writing it in a single pass
- Using the `tmp` directory for the append writes, and copying the file to the `workspace` directory afterwards

# Using the workspace database

Every workspace comes with a ready-to-use [PostgreSQL](https://www.postgresql.org/) database. You can find general information regarding this database in the [user manual](https://github.com/BLSQ/openhexa/wiki/User-manual#using-the-workspaces-database).

The [PostGIS](https://postgis.net/) geospatial extension is installed on every workspace database.

## Basics

The OpenHEXA SDK doesn't do much for database operations ; it simply allows you to easily get the database credentials, 
that you can then use however you see fit using your favourites libraries.

Reading from or writing to the workspace database can be done using the `workspace` helper:

```python
import pandas as pd
from sqlalchemy import create_engine, Integer, String
from openhexa.sdk import workspace

# Create a SQLAlchemy engine
engine = create_engine(workspace.database_url)

# Read data
pd.read_sql("SELECT * FROM covid_data", con=engine)

# Write data
df = pd.DataFrame({"foo": [1, 2, 3], "bar": ["A", "B", "C"]})
df.to_sql("a_new_table", con=engine, if_exists="replace", index_label="id", chunksize=100, 
          dtype={"foo": Integer(), "bar": String()})
pd.read_sql("SELECT * FROM a_new_table", con=engine)
```

In this example, we use the 
[`pandas.Dataframe.to_sql`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_sql.html) method to write
data to the workspace database. You are of course free to use any other library that can connect to a PostgreSQL 
database.

By default, all rows will be written at once when calling `to_sql()`, which can result in high memory usage.
Hence, we encourage the usage of the `chunksize` argument like in the above example, which allows you to choose the 
number of rows in each batch to be written at a time.

When dealing with a small number of rows, for simple use cases and experimentations, we also encourage you to use the `dtype` argument to explicitly specify the PostgreSQL column types. If you don't, pandas will try to guess the Postgres column types from the pandas dataframe column types, which can lead to unexpected type conversions.

## Managing your data model with columns and indexes

As soon as you are dealing with a significant row count, you should consider defining your data model explicitly and using [Database indexes](https://www.postgresql.org/docs/current/indexes.html). You are free to chose how you want to deal with indexes creation and maintenance. Here is an example using [SQLALchemy metadata](https://docs.sqlalchemy.org/en/20/core/metadata.html):

```python
from sqlalchemy import create_engine, MetaData, Table, Column, Integer, String, Float
from openhexa.sdk import workspace
import pandas as pd

engine = create_engine(workspace.database_url)
metadata_obj = MetaData()

# Define "letter frequency" table and indexes
letter_frequency = Table(
    "letter_frequency",
    metadata_obj,
    Column("letter", String(1), primary_key=True),
    Column("frequency", Integer(), nullable=False, index=True),
    Column("percentage", Float, nullable=False),
)
metadata_obj.create_all(engine)

# Prepare data
df = pd.read_csv(f"{workspace.files_path}/letter_frequency.csv")
df["Letter"] = df["Letter"].str.replace('"', "")
df["Letter"] = df["Letter"].str.strip()
df = df.rename(columns={"Letter": "letter", ' "Frequency"': "frequency", ' "Percentage"': "percentage"})
df = df.set_index("letter")
df

# Save to database
# con.execute("DELETE FROM...")
df.to_sql("letter_frequency", index_label="letter", con=engine, if_exists="append", dtype={"letter": String(1), "frequency": Integer(), "percentage": Float()})
```

# Using connections

The `workspace` helper offers several tools for accessing the different [connections](https://github.com/BLSQ/openhexa/wiki/User-manual#adding-and-managing-connections) available in OpenHEXA.

The following table shows, for each connection type, the associated method name on the `workspace` helper, and the available fields:

|  Type               |  Method name          |   Field(s)                                                         |
| ------------------- | --------------------- | ------------------------------------------------------------------ |
| DHIS2               | dhis2_connection      |  `url` <br> `username` <br> `password`                             |
| PostgreSQL          | postgresql_connection |  `username` <br> `password` <br> `host` <br> `port` <br>`database_name`  |
| Amazon S3 Bucket    | s3_connection         |  `bucket_name` <br> `access_key_id`  <br> `secret_access_key`      |
| Google Cloud Bucket | gcs_connection        |  `bucket_name` <br> `service_account_key`                          |
| Iaso                | iaso_connection       |  `url` <br> `username` <br> `password`                             | 
| Custom              | custom_connection     |  See below                                                         |

You can then use the `workspace` helper to fetch a connection:

```python
from openhexa.sdk import workspace
import requests

dhis2_conn = workspace.dhis2_connection("conn-identifier")  # The identifier can be found in the connection detail screen
response = requests.get(f"{dhis2_conn.url}/api/...")

custom_conn = workspace.custom_connection("another-conn-identifier")

# or you can use the unified API for getting connection helper
iaso_conn = workspace.get_connection("identifier")

# The actual fields will vary depending on the fields you have defined on your custom connection
response = requests.get(f"{custom_conn.server_url}/{custom_conn.api_version}")
```

# Working with datasets

Here is an example of how to use the OpenHEXA SDK to work with a dataset:

```python
import pandas as pd
from openhexa.sdk.workspaces import workspace
from io import StringIO

# Create a new dataset
dataset = workspace.create_dataset("Test dataset", "Description")
print(dataset.slug)
# If the dataset already exists
# dataset = workspace.get_dataset("test-dataset-42b690") 

# Loop over the files within the latest version
for file in dataset.latest_version.files:
    print((file.filename, file.created_at))

# Get a single file
cities = dataset.latest_version.get_file("cities.csv")
cities_df = pd.read_csv(cities.download_url)

# Download the file
with open(f"{workspace.files_path}/cities.csv", "wb") as cities_file:
    cities_file.write(cities.read())

# Loop over the existing versions
for version in dataset.versions:
    print(version.name)

# Create a new version
version = dataset.create_version("v1")

# Add a file by path
version.add_file(f"{workspace.files_path}/cities.csv", filename = "cities.csv")

# Check of file exists 
version.exists("cities.csv")

# Add a file on the fly using StringIO
df = pd.DataFrame({"name": ["Jane", "Jim", "Julia"], "age": [19,28,33]})
version.add_file(StringIO(df.to_csv(index=False)), filename="people.csv")
```

Datasets can also be provided as parameters to a pipeline, and can be used to store the output of a pipeline. For more information, see the [Writing OpenHEXA pipelines](https://github.com/blsq/openhexa/wiki/Writing-OpenHEXA-pipelines) guide.