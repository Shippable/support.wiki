# Shippable Server 5.1.5 Release Notes
## Release Date
9:15pm PST, Friday, Jan 27, 2017

## Summary

All features and fixes in the [5.1.4](https://github.com/Shippable/pm/wiki/5-1-4) and [5.1.5](https://github.com/Shippable/pm/wiki/5-1-5) deployments are included in the Server 5.1.5 release. Server specific features, fixes and known issues are listed.

- [Features](#features)
     - Additions to the installer
     - New swarm nodes can be added without resetting existing install

- [Fixes](#fixes)
     - Logged in Bitbucket Server user runs into infinite login redirection loop
     - Removing a `masterIntegration` from the `state.json` file does not remove the corresponding service

- [Upgrading to Server 5.1.5](#upgrading-to-server-515)
     - Pre-installation
     - During installation
     - Post installation

## Features

- **Additions to the installer**: The following features have been added to the installer:
     - New core service called `logup`: This new service will upload logs of completed jobs to S3. **NOTE: This service is disabled by default, for this release**. This includes the following changes in `usr/state.json`:
          - `steps.provision` added to `.systemSettings.rootQueueList`. This creates a queue for the newly added `Provision` job type
          - `core.logup` added to `.systemSettings.rootQueueList`
          - A `systemIntegration` of `masterType` `cloudproviders` and `masterName` `AWS` added
          - A new field called `rootS3Bucket` in `.systemSettings` is added. The value is the name of the bucket where logs will be stored. If the bucket isn't already created, it will be created.
     - New fields added to **`systemConfig`** objects: in the `state.json` file, in `systemSettings` section:
          - `wwwPort`, `redisUrl`, `awsAccountId`, `jobConsoleBatchSize`, `jobConsoleBufferTimeInterval`, `defaultCronLoopHours`, `apiRetryInterval`, `vortexUrl`, `truck`, `hubspotTimeLimit`, `hubspotListId` and `hubspotShouldSimulate`.
          - In which, `"jobConsoleBatchSize": 10, "jobConsoleBufferTimeInterval": 3000,`.
          - `wwwPort`, `redisUrl`,`jobConsoleBatchSize`, `jobConsoleBufferTimeInterval`, `defaultCronLoopHours`, `apiRetryInterval`, `vortexUrl`, `truck` are not null fields. Where as `awsAccountId`, `hubspotTimeLimit`, `hubspotListId` and `hubspotShouldSimulate` are nullable fields.
          - Value of `awsAccountId` should be taken from existing envs of www: `AWS_ACCOUNT_ID`.
          - Value of `defaultCronLoopHours` should be taken from existing envs of cron: `DEFAULT_CRON_LOOP_HOURS`.
     - Kubernetes Integration: Added data for enabling kubernetes integration. This needs the following changes in `state.json` to work:
          - add the following object in `masterIntegrations` array.  `{ "type": "deploy", "name": "KUBERNETES" }`
     - `systemSettings` now includes `ircBotNick` for IRC notification: This can be used to enable IRC notification
     - Pulls new image versions, verifies settings before stopping services for an upgrade
     - Stops all stateless services before upgrading: This ensures the services will always have the latest ENVs.
     - Added `state.json` validation before and after each section
     - Skips image download if already pulled

- **New swarm nodes can be added without resetting existing install**: Steps to add a new swarm node:
     - Update `usr/machines.json` file to add a new entry in the array.

          ```
          {
            "group": "services",
            "ip" : "<ip of machine>",
            "name": "<name of machine>", //should not be the same as any existing machine
            "login": "root",
            "dataMount": "/usr",
            "cores": 2,
            "memory": 4096,
            "arch": "x86"
          }
          ```

     - Run installer `./base.sh --release <version>`
     - Installer will ask user to run a command on the new machine
     - Run that command and type `Y` in the installer prompt
     - Installer will add the new machine as a `ms` (MicroService) host and install Docker on it without re-initializing the existing cluster

## Fixes

- **Logged in Bitbucket Server user runs into infinite login redirection loop**: A bug in the URL redirection caused this loop. The fix resolves this issue
- **Removing a `masterIntegration` from the `state.json` file does not remove the corresponding service**: This fix ensures removing any service from the `state.json` will remove the corresponding service


## Upgrading to Server 5.1.5
To upgrade Shippable Server, follow the instructions below. All steps in the upgrade happen on the Swarm Master machine except when noted otherwise.

- **Pre-installation**:

     - [ ] Backup the [`usr/state.json` file](http://docs.shippable.com/server/backup-restore-procedures/#backup-installer) and the [Postgres database](http://docs.shippable.com/server/backup-restore-procedures/#backup-Postgres) (on the core machine)
     - [ ] Pull the latest code by running the following:
          - `git fetch`
          - `git tag`
          - `git checkout v5.1.5`
     - [ ] Add new changes to the installer
          - [ ] Copy the entire entry of `rootQueueList` from the `state.json.example` file to the `state.json` file
          - [ ] Search for `systemIntegration` array in `state.json.example` file and copy the following:

          ```
          {
            "name": "AWS",
            "masterName": "AWS",
            "masterType": "cloudproviders",
            "formJSONValues": [
             {
               "label": "accessKey",
               "value": "xxxx"
             },
             {
               "label": "secretKey",
               "value": "xxxx"
             }
            ]
          },
          ```

          - [ ] Search for `rootS3bucket` array in `state.json.example` file and copy the `"rootS3Bucket": ""` into the `state.json` file
          - [ ] Search for `systemSettings` section in `state.json.example` file and copy the values of the following into the `state.json` file
              - `wwwPort`, `redisUrl`, `awsAccountId`, `jobConsoleBatchSize`, `jobConsoleBufferTimeInterval`, `defaultCronLoopHours`, `apiRetryInterval`, `vortexUrl`, `truck`, `hubspotTimeLimit`, `hubspotListId` and `hubspotShouldSimulate`.
              - Ensure `truck` is set to false
              - Ensure `redisUrl`  & `vortexURL` needs to be set correctly

     - [ ] Enable kubernetes integration by adding the following object into `state.json`: `masterIntegrations array`.  `{ "type": "deploy", "name": "KUBERNETES" }`
     - [ ] Update systemSettings in `state.json` by copying the  `"ircBotNick": "shippable",` from the `state.json.example` file for irc notifications
     - [ ] Ensure `state.json` has the right flags set for `.machines`:

          * Service Machines:

              ```
                "isDockerInstalled": true,
                "isDockerInitialized": true,
                "isWorkerInitialized": true,
                "sshSuccessful": true
              ```

          * Swarm Machine:

              ```
                "isMasterInitialized": true,
                "isDockerInitialized": true,
                "isDockerInstalled": true,
                "sshSuccessful": true
              ```

          * Database Machine: No change

    - [ ] Run `sudo apt-get update` on all machines
    - [ ] Enable/disable any integrations by adding/removing services in the `systemIntegration` section of the `state.json` file

- **Installation**:
    - [ ] Run `sudo ./base.sh --release v5.1.5`

- **Post installation**:
    - [ ] Reset all system nodes
