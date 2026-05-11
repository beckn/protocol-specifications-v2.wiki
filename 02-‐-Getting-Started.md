## Step 1 : Register on the Fabric

### Step 1.1 : Register as a fabric Network Participant 

To build and run on-fabric applications, you must first register as a Network Participant on the fabric. To do that, you must create and verify your namespace on the Fabric REGISTR service. Once registered, the user becomes a Fabric Network Participant.

### Step 1.2 : Set up a network address in your namespace 

Every fabric-enabled application MUST implement an HTTPS endpoint to receive callbacks from fabric services and other fabric-enabled applications. This endpoint serves as the network address of your application. 

This endpoint MUST be added to the appropriate registry in your namespace. If your application is part of an open network, then this endpoint MUST be added to the Beckn Registry in your namespace and the respective NFO’s namespace. 

### Step 1.3: Set up fabric adapters

These adapters must implement Beckn, DeDi and UNITS protocols. DeDi protocol implementation is mandatory while implementing Beckn and/or UNITS protocol is dependent on the nature of the application. If the application is used to perform catalog discovery, contracting, fulfilment, and post-fulfilment, then Beckn Protocol is REQUIRED. If the application requires asset tokenization, then UNITS protocol is REQUIRED.

The easiest way to implement a fabric adapter is through ONIX. ONIX implements all the protocols supported by the fabric like Beckn and UNITS. ONIX offers a minimal proxy service that can run on any NP’s cloud.

That’s it. You have successfully registered as a Network Participant on the Fabric.

## Step 2: Start Building on the Fabric