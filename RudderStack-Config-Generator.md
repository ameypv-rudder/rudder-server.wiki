RudderStack has two major components - the **Control Plane** and the **[Data Plane](https://docs.rudderstack.com/getting-started/rudderstack-data-plane-architecture)**. The Data Plane reliably delivers your event data, while the Control Plane manages the configuration of your sources and destinations. This configuration can also be read from an external JSON file instead of the Control Plane if you don't wish to use our hosted Control Plane.

The **RudderStack Config Generator** provides the UI to manage the source and destination configurations without the need to sign up. All the source and destination configurations stay on your local storage. You can simply export or import the configurations to a JSON file.

## Setup

Before setting up the RudderStack Config Generator, make sure you have RudderStack installed locally. You can find the instructions for setting up RudderStack for the platform of your choice below:
- Instructions for [Docker](https://docs.rudderstack.com/getting-started/installing-and-setting-up-rudderstack/docker)
- Instructions for [Kubernetes](https://docs.rudderstack.com/getting-started/installing-and-setting-up-rudderstack/kubernetes)
- Instructions for a [Native Installation](https://docs.rudderstack.com/getting-started/installing-and-setting-up-rudderstack/native-installation)
- Instructions for a [Developer Machine Setup](https://docs.rudderstack.com/administrators-guide/installing-and-setting-up-rudderstack/developer-machine-setup)

To set up the RudderStack Config Generator, run the following commands in the specified order:
1. `cd utils/config-gen` 
2. `npm install`
3. `npm start`

**Note**: The RudderStack Config Generator can be accessed at [http://localhost:3000]() by default.

On a successful setup, you should see the following:

![Config Generator Successful Setup](https://camo.githubusercontent.com/a7e257d4e2288279f124eb8ece6b58727c9000e2/68747470733a2f2f626c6f627363646e2e676974626f6f6b2e636f6d2f76302f622f676974626f6f6b2d32383432372e61707073706f742e636f6d2f6f2f6173736574732532462d4c71353836464f5174666a4a504b62643031572532462d4d304c69644f566b6c484f6b4c5945756c53342532462d4d304d33667a7972622d5548694e4247376a3025324653637265656e73686f74253230323032302d30322d3138253230617425323031322e32302e3537253230504d2e706e673f616c743d6d6564696126746f6b656e3d61336632346164382d666537322d346665642d383935332d386534633739306636636664)

## Exporting Workspace Configuration

After you add the required sources and destinations in the dashboard, as shown above, you can export your workspace configuration by clicking on the **EXPORT** button. The configuration is then exported and saved as a JSON file. This workspace configuration is required to start the RudderStack server.

**Note:** To learn more about adding sources and destinations in RudderStack, refer to our documentation on [Adding a Source and Destination in RudderStack](https://docs.rudderstack.com/getting-started/adding-source-and-destination-rudderstack).

To read the workspace configuration from the exported JSON file, you can update the config variables `configFromFile` and `configJSONPath`.

## Starting RudderStack with the Workspace Configuration file

To start RudderStack with the workspace configuration, please follow these steps:
- Download the workspace configuration file on your machine.
- In `docker-compose.yml`, uncomment the `volumes` section under `backend `service. Then, specify the path to your workspace config.
- In `build/docker.env`, set the environment variable `RSERVER_BACKEND_CONFIG_CONFIG_FROM_FILE` to `true`

## Contact Us

In case you come across any issues while using the RudderStack Config Generator, please feel free to contact us. You can also start a conversation on our [Discord](https://discordapp.com/invite/xNEdEGw) channel. We will be happy to help you!