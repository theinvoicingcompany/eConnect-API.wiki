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