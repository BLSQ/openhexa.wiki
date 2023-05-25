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

## The tmp directory

⚠️ The `tmp` directory is not persistent - all of its content will be deleted when your Jupyter server shuts down.

The `tmp` directory, as it name suggests, is for temporary data. You can use it as an ephemeral file system for caching or debugging purposes, or for temporary downloads. 

In some rare cases, the shared workspace directory can't be used for some write operations. This can happen when using specific libraries. In those situations, you can use the `tmp` folder for writing, and then copy the required files from the `tmp` directory to the `workspace` directory.

# Using the workspace database

As the workspace database is a standard [PostgreSQL](https://www.postgresql.org/) database, you can use any library that supports PostgreSQL to use it in a notebook.

Your notebook server is launched with a series of environment variables that you can use to build a connection:

- `WORKSPACE_DATABASE_DB_NAME`
- `WORKSPACE_DATABASE_USERNAME`
- `WORKSPACE_DATABASE_PASSWORD`
- `WORKSPACE_DATABASE_PORT`
- `WORKSPACE_DATABASE_HOST`
- `WORKSPACE_DATABASE_URL` (in the `postgresql://username:password@host:port/db_name` format)

# Using connections

TBC