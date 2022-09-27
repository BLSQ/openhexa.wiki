# OpenHexa user manual

## First steps

Once you or someone in your organization has gone through the [installation process](https://github.com/BLSQ/openhexa/wiki/Installation-instructions), you need to complete a few simple steps before being able to use OpenHexa:

1. Create a team
1. Invite a few users
1. Add your first data sources

Let's go through the process.

### Creating a team

First, log-in as the root user created during the installation process.

Then, log in to OpenHexa, and using the user dropdown menu, go to the Admin section.

<img width="600" alt="go_to_admin" src="https://user-images.githubusercontent.com/690667/192486908-08c32cdf-6f4c-4b45-ba1f-50232e8b0734.png">

You can then go to the `User management > Teams` section and add a new team :

<img width="600" alt="create_team" src="https://user-images.githubusercontent.com/690667/192489032-f8e634d9-51dd-4391-a148-89fbe53a8402.png">

You only need to provide a name for now, you will assign users to the team later on.

### Inviting users

Now that your team is created, you can invite users. Simply go to the `User management > Users` section in the admin panel and add a user :

<img width="600" alt="Screenshot 2022-09-27 at 13 04 44" src="https://user-images.githubusercontent.com/690667/192509365-90d37c52-426c-4f36-91be-bbc40799ea9e.png">

At this step, unless you really need to chose the password yourself, you should skip the password form: when you submit the user creation form, the system will send an invitation email to the user containing a link that will allow her to chose her own password.

### Adding a first datasource

Now that we have a team and a few users, let's add a datasource. We'll use the DHIS2 connector as an example, the process is almost identical for other datasources. We'll use the official [DHIS2 demo instance](https://play.dhis2.org/).

The process is as follows:

First, go to `DHIS2 connector > DHIS2 API Credentials` in the admin panel and click on `Add DHIS2 API Credentials`.

<img width="600" alt="Screenshot 2022-09-27 at 14 16 00" src="https://user-images.githubusercontent.com/690667/192524122-d15c2754-f0e2-4a47-892c-97aefd40866d.png">

After saving the credentials, go to `DHIS2 connector > DHIS2 Instances` and click on `Add DHIS2 instance`.

<img width="600" alt="Screenshot 2022-09-27 at 14 21 06" src="https://user-images.githubusercontent.com/690667/192525063-257b2fc7-69c0-4bdb-8fe0-494939fd6fa7.png">

You just need to select the API credentials created above, provide the API URL and a name for the instance. Save the form and you are done : you have added your first datasources in OpenHexa.

You may want to add other data sources at this point, for example an AWS S3 bucket - the process is almost the same as for a DHIS2 instance, except for the credentials part.

## Using the catalog

TBC

## Using notebooks

TBC

## Using data pipelines

TBC