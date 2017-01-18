Custom Types with Sets and Maps

Problem: Map Methods do not wok correctly using a custom type as a Key. Sets allow duplicates.


Salesforce documentation on the topic:
https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_collections_maps_keys_userdefined.htm



Use Case: 
I want to retrieve a pricebookEntry Id from a Map based on ProductCode/Pricebook/Currency

Custom Type I want to use as a key:

public class PromoPriceBookIdentifier{
		String productCode;
		Id pricebookId;
		String currencyIsoCode;
	}


Built a map with pricebookEntryMap<PromoPriceBookIdentifier,Id>
pricebookEntryMap.put(identifier,pbe.Id);

later tried to get the Pricebook Entry by using pricebookEntryMap.get(identifier);
Sadly this did not work.

Solution: Define the map with a string as the key and turn the custom type into a JSON string.
pricebookEntryMap<String,Id>

pricebookEntryMap.put(JSON.serialize(identifier),pbe.Id);
pricebookEntryMap.get(JSON.serialize(identifier));

This Worked!

This also works with Sets, you can then re-constitute the JSON object into a custom Type with a deserialize method.