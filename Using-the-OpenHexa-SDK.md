🚧 This guide is not complete yet, please refer to the [Using notebooks in OpenHexa](https://github.com/BLSQ/openhexa/wiki/Using-notebooks-in-OpenHexa) and [Writing OpenHexa pipelines](https://github.com/BLSQ/openhexa/wiki/Writing-OpenHexa-pipelines) pages for techical guidance

# Working with datasets

You can't create datasets using the SDK for now - you can only create versions and add files to versions.

Assuming that you have created a dataset with the `test-dataset-42b690` slug within your workspace, here is how you can interact with it:

```python
import pandas as pd
from openhexa.sdk.workspaces import workspace
from io import StringIO

dataset = workspace.get_dataset("test-dataset-42b690")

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
version.add_file(f"{workspace.files_path}/cities.csv")

# Add a file on the fly using StringIO
df = pd.DataFrame({"name": ["Jane", "Jim", "Julia"], "age": [19,28,33]})
version.add_file(StringIO(df.to_csv(index=False)), filename="people.csv")
```