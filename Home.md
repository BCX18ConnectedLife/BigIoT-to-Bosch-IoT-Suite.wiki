To publish device data that is stored inside Things to the internal BIG IoT marketplace, a integration was developed. You can now easily publish your Things to the internal BIG IoT marketplace in a few clicks! Other solutions might use the published data and in future versions pay for it. This guide will give you step-by-step instructions to use the BIG IoT-IoT Suite-Integration.

***

# Internal BigIoT to Bosch IoT Suite integration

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