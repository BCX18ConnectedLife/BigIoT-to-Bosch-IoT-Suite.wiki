# Prerequisites
## Create Permissions Account
The Bosch IoT Suite - BIG IoT - Integration will only work with a Bosch IoT Permissions Account that has **read access for features and read and write access for policies**, any other authentication mechanism like Google or Bosch ID is not yet supported. 

For the BCX 2018 we have one shared Permissions User you can use for Demo purposes. In other scenarios you would have your own Tenant and User management and would log in with one of those Users.

The **credentials** for the **permissions** demo account are:
```
username: bcx18
password: bcx18!Open2
Permissions User id: 2fe06c6b-889d-460a-ae16-3a71bdaf6d09
Permissions Tenant Name: 87BF11FF7172AF7C6A086B5
Permissions Tenant Id: 7df37dd0-5257-11e5-9773-f2e5621a9365
```

> :information_source: In the official guide, the default Permissions Account will have a read-only to any registered Thing.
> This is not sufficient for the Bosch IoT Suite - BIG IoT - Integration! You have to give the Permissions Account **read and write** permissions!
> Otherwise you will not be able to Publish your Things to the BigIoT marketplace with this solution.
> See above at "Register a Thing in Things" for further instruction for the Policies.


## Register a Thing in Things
For the registering process we have an extensive Guide [here](https://preview.bosch-iot-suite.com/tutorials/dx_register_device/) using the Developer console. Just follow the instructions to create the Thing.
You can register a new Bosch ID to log into the Developer console, or you can use the **Bosch ID** demo account to log into the developer console, which has the credentials (don't get confused with permissions account and Bosch ID - they are not the same!): 

```
email: bcx18participant@gmail.com
password: bcx18!Open2
```

Then, create two new policies to allow participants (and the Bosch IoT Suite - BIG IoT - Integration) to view the devices. We have another guide to help you with the policies in the Developer console [here](https://preview.bosch-iot-suite.com/tutorials/dx_thing_policy_management/):

* Policy for Bosch account S-1-5-21-1937855695-3964793637-879644401-163854 (bcx18participant@gmail.com) (only read permissions)
* Policy for Permissions account 2fe06c6b-889d-460a-ae16-3a71bdaf6d09 (bcx18) (give **read and write** permissions) like seen in this screenshot:

![](https://github.com/BCX18ConnectedLife/BigIoT-to-Bosch-IoT-Suite/blob/master/create-policy_bigiot-iotsuite-integration.png)

## Permissions Account needs access to Thing
The Permissions Account needs to have the right to access the Thing you want to publish on the BigIoT marketplace. When you followed the above guide correctly, this will be the case already.

> :information_source: In the official guide, the default Permissions Account will have a read-only to any registered Thing.
> This is not sufficient for the Bosch IoT Suite - BIG IoT - Integration! You have to give the Permissions Account **read and write** permissions!
> Otherwise you will not be able to Publish your Things to the BigIoT marketplace with this solution.
> See above at "Register a Thing in Things" for further instruction for the Policies.