OpenHexa data pipelines provide a way to help you automate data processing and modelization operations.

They are written as Python programs, and offer the following capabilities:

- **Local development:** write your pipelines in your favourite IDE on your laptop before deploying them to the cloud
- **IO handling:** interact with your OpenHexa workspace filesystem and database, and connect to external data sources
- **Parallel processing:** define tasks that can be run in parallel
- **Scheduling:** schedule your pipeline to be run automatically at a specific interval

# Quickstart

Here's a super minimal example to get you started. First, create a new directory and a virtual environment:

```shell
mkdir openhexa-pipelines-tutorial
cd openhexa-pipelines-tutorial
virtualenv venv
source venv/bin/activate
```

To write an OpenHexa pipeline, you need to install the [OpenHexa SDK](https://pypi.org/project/openhexa.sdk/):

```shell
pip install openhexa.sdk
```

Now that the SDK is installed withing your virtual environmentYou can now use the `openhexa` CLI utility to create 
a new pipeline:

```shell
openhexa pipelines init "Simple ETL"
```

Great! As you can see in the console output, the OpenHexa CLI has created a new directory, which contains the basic 
structure required for an OpenHexa pipeline. You can now `cd` in the new pipeline directory and run the pipeline:

```shell
cd simple_etl
python pipeline.py
```

Congratulations! You have successfully run your first pipeline locally.

If you inspect the actual pipeline code, you will see that it doesn't do a lot of things, but it is still a perfectly 
valid OpenHexa pipeline.

Let's publish to an actual OpenHexa workspace so that it can run online.

Using the OpenHexa web interface, within a workspace, navigate to the Pipelines tab and click on "Create".

Copy the command displayed in the popup in your terminal:

```shell
openhexa workspaces add <workspace>
```

You will be prompted for an authentication token, you can find it in the popup as well.

After adding the workspace using the CLI, you can now push your pipeline:

```shell
openhexa pipelines push 
```

As it is the first time, the CLI will ask you to confirm the creation operation. After confirmation the console will 
output the link to the pipeline screen in the OpenHexa interface.

You can now open the link and run the pipeline using the OpenHexa web interface.

# Anatomy of an OpenHexa pipeline

Let's have a closer look at the resources created by the `openhexa pipelines init` to get a better understanding of how OpenHexa pipelines are built. Within the `simple_etl` directory:

```shell
ls -la 
```

You can see that the following files/directories have been created:

- `.gitignore`: if you use version control, this default ignore file will make sure that you won't push development files to your repository (mostly the content of the `workspace`folder and the `workspace.yaml` file, see below
- `pipeline.py`: the actual pipeline code
- `workspace`: a directory that you can use to simulate the workspace filesystem that is available online
- `workspace.yaml`: the development workspace configuration file - more on this later

At this point, it is worth mentioning that to have a valid OpenHexa pipeline, you need:

1. A directory for the pipeline (one pipeline by directory)
1. A `pipeline.py` Python script (this script can import other files but the pipeline declaration has to reside in `pipeline.py`