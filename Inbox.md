The documents send to you, your company or a group can be retrieved in this API.

Get Inbox Document**s**
-----------
This example shows how to download the most last received document.

```cs
// Setup client
var client = new EConnectClient(new EConnectClientConfigBase()
{
    ConsumerKey = "[Replace with ConsumerKey]",
    ConsumerSecret = "[Replace with ConsumerSecret]",
    RequesterId = "[Replace with RequesterId]"
});

// Get first page
var page1 = client.GetInboxDocuments(new GetInboxDocumentsFromEntity()
{
    EntityId = "[Replace with EntityId]",
    Limit = 1
});

// Select document form page1
var doc = page1.Documents.First();

// Print the documents unique id
Console.WriteLine(doc.ExternalId);
```

Filtering
-----------
To only get the specific documents, it is important to specify the type of the document. This can be done with a filter.
For periodicaly retrieving documents you can use a timespan. The From date should contain the To date of the last query done.
```cs
var myFilter = new GetDocumentsFiltersBase()
{
	CreatedDateTime = new TimeSpanFilter()
	{
		From = new DateTime(2014, 10, 8, 10, 0, 0),
		To = DateTime.Now
	},
	MasterTemplateId = "GLDT9223370666504283001RA000000006DTP2000001"
};

```
Paging
-----------
This example shows how to download the next batch of documents

```cs
// Get second page
var page2 = client.GetInboxDocuments(new GetInboxDocumentsFromEntity()
{
    EntityId = "[Replace with EntityId]",
    StartRowRange = page1.StartRowRange,
    Limit = 1
});
```

Get Inbox Document (details)
-----------
```
// Request details
var details = client.GetInboxDocument(new GetInboxDocument()
{
    ExternalId = doc.ExternalId
});

// Print the documents contents
Console.WriteLine(details.Payload);
```

Get Inbox Document Status (details)
-----------
```
var status = client.GetInboxDocumentStatus(new GetInboxDocumentStatus()
{
    ExternalId = doc.ExternalId
});
            
Console.WriteLine("Status {0} with status code {1} set by user: {2}", 
                     status.Status, status.StatusCode, status.StatusSetByUserName);
```

Set Inbox Document Status
-----------
Change the status
```
client.SetInboxDocumentStatus(new SetInboxDocumentStatus()
{
    ExternalId = doc.ExternalId,
    StatusCode = details.PossibleStatuses.NextStatus.Code
});
```