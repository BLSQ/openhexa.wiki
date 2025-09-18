This guide will walk you through the main features of the OpenHEXA data integration platform.

It mostly covers the basic concepts as well as the user interface.

If you are a data scientist / analyst / engineer planning to deploy code on the OpenHEXA platform, you might be interested in the following guides:

- [Using notebooks in OpenHEXA](https://github.com/BLSQ/openhexa/wiki/Using-notebooks-in-OpenHEXA)
- [Writing OpenHEXA pipelines](https://github.com/BLSQ/openhexa/wiki/Writing-OpenHEXA-pipelines)
- [Using the OpenHEXA SDK](https://github.com/BLSQ/openhexa/wiki/Using-the-OpenHEXA-SDK)
- [Using the OpenHEXA Toolbox](https://github.com/BLSQ/openhexa/wiki/Using-the-OpenHEXA-Toolbox)

# About workspaces

OpenHEXA workspaces are simply a way to group code, data and users. You can think of workspaces as projects or teams depending on your use case.

In OpenHEXA, everything happens within a workspace.

## Switching between workspaces

If you have received access to several workspaces, you can change the active workspace by using the contextual menu on the top-left of the screen.

https://github.com/BLSQ/openhexa/assets/690667/5d291af1-d783-4791-8eb2-a691ee5730f3

## Editing the workspace homepage

The workspace can be used to explain the workspace purpose, to document the data and processes of the workspace, or to add useful links to external resources. 

If you have the **editor** role within the workspace, you can change the homepage content simply by clicking on the "Edit" button. You will have to use [Markdown](https://www.markdownguide.org/) for the formatting of the content itself.

https://github.com/BLSQ/openhexa/assets/690667/138ec0c8-2009-4fc5-9652-5b5a27d1e5cc

# File management in workspaces

Every workspace comes with a shared filesystem. This filesystem allows you to store and retrieve any kind of file.

Depending on your privileges within the workspace, you will be able to:

- Browse and download files
- Upload files
- Create directories
- Delete files and directories

https://github.com/BLSQ/openhexa/assets/690667/cb3ca43d-e699-4b37-87dc-95ffaa9fe3a3

The workspace filesystem can be used in [OpenHEXA notebooks](https://github.com/BLSQ/openhexa/wiki/Using-notebooks-in-OpenHEXA#using-the-workspace-filesystem) and in [OpenHEXA data pipelines](https://github.com/BLSQ/openhexa/wiki/Writing-OpenHEXA-pipelines#reading-and-writing-files).

# Using the workspaces database

Every workspace is associated with a dedicated PostgreSQL relational database. This database can be used to store structured (relational) data for your workspace. It can be easily accessed from external visualization solutions such as Tableau or PowerBI.

Depending on your privileges, you will be able to:

- Browse the database tables
- View the database connection parameters
- Preview the data in each table and view basic column information

https://github.com/BLSQ/openhexa/assets/690667/1e4948cd-5657-4db8-aaef-2199090c6072

The workspace database can be used in [OpenHEXA notebooks](https://github.com/BLSQ/openhexa/wiki/Using-notebooks-in-OpenHEXA#using-the-workspace-database) and in [OpenHEXA data pipelines](https://github.com/BLSQ/openhexa/wiki/Writing-OpenHEXA-pipelines#using-the-workspace-database).

You can also use your OpenHEXA workspace database as a data source in data visualization / BI tools, such as Tableau or PowerBI: simply copy-paste the connection parameters displayed on the database page into your tool of choice.

# Adding and managing connections

Connections are the external data sources that you want to use within a workspace. They serve two purposes in OpenHEXA:

1. They allow you to safely **store credentials** for external data systems, so that they can be reused in notebooks or in data pipelines
1. They can be used to **document** which data sources are used within a workspace, and how they are used

https://github.com/BLSQ/openhexa/assets/690667/8fc42f72-e940-4031-95a2-b88fda518383

Connections can be used in [OpenHEXA notebooks](https://github.com/BLSQ/openhexa/wiki/Using-notebooks-in-OpenHEXA#using-connections) and in [OpenHEXA data pipelines](https://github.com/BLSQ/openhexa/wiki/Writing-OpenHEXA-pipelines#using-connections).

OpenHEXA supports the following connection types:

- PosgtreSQL
- DHIS2
- S3 (Amazon Web Services)
- GCS (Google Cloud platform)
- Custom

## Using built-in connection types

Using the build-in connection types (PostgreSQL, DHIS2, S3 or GCS) is straightforward: you just need to fill the connection creation form.

These built-in connection types have two fields in common:

- **Connection name**: this is what OpenHEXA will display in the connections screen, you can choose any name you want
- **Description**: optional, you may use it to document the purpose of the data source within the workspace

A unique identifier will be added to the connection based on the connection's name.

## Using custom connections

Custom connections can be useful to store credentials for systems for which OpenHEXA has no built-in support.

Like the built-in fields, custom connections have a name and an optional description. Apart from these standard fields, you may add any number of field to your custom connection, and flag them as secret if they are sensitive (passwords, API tokens, ...).

# Using notebooks

The OpenHEXA notebooks component is built on top of the [Jupyter](https://jupyter.org/) stack.

Please refer to the [wiki entry dedicated to OpenHEXA notebooks](https://github.com/BLSQ/openhexa/wiki/Using-notebooks-in-OpenHEXA) for more information.

https://github.com/BLSQ/openhexa/assets/690667/302fd09c-f763-42e7-a564-38133df2d25e

# Using pipelines

OpenHEXA pipelines can be considered as small data applications. They can be used for a wide variety of scenarios, such as:

- Data processing / ETL (Extract, Transform, Load) operations
- Automatic generation of PDF or Microsoft word reports based on data hosted in OpenHEXA
- Connecting of different data systems (fetch data from a system, transform it and push it to another system)

OpenHEXA pipelines are written as Python programs. This wiki has a [dedicated guide](https://github.com/BLSQ/openhexa/wiki/Writing-OpenHEXA-pipelines) related to pipelines development.

## Launching and monitoring pipelines

Once a data engineer or data scientist has deployed a pipeline in a workspace, all workspace members will be able to launch it.

To run a pipeline, simply chose a pipeline within the workspace and click on the "Run" call-to-action. You can then enter the pipeline parameters, and optionally chose to receive a notification whenever the pipeline has finished running (meaning that it has either completed successfully or failed).

While the pipeline is running, you will be able to monitor its status and read the messages sent by the pipeline to the OpenHEXA. Those messages are meant to provide feedback on what is happening in the pipeline ; it is the responsibility of the pipeline developer to implement them.

If the pipeline produces outputs (such as files or entries in workspace database), you will be able to access them once the pipeline has run successfully.

Users also have the possibility to inspect the results of the previous pipeline runs.

https://github.com/BLSQ/openhexa/assets/690667/837cce75-0a56-4d13-8d7c-441bfd26cf59

## Scheduling pipelines

In addition to being run manually, pipelines can also be scheduled to run automatically.

You can specify a schedule for a pipeline by accessing its detail page and editing the "Scheduling" section.

You need to enter the schedule as a [cron](https://en.wikipedia.org/wiki/Cron) expression. If you are unsure about the syntax to use, https://crontab.guru/ might help - otherwise you may want to contact a data engineer or a software developer in your team for assistance.

You also have the possibility to chose which workspace members (including yourself) should be notified after each scheduled run.

https://github.com/BLSQ/openhexa/assets/690667/d00102af-9bae-4db4-9be9-8d43396656ba

As you cannot provide parameters when scheduling a pipeline, you will only be able to schedule a pipeline if it has no parameter or if all its parameters are optional (see the [relevant documentation](https://github.com/BLSQ/openhexa/wiki/Writing-OpenHEXA-pipelines#scheduling-and-parameters) in the pipelines writing guide).

## Pipeline timeouts

All pipelines will time out after a specific duration, which means that long-running workflows might be interrupted. The exact duration depends on the configuration of your OpenHEXA instance. The standard configuration sets the timeout at **4 hours**, and allows pipeline authors to [change this value](https://github.com/BLSQ/openhexa/wiki/Writing-OpenHEXA-pipelines#pipeline-timeouts) up to a maximum of **12 hours**.

# Datasets

Datasets can be used to share or highlight data in your workspace. They can be useful to:

- Upload input data that can already be considered as consolidated / validated
- Highlight valuable data built in your workspace
- Share data from one workspace to another workspace

Datasets are versioned and thus allow your to track changes in your data over time.

You can create a dataset using the web interface (see below) or using the [OpenHEXA SDK](https://github.com/BLSQ/openhexa/wiki/Using-the-OpenHEXA-SDK#working-with-datasets).

https://github.com/BLSQ/openhexa/assets/690667/f944b8ec-4ae1-47ca-949b-ae574e0d775a

Datasets can easily be shared with other workspaces:

https://github.com/BLSQ/openhexa/assets/690667/464a8907-3902-4293-8cc9-c369ef9d6e0a

# Workspace settings

As of now, the workspace settings section allows users to :
- Manage custom docker image
- Create and manage custom properties
- Invite and manager users
- Regenerate the workspace database password

This sections is limited to users with admin privileges within the workspace.

## General settings
In the general settings tab you can set some workspace proeprties
### Custom docker image
You can set custom docker image that will be used to run pipelines and jupyer notebook. This is useful for exmaple when you are using R specific code you could use for example one of provided OpenHexa images `blsq/openhexa-blsq-r-environement:latest`.

For detailed information on how to create and customize your own Docker images for OpenHEXA workspaces, including examples and step-by-step instructions, see the [Custom Workspace Images repository](https://github.com/BLSQ/custom-workspace-images).
### Workspace configuration
![Workspace Settings](https://github.com/user-attachments/assets/142f36a0-3b68-4987-b916-80e3276d2202)
You can set workspace configuration properties that you can reuse later on in pipelines or in jupyter-notebook using 

[OpenHEXA SDK](https://github.com/BLSQ/openhexa/wiki/Using-the-OpenHEXA-SDK)

## Inviting and managing users

Inviting users is a straightforward process: click on "Invite Member", enter the invitee email address and chose its privilege level within the workspace (see below for more details about workspace privileges).

As long as you are a workspace admin, you can also easily change the privilege level of another member, or remove a member from the workspace.

## Roles and permissions

The actions that a user can take within a workspace is determined by their role. 

The following table summarizes the permissions for each role:

| Features                     | Viewers | Editors | Admins |
|------------------------------|---------|---------|--------|
| Read & download files        | ✅       | ✅       | ✅      |
| Write files                  | ❌       | ✅       | ✅      |
| View database content        | ✅       | ✅       | ✅      |
| View database credentials    | ❌       | ✅       | ✅      |
| Write to database            | ❌       | ✅       | ✅      |
| Regenerate database password | ❌       | ❌       | ✅      |
| Read & download datasets     | ✅       | ✅       | ✅      |
| Write datasets               | ❌       | ✅       | ✅      |
| Use connections              | ❌       | ✅       | ✅      |
| Manage connections           | ❌       | ❌       | ✅      |
| Launch pipelines             | ✅       | ✅       | ✅      |
| Create pipelines             | ❌       | ✅       | ✅      |
| Use notebooks                | ❌       | ✅       | ✅      |
| Update workspace description | ❌       | ✅       | ✅      |
| Manage & invite users        | ❌       | ❌       | ✅      |

## Regenerating the workspace database password

When a workspace is created, a database is automatically provisioned, along with a username and a password.

If the password is compromised somehow, you can invalidate it and create a new one in the settings section.

https://github.com/BLSQ/openhexa/assets/690667/edfe5d32-ebc3-4fbf-9bc9-986801db22a0




