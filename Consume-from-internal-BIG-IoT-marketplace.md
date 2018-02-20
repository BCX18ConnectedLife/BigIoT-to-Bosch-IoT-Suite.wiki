The Bosch IoT Suite - BIG IoT - Integration registered an offering on the BIG IoT marketplace that is ready to be consumed by anyone who wants to use the data. In the architectural picture (see below), the BIG IoT-IoT Suite-Integration acts as a provider, while anyone who wants to consume the data is refered to as the consumer.

The BIG IoT project provides some documentation [here](https://big-iot.github.io/consumerPerspective/), [here](https://github.com/BCX18ConnectedLife/BigIoT-to-Bosch-IoT-Suite/wiki/Consume-from-internal-BIG-IoT-marketplace) and [here](https://github.com/BCX18ConnectedLife/big-iot/blob/master/StartUp-Guide-Consumer.md) with examples to consume data from BIG IoT offerings. The overall documentation of the Big IoT project for developers can be accessed [here](https://github.com/BCX18ConnectedLife/big-iot/blob/master/README.md).

![](https://github.com/BCX18ConnectedLife/BigIoT-to-Bosch-IoT-Suite/blob/master/bigiot-architecture_bigiot-iotsuite-integration.png)

#### Example
Below is a small example including a query to search for Offerings in the BigIoT marketplace and consume it. Note that you can not search for a specific offering, instead you need to query the offerings based on criteria like location, category or pricing. If you want to consume a specific offering (like your own for testing purposes), you need to additionally filter the queried results.

```java
// you receive your Consumer ID after registration. follow the guidelines of the BIG IoT project.
// the Marketplace URL can be set to https://market.internal-big-iot.org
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
/* To access the offering of the Bosch IoT Suite - BIG IoT - Integration you have to add the
ThingID of the Offering as parameter to the request. The ThingID is always the offeringDescriptions name. */
parameters.addRdfTypeValue("schema:id", selectedOfferingDescription.getName());
AccessResponse response = offering.accessOneTime(parameters).get();

/* The responseBody is a String with the Features of the Thing. Format is usual Things Syntax, for [example](https://things.apps.bosch-iot-cloud.com/dokuwiki/doku.php?id=005_dev_guide:003_basic_concepts:01_things_and_features).
But it only include the Features - no Attributes, ThingId or PolicyId will be returned */
String responseBody = response.getBody();
```