# Extracting data from an API 
It often happens that one has to extract data from the API of a web application. It can be DHIS2, IASO, ONA (who server), etc. The functioning is always the same with small variations.

## Connecting to an API
You will need this preamble:
``` python
from openhexa.sdk import pipeline, workspace
import requests, json
import pandas as pd
import io
from requests.adapters import HTTPAdapter
from requests.exceptions import ConnectionError

```

Let us assume that the page has limited access (you need credentials to access its content):
* url 
* username
* password

You will save these connection elements (see: [Wiki on connections](https://github.com/BLSQ/openhexa/wiki/User-manual#adding-and-managing-connections)) with a connection's slug name. The following task should be added to the code of your pipeline named "pipeline_x".

``` python
@pipeline_x.task
def get_session(slug_name):
    connection = workspace.custom_connection(slug_name)
    s = requests.Session()
    session_adapter = HTTPAdapter(max_retries=5)
    url = connection.url
    s.mount(url, session_adapter)
    s.auth = (connection.username, connection.password)
    return s
```

This function returns a session that keeps the login information/max_retries (when a request fails, it retries) persistent for each request to any url of that starts with `url`. The API is composed of different _endpoints_. These consist simply in different url suffixes that are added after the url of the web app address (`url`). Let us assume that we want to access to https://www.poliooutbreaks.com/api/orgunits/?source_id=2&orgUnitTypeId=5 which is the endpoint `api/orgunits` with some parameters (after the '?') separated by '&'.

You can use the following function as a task (keeping the header: `@pipeline_x.task` above) or as a function by withdrawing it.
``` python
@pipeline_x.task
def extract_data(slug_name, session, endpoint, parameters):
    connection = workspace.custom_connection(slug_name)
    url = connection.url
    res = pd.DataFrame()
    try: 
        r = session.get(f"{url}/api/{endpoint}", params = parameters, timeout= 60)
        r.raise_for_status()
    except HTTPError as http_err:
        print(f'HTTP error occurred: {http_err}')  # Python 3.6
    except Timeout:
        print('The request timed out')
    except Exception as err:
        print(f'Other error occurred: {err}')  # Python 3.6
    else:
        print('Success!')
        if parameters["format"] == 'json':
            #print(r.json()) to visualize the json structure and use the right key
            res = r.json()["orgUnits"] #this line must be adapted to the json structure of the response. 
            res = pd.DataFrame.from_records(res)
        elif parameters["format"] == 'csv': #this is not always possible, depending on the API configuration
            with io.BytesIO(r.content) as f:
                res = pd.read_csv(f)
    return res
```

A possible call to extract the data from this endpoint (assuming that the connection whose connection slug is 'iaso_polio' gives the url "https://www.poliooutbreaks.com":
``` python
session = get_session("iaso_polio")
endpoint = "orgunits"
parameters = {"source_id":2, "orgUnitTypeId":5, "format":'json'}
res = extract_data("iaso_polio", session, endpoint, parameters)
```


