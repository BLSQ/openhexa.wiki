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


# Using the OpenHEXA Client

The OpenHEXA SDK provides a client interface that allows you to programmatically interact with the OpenHEXA platform to manage workspaces, pipelines, datasets, and other resources.

You benefit from a large number of typed methods, easing discoverability and integrations : 

![Screenshot 2025-06-27 at 17 00 07](https://github.com/user-attachments/assets/cd2e530e-ba4f-46d5-aa4f-695ae52eb92c)


## Basic Usage

```python
  from openhexa.sdk.client import openhexa

  # The client is automatically configured using environment variables
  # HEXA_SERVER_URL and HEXA_TOKEN (set in notebooks/pipelines)

  # List all workspaces with typed response
  workspaces_response = openhexa.workspaces()
  print(f"Total workspaces: {workspaces_response.total_count}")

  for workspace in workspaces_response.items:
      print(f"Workspace: {workspace.name} ({workspace.slug})")
      print(f"  Description: {workspace.description}")
      print(f"  Created: {workspace.created_at}")

  # Get a specific workspace and navigate its details
  workspace = openhexa.workspace(slug="my-workspace")
  if workspace:
      print(f"Workspace: {workspace.name}")
      print(f"Members count: {len(workspace.members) if workspace.members else 0}")

      # Access workspace members if available
      if workspace.members:
          for member in workspace.members:
              print(f"  Member: {member.user.display_name} - Role: {member.role}")
```

## Managing Pipelines
```python
  from openhexa.sdk.client import openhexa

  # List pipelines in a workspace with pagination
  pipelines_response = openhexa.pipelines(workspace_slug="my-workspace", page=1, per_page=10)
  print(f"Total pipelines: {pipelines_response.total_count}")
  print(f"Pages: {pipelines_response.total_pages}")

  for pipeline in pipelines_response.items:
      print(f"Pipeline: {pipeline.name} ({pipeline.code})")
      print(f"  Type: {pipeline.type}")

      # Access current version details
      if pipeline.current_version:
          print(f"  Current version: {pipeline.current_version.name}")
          print(f"  Version created: {pipeline.current_version.created_at}")

  # Get a specific pipeline and navigate its details
  pipeline_details = openhexa.pipeline(workspace_slug="my-workspace", code="my-pipeline")
  if pipeline_details:
      print(f"Pipeline: {pipeline_details.name}")

      # Access pipeline permissions
      if pipeline_details.permissions:
          can_run = pipeline_details.permissions.run.is_allowed if pipeline_details.permissions.run else False
          print(f"  Can run: {can_run}")

      # Access pipeline runs if available
      if hasattr(pipeline_details, 'runs') and pipeline_details.runs:
          for run in pipeline_details.runs[:5]:  # Show last 5 runs
              print(f"  Run {run.id}: {run.status} ({run.created_at})")

  # Create a new pipeline and use the response
  create_response = openhexa.create_pipeline({
      "workspace_slug": "my-workspace",
      "name": "My New Pipeline",
      "code": "my-new-pipeline"
  })

  if create_response.success:
      new_pipeline = create_response.pipeline
      print(f"Created pipeline: {new_pipeline.name} (ID: {new_pipeline.id})")

      # You can now use the pipeline ID for subsequent operations
      pipeline_details = openhexa.pipeline(workspace_slug="my-workspace", code=new_pipeline.code)
  else:
      print(f"Failed to create pipeline: {create_response.errors}")

  # Delete a pipeline using the ID from previous calls
  if pipeline_details:
      delete_response = openhexa.delete_pipeline({"id": pipeline_details.id})
      if delete_response.success:
          print("Pipeline deleted successfully")
      else:
          print(f"Failed to delete pipeline: {delete_response.errors}")
```

## Managing Datasets with Typed Responses

```python
  from openhexa.sdk.client import openhexa

  # List datasets with filtering and navigation
  datasets_response = openhexa.datasets(workspace_slug="my-workspace", page=1)
  print(f"Found {datasets_response.total_count} datasets across {datasets_response.total_pages} pages")

  for dataset in datasets_response.items:
      print(f"Dataset: {dataset.name} ({dataset.slug})")
      print(f"  Created: {dataset.created_at}")
      print(f"  Updated: {dataset.updated_at}")

      # Access latest version details
      if dataset.latest_version:
          version = dataset.latest_version
          print(f"  Latest version: {version.name}")
          print(f"  Files count: {len(version.files) if version.files else 0}")

          # List files in the latest version
          if version.files:
              for file in version.files[:3]:  # Show first 3 files
                  print(f"    File: {file.filename} ({file.size} bytes)")

  # Get a specific dataset and work with its versions
  dataset = openhexa.dataset(id="dataset-id")
  if dataset:
      print(f"Dataset: {dataset.name}")

      # Navigate through all versions
      if dataset.versions:
          print(f"Total versions: {len(dataset.versions)}")
          for version in dataset.versions:
              print(f"  Version: {version.name} - Created: {version.created_at}")

              # Use version details for further processing
              if version.files:
                  for file in version.files:
                      # You could download or process each file
                      print(f"    Processing file: {file.filename}")

  # Create a dataset and use the response for subsequent operations
  create_response = openhexa.create_dataset({
      "workspace_slug": "my-workspace",
      "name": "My Dataset",
      "description": "Dataset description"
  })

  if create_response.success:
      new_dataset = create_response.dataset
      print(f"Created dataset: {new_dataset.name} (ID: {new_dataset.id})")

      # Now you can get the full dataset details using the ID
      full_dataset = openhexa.dataset(id=new_dataset.id)
      if full_dataset:
          print(f"Full dataset details loaded: {full_dataset.slug}")

          # Create a new version in the dataset
          # Note: This would typically be done through the workspace helper
          # but shows how you can chain operations using the client responses
```

## Managing Workspaces and Members

```python
  from openhexa.sdk.client import openhexa

  # List workspaces and navigate member details
  workspaces_response = openhexa.workspaces()
  for workspace in workspaces_response.items:
      print(f"Workspace: {workspace.name}")

      # Get detailed workspace info
      detailed_workspace = openhexa.workspace(slug=workspace.slug)
      if detailed_workspace and detailed_workspace.members:
          print(f"  Members ({len(detailed_workspace.members)}):")
          for membership in detailed_workspace.members:
              user = membership.user
              print(f"    {user.display_name} ({user.email}) - {membership.role}")

  # Create workspace and manage members
  create_response = openhexa.create_workspace({
      "name": "My New Workspace",
      "description": "Workspace for data analysis"
  })

  if create_response.success:
      new_workspace = create_response.workspace
      print(f"Created workspace: {new_workspace.name}")

      # Get users to invite
      users_response = openhexa.get_users(query="john")
      if users_response.items:
          user_to_invite = users_response.items[0]

          # Invite the user to the new workspace
          invite_response = openhexa.invite_workspace_member({
              "workspace_slug": new_workspace.slug,
              "user_id": user_to_invite.id,
              "role": "EDITOR"
          })

          if invite_response.success:
              print(f"Invited {user_to_invite.display_name} to workspace")
          else:
              print(f"Failed to invite user: {invite_response.errors}")
```

## Managing Connections with Error Handling
```python
  from openhexa.sdk.client import openhexa

  try:
      # Create a DHIS2 connection
      connection_response = openhexa.create_connection({
          "workspace_slug": "my-workspace",
          "name": "DHIS2 Connection",
          "slug": "dhis2-conn",
          "description": "Connection to DHIS2 instance",
          "fields": [
              {"code": "url", "value": "https://dhis2.example.com"},
              {"code": "username", "value": "admin"},
              {"code": "password", "value": "password123", "secret": True}
          ]
      })

      if connection_response.success:
          connection = connection_response.connection
          print(f"Created connection: {connection.name} (ID: {connection.id})")

          # Use the connection ID for updates
          update_response = openhexa.update_connection({
              "id": connection.id,
              "name": "Updated DHIS2 Connection",
              "fields": [
                  {"code": "url", "value": "https://new-dhis2.example.com"}
              ]
          })

          if update_response.success:
              updated_connection = update_response.connection
              print(f"Updated connection: {updated_connection.name}")
          else:
              print(f"Update failed: {update_response.errors}")

      else:
          print(f"Failed to create connection: {connection_response.errors}")

  except Exception as e:
      print(f"Error managing connection: {e}")

```
  
## Error Handling and Response Types

  The client methods return typed responses that include success indicators and error details:

```python

  from openhexa.sdk.client import openhexa

  # All mutation operations return responses with success/error patterns
  def handle_pipeline_creation(workspace_slug: str, pipeline_name: str):
      response = openhexa.create_pipeline({
          "workspace_slug": workspace_slug,
          "name": pipeline_name,
          "code": pipeline_name.lower().replace(" ", "-")
      })

      if response.success:
          pipeline = response.pipeline
          print(f"✓ Created pipeline: {pipeline.name}")
          return pipeline.id
      else:
          print(f"✗ Creation failed:")
          for error in response.errors:
              print(f"  - {error}")
          return None

  # Query operations can return None if resource not found
  def get_pipeline_safely(workspace_slug: str, pipeline_code: str):
      pipeline = openhexa.pipeline(workspace_slug=workspace_slug, code=pipeline_code)

      if pipeline is None:
          print(f"Pipeline '{pipeline_code}' not found in workspace '{workspace_slug}'")
          return None

      print(f"Found pipeline: {pipeline.name}")
      return pipeline

  # List operations always return paginated responses
  def explore_workspace_resources(workspace_slug: str):
      # Get pipelines
      pipelines = openhexa.pipelines(workspace_slug=workspace_slug)
      print(f"Pipelines: {len(pipelines.items)}/{pipelines.total_count}")

      # Get datasets  
      datasets = openhexa.datasets(workspace_slug=workspace_slug)
      print(f"Datasets: {len(datasets.items)}/{datasets.total_count}")

      # You can navigate through pages
      if datasets.total_pages > 1:
          next_page = openhexa.datasets(workspace_slug=workspace_slug, page=2)
          print(f"Next page has {len(next_page.items)} datasets")

  # Example usage
  pipeline_id = handle_pipeline_creation("my-workspace", "Data Processing Pipeline")
  if pipeline_id:
      pipeline = get_pipeline_safely("my-workspace", "data-processing-pipeline")
      if pipeline:
          explore_workspace_resources("my-workspace")
```

## Advanced usage
  If you would like to get other actions/attributes from this library, feel free to ask the OpenHexa team to include them.
  In the mean time, you can execute custom GraphQL queries for advanced use cases not covered by the predefined client methods:

```python
  from openhexa.sdk.client import openhexa

  # Execute a custom GraphQL query to get workspace statistics
  custom_query = """
  query getWorkspaceStats($workspaceSlug: String!) {
      workspace(slug: $workspaceSlug) {
          name
          slug
          pipelineSet {
              totalCount
          }
          datasetSet {
              totalCount
          }
          members {
              totalCount
          }
          connectionSet {
              totalCount
          }
      }
  }
  """

  # Execute the custom query
  result = openhexa.execute(
      query=custom_query,
      variables={"workspaceSlug": "my-workspace"}
  )

  if result:
      workspace_data = result["workspace"]
      print(f"Workspace: {workspace_data['name']}")
      print(f"  Pipelines: {workspace_data['pipelineSet']['totalCount']}")
      print(f"  Datasets: {workspace_data['datasetSet']['totalCount']}")
      print(f"  Members: {workspace_data['members']['totalCount']}")
      print(f"  Connections: {workspace_data['connectionSet']['totalCount']}")

  # Execute a mutation to update multiple resources at once
  bulk_update_mutation = """
  mutation bulkUpdatePipelines($updates: [UpdatePipelineInput!]!) {
      updatePipelines(updates: $updates) {
          success
          errors
          updatedPipelines {
              id
              name
              updatedAt
          }
      }
  }
  """

  # Prepare variables for bulk update
  pipeline_updates = [
      {"id": "pipeline-1", "description": "Updated description 1"},
      {"id": "pipeline-2", "description": "Updated description 2"}
  ]

  # Execute the bulk mutation
  mutation_result = openhexa.execute(
      query=bulk_update_mutation,
      variables={"updates": pipeline_updates}
  )

  if mutation_result and mutation_result["updatePipelines"]["success"]:
      updated_pipelines = mutation_result["updatePipelines"]["updatedPipelines"]
      for pipeline in updated_pipelines:
          print(f"Updated pipeline {pipeline['name']} at {pipeline['updatedAt']}")

  # Query for complex filtering and sorting
  advanced_search_query = """
  query advancedPipelineSearch(
      $workspaceSlug: String!,
      $nameContains: String,
      $createdAfter: DateTime,
      $orderBy: PipelineOrderBy
  ) {
      workspace(slug: $workspaceSlug) {
          pipelineSet(
              name_Icontains: $nameContains,
              createdAt_Gte: $createdAfter,
              orderBy: $orderBy
          ) {
              totalCount
              edges {
                  node {
                      id
                      name
                      code
                      createdAt
                      currentVersion {
                          name
                          createdAt
                          user {
                              displayName
                          }
                      }
                      lastRuns(first: 3) {
                          edges {
                              node {
                                  id
                                  status
                                  createdAt
                                  duration
                              }
                          }
                      }
                  }
              }
          }
      }
  }
  """

  # Execute advanced search
  search_result = openhexa.execute(
      query=advanced_search_query,
      variables={
          "workspaceSlug": "my-workspace",
          "nameContains": "data",
          "createdAfter": "2024-01-01T00:00:00Z",
          "orderBy": "CREATED_AT_DESC"
      }
  )

  if search_result:
      pipelines = search_result["workspace"]["pipelineSet"]
      print(f"Found {pipelines['totalCount']} pipelines matching criteria")

      for edge in pipelines["edges"]:
          pipeline = edge["node"]
          print(f"Pipeline: {pipeline['name']} ({pipeline['code']})")
          print(f"  Created: {pipeline['createdAt']}")

          if pipeline["currentVersion"]:
              version = pipeline["currentVersion"]
              print(f"  Current version: {version['name']} by {version['user']['displayName']}")

          if pipeline["lastRuns"]["edges"]:
              print("  Recent runs:")
              for run_edge in pipeline["lastRuns"]["edges"]:
                  run = run_edge["node"]
                  duration = f" ({run['duration']}s)" if run["duration"] else ""
                  print(f"    {run['status']} - {run['createdAt']}{duration}")

  # Create a custom client instance for different server
  from openhexa.sdk.utils import OpenHexaClient

  custom_client = OpenHexaClient(
      token="your-custom-token",
      server_url="https://your-openhexa-instance.com"
  )

  # Use custom GraphQL queries with the custom client
  custom_result = custom_client.execute(
      query="query { workspaces { totalCount } }",
      variables={}
  )

  print(f"Custom instance has {custom_result['workspaces']['totalCount']} workspaces")
```