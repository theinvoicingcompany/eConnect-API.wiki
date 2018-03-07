The documents send to you, your company or a group can be retrieved in this API.

Get Inbox Document**s**  (Deprecated)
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
For periodicaly retrieving documents you can use a timespan. The From date should contain the To date of the last query done or better the highest creation date of the documents retrieved last time .
```cs
var myFilter = new GetDocumentsFiltersBase()
{
	CreatedDateTime = new TimeSpanFilter()
	{
		From = new DateTime(2014, 10, 8, 10, 0, 0),
		To = DateTime.Now
	}, 
	MasterTemplateId = "GLDT9223370666504283001RA000000006DTP2000001" // Factuur Invoice
};

```
Paging
-----------
This example shows how to download a batch of documents

```cs
string page = null;

var inboxreq = new GetInboxDocumentsFromEntity()
{
	EntityId = "XCNL10019",
	Filters = myFilter,
	Limit = 5,
	StartRowRange = page
};

do
{
	// Set next page start
	inboxreq.StartRowRange = page;
	// Get documents
	var result = client.GetInboxDocuments(inboxreq);
	// Save next page start
	page = result.StartRowRange;
	
	if(result.Documents==null)
		return;

	foreach (var doc in result.Documents)
	{
		Console.WriteLine(doc.Subject);
	}

	Console.WriteLine("Press enter to load the next batch of {0} pages", inboxreq.Limit);
	Console.ReadLine();

} while (!string.IsNullOrEmpty(page));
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