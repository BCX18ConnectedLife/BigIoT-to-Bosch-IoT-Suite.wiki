To publish device data that is stored inside Things to the internal BIG IoT marketplace, a integration was developed. You can now easily publish your Things to the internal BIG IoT marketplace in a few clicks! Other solutions might use the published data and in future versions pay for it. This guide will give you step-by-step instructions to use the BIG IoT-IoT Suite-Integration.

# What is Bosch internal BigIoT marketplace about?
[BIG-IoT is a EU funded project](http://big-iot.eu/) that aims to provide a marketplace for IoT solutions and APIs. The Bosch group tries to setup their internal marketplace to enable easy matching between consumer and producer of IoT data within the company. 

## Integrate
… with the BIG IoT Ecosystem by implementing its standards-based BIG IoT API.

This enables an interoperable interaction of services and applications with existing IoT platforms.

## Share
… your services and applications through the BIG IoT Marketplace.
It enables their advertisement, discovery, monetization, and reuse by the ecosystem participants.

# What is the Bosch IoT Suite about?
 The Bosch IoT Suite is a flexible IoT platform based on open standards and open source. Its cloud services meet the requirements typical of IoT projects. Software developers can quickly set up prototype applications before implementing them, deploying them within minutes, and operating them at high availability.

In addition to the highly scalable cloud services, the device management capabilities of the Bosch IoT Suite can also be used stand-alone on premise and as hosted service on different clouds. For the realization of gateway-based IoT scenarios our market-leading and OSGi-based Bosch IoT Gateway Software is ready to be used in different domains.

## Things service
Bosch IoT Things enables applications, cloud services, and devices to manage the data of their IoT assets in a simple, convenient, robust, and secure way. Solutions can store and update the data, properties, and relationships of your domain's assets and get notified of all relevant changes.

Bosch IoT Things allows all connected devices — such as tools, cars, sensors, and other web-enabled things — to be integrated into cloud services or other applications and to interact with each other. Specifically, that means that applications, other cloud services, and devices can manage their asset data and share it across IoT solutions. What is more, IoT solutions can store the data for further analysis, remotely request the change of properties for physical devices, and describe relationships of your domain’s IoT assets in a simple, convenient, robust, and secure manner.

## Permission service
Bosch IoT Permissions - also known as Identity Management, or IM3 - is a fully-managed cloud service to administrate your users, groups, roles, permissions and tenants. The service provides RESTful APIs, an administrative user interface, user-self-service interfaces and Java client libraries.

Bosch IoT Permissions is a service for managing user accounts, authorization information, and multiple tenants for your application.

The permissions service is integrated with the Things service and is providing the Things service with authentication and authorization functionality.

***

# Internal BigIoT to Bosch IoT Suite integration
## Prerequisites
### Create Permissions Account
The BIG IoT-IoT Suite-Integration will only work with a Bosch IoT Permissions Account that has **read access for features and read and write access for policies**, any other authentication mechanism like Google or Bosch ID is not yet supported. 

For the BCX 2018 we have one shared Permissions User you can use for Demo purposes. In other scenarios you would have your own Tenant and User management and would log in with one of those Users.

The **credentials** for the demo account are:
```
username: bcx18	
password: bcx18!Open2
Permissions User id: 2fe06c6b-889d-460a-ae16-3a71bdaf6d09
Permissions Tenant Name: 87BF11FF7172AF7C6A086B5
Permissions Tenant Id: 7df37dd0-5257-11e5-9773-f2e5621a9365
```

> :information_source: In the official guide, the default Permissions Account will have a read-only to any registered Thing.
> This is not sufficient for the BigIoT to Bosch IoT Suite integration! You have to give the Permissions Account at least read for Features and read and write access for Policies!
> Otherwise you will not be able to Publish your Things to the BigIoT marketplace with this solution.
> See below at "Register a Thing in Things" for further instruction for the Policies.


### Register a Thing in Things
For the registering process we have an extensive Guide [here](https://preview.bosch-iot-suite.com/tutorials/dx_register_device/) using the Developer console. Just follow the instructions to create the Thing. 

Then, create two new policies to allow participants (and the BigIoT to Bosch IoT Suite integration) to view the devices. We have another guide to help you with the policies in the Developer console [here](https://preview.bosch-iot-suite.com/tutorials/dx_thing_policy_management/):

* Policy for Bosch account S-1-5-21-1937855695-3964793637-879644401-163854 (bcx18participant@gmail.com) (only read permissions)
* Policy for Permissions account 2fe06c6b-889d-460a-ae16-3a71bdaf6d09 (bcx18) (give all read permissions *** and write for policies**)

### Permissions Account needs access to Thing
The Permissions Account needs to have the right to access the Thing you want to publish on the BigIoT marketplace. When you followed the above guide correctly, this will be the case already.

> :information_source: In the official guide, the default Permissions Account will have a read-only to any registered Thing.
> This is not sufficient for the BigIoT to Bosch IoT Suite integration! You have to give the Permissions Account at least read for Features and read and write access for Policies!
> Otherwise you will not be able to Publish your Things to the BigIoT marketplace with this solution.
> See above at "Register a Thing in Things" for further instruction for the Policies.

## Use the BIG IoT-IoT Suite-Integration

### Login with your Permissions Account and Tenant
![](https://github.com/BCX18ConnectedLife/BigIoT-to-Bosch-IoT-Suite/blob/master/login_bigiot-iotsuite-integration.png)
When you were using the [XDKCloudApp](https://xdkcloudapp.apps.de1.bosch-iot-cloud.com/#/) before you can use the predefined tenant. If you have your own Tenant, replace this value by your Tenant name or your Tenant ID (both works).

Username and password should be from the User that has the access rights to the Thing you want to publish.

### Select the Thing you want to publish on the marketplace

![](https://github.com/BCX18ConnectedLife/BigIoT-to-Bosch-IoT-Suite/blob/master/list-things_bigiot-iotsuite-integration.png)

After you successfully logged in, the list of all Things the current logged in account has access to will be displayed. Please note that the BigIot-IoT Suite-Integration will only work for the Things that were created by Things Api 2 (when Thing introduced Policies) and will create errors by Things that were created with Api 1.

Select the Thing you want to publish by clicking on it.

### Publish the Thing
1. Select the category of the Thing (a full list of categories can be found [here](https://big-iot.github.io/categories/) )
2. Select the Features you want to publish
3. Select the City in which the Thing is
4. Publish the Thing

![](https://github.com/BCX18ConnectedLife/BigIoT-to-Bosch-IoT-Suite/blob/master/things-details_bigiot-iotsuite-integration.png)

### Consume from BigIoT offerings
The BIG IoT-IoT Suite-Integration registered an offering on the BIG IoT marketplace that is ready to be consumed by anyone who wants to use the data. In the architectural picture (see below), the BIG IoT-IoT Suite-Integration acts as a provider, while anyone who wants to consume the data is refered to as the consumer.

The BIG IoT project provides some documentation and an example to consume data from BIG IoT offerings here.

![](https://github.com/BCX18ConnectedLife/BigIoT-to-Bosch-IoT-Suite/blob/master/bigiot-architecture_bigiot-iotsuite-integration.png)

#### Example
Below is a small example including a query to search for Offerings in the BigIoT marketplace and consume it. Note that you can not search for a specific offering, instead you need to query the offerings based on criteria like location, category or pricing. If you want to consume a specific offering (like your own for testing purposes), you need to additionally filter the queried results.

```java
Consumer consumer = new Consumer(CONSUMER_ID, MARKETPLACE_URL);

OfferingQuery query = OfferingQuery.create(LOCAL_ID)
                    //replace the second parameter with the category of the Offering you want to consume
                    .withInformation(new Information("XDKQuery", "urn:big-iot:AccidentCategory"))
                    //the BigIot-Bosch IoT Suite Integration does only support 0 € for amount and per_access pricing model
                    .withPricingModel(BigIotTypes.PricingModel.PER_ACCESS)
                    .withMaxPrice(Price.Euros.amount(0))
                    .withLicenseType(BigIotTypes.LicenseType.OPEN_DATA_LICENSE);

CompletableFuture<List<SubscribableOfferingDescription>> listFuture = consumer.discover(query);
listFuture.thenApply(SubscribableOfferingDescription::showOfferingDescriptions);
List<SubscribableOfferingDescription> list = listFuture.get();

/* Select Offering that has been offered by a local provider instance - 
if you want a specific offering, you need to filter the list */
SubscribableOfferingDescription selectedOfferingDescription = list.get(0);
Offering offering = selectedOfferingDescription.subscribeBlocking();
AccessParameters parameters = new AccessParameters();
/* To access the offering of the BigIot-Bosch IoT Suite Integration you have to add the
ThingID of the Offering as parameter to the request. The ThingID is always the offeringDescriptions name. */
parameters.addRdfTypeValue("schema:id", selectedOfferingDescription.getName());
AccessResponse response = offering.accessOneTime(parameters).get();

/* The responseBody is a String with the Features of the Thing. Format is usual Things Syntax, for [example](https://things.apps.bosch-iot-cloud.com/dokuwiki/doku.php?id=005_dev_guide:003_basic_concepts:01_things_and_features).
But it only include the Features - no Attributes, ThingId or PolicyId will be returned */
String responseBody = response.getBody();
```