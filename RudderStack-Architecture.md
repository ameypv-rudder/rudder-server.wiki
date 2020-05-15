
RudderStack is an independent, stand-alone system with dependency only on the database (PostgreSQL). It consists of 3 major components, namely the **Control Plane**, **Data Plane**, and a **Transformation** module. A broad, high-level view of RudderStack’s architecture is as shown in the diagram below:

![Architecture](https://gblobscdn.gitbook.com/assets%2F-Lq5Ea6fHVg3dSxMCgyQ%2F-Lz111ICiMeHdy_Gu6JX%2F-Lz1A_NxMgbjhbSrVL2h%2FRudder%20Core%20Architecture.png?alt=media&token=2c524db9-7c5c-44e9-a351-cbb1c46a8063)

The function of each of the above major components is explained as below: 
- **RudderStack Control Plane**: The control plane mainly consists of the UI to configure the source and destination of the event data. It is further divided into 2 major components:

  - **Web App**: This is the front-end application that allows you to set up your data routing with RudderStack.
  - **Configuration Backend**: The backend gives you the options to configure your event data sources, destinations, and their connections.
- **RudderStack Data Plane**: The data plane is RudderStack's core engine that is responsible for:
  - Receiving and buffering the event data
  - Transforming them into the required destination format, and finally
  - Relaying it to the destination

- **RudderStack Transformation**: The transformation module is responsible for converting the received event data into a suitable destination-specific format. All the transformation codes are written in JavaScript. RudderStack also supports user-specific transformations for real-time operations, such as aggregation and sampling.

## More Information

For more information on RudderStack's architecture, please check out our [documentation](https://docs.rudderstack.com/getting-started/rudderstack-data-plane-architecture).