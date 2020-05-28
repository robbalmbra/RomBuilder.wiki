The necessary steps to setup, config and build ROMS using the RomBuilder git repository.

#### Agent and software setup

Follow the necessary steps on https://buildkite.com/docs/agent/v3#installation, to install the Buildkite-agent on the selected platform. Alternatively run [scripts/setup-buildtools.sh](https://github.com/robbalmbra/RomBuilder/blob/master/scripts/setup-buildtools.sh) on linux platforms or MacOS to install the required software and agent to the selected device. Throughout this script the target and token can be defined.

Alternatively buildkite and building software can be easily deployed to cloud platforms (aws and gcloud) using scripts [here](https://github.com/robbalmbra/RomBuilder/tree/master/scripts/cloud).

#### Pipeline setup

Reference this GitHub repo address (https://github.com/robbalmbra/RomBuilder.git) when creating a new pipeline in Buildkite

![](https://raw.githubusercontent.com/robbalmbra/RomBuilder/master/images/pipeline1.png)

Continue by pressing 'Create Pipeline' at the bottom of the page. Skip the 'GitHub Webhook Setup' on the next page as this isn't necessary for the building process. Alter the pipeline settings by clicking 'Pipeline Settings' on the selected build.

It is necessary to click `Convert to YAML Steps` as this give us better control over the building process. Below shows a set of generic build steps to build a ROM, this may differ over different builds, refer to [docker/](https://github.com/robbalmbra/RomBuilder/tree/master/docker) for specific build options that can be defined within the YAML steps.

![](https://raw.githubusercontent.com/robbalmbra/RomBuilder/master/images/pipeline2.png)

Note: Make sure target exists and points to an active agent, it can be defined as `target=machine` - whereby machine is the tag name for the agent.

#### Building

A build can be initiated from the main dashboard, this will display the log output from the script and any errors that may arise, examples are shown below of the log output.

![](https://raw.githubusercontent.com/robbalmbra/RomBuilder/master/images/build1.png)

![](https://raw.githubusercontent.com/robbalmbra/RomBuilder/master/images/build2.png)

#### Private config
As some users may want to make pipelines public, it may reveal sensitive data to users. Too combat this, a private config can be set in $HOME/rom.env, whereby holding sensitive data that is not shown within the pipeline. An example of the format used for each variable is shown below, refer to the [documentation](https://github.com/robbalmbra/RomBuilder/blob/master/docker/README.md) for various build variables. The private config is also supported with cloud platforms; ec2 and gcloud.

![](https://raw.githubusercontent.com/robbalmbra/RomBuilder/master/images/home.env.png)