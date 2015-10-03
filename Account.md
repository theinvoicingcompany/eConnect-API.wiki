Account
=========


Get Account Details
-----------
Simpel flow demo: [GetAccountDetailsTests](https://github.com/johanschaeffer/eConnect-API/EConnectApiFlowTests/Api/Account/GetAccountDetailsTests.cs)

```cs
var client = new EConnectClient(new EConnectClientConfigBase()
{
    ConsumerKey = "[Replace with ConsumerKey]",
    ConsumerSecret = "[Replace with ConsumerSecret]",
    RequesterId = "[Replace with RequesterId]"
});

var account = client.GetAccountDetails();

Console.WriteLine("Account name is: {0}", account.AccountName);
```

### Available fields
These fields are serialized to [GetAccountDetailsResponse.cs](https://github.com/johanschaeffer/eConnectApi/Definitions/GetAccountDetailsResponse.cs)

```xml
<GetAccountDetailsResponse>
  <FaxNumber>987654123210</FaxNumber>
  <PhoneNumber>0123456789</PhoneNumber>
  <AcccountType>Business</AcccountType>
  <Address>elién 201a</Address>
  <AccountId>A000000218</AccountId>
  <CanSendAppIntegrationRequests>true</CanSendAppIntegrationRequests>
  <AccountName>eLien</AccountName>
  <AccountImage>http://fs.collabrr.com/filerepository/anonymousfiles/files/users/2014/3/14/A000000218.png</AccountImage>
  <CreatedDate>1394791538722</CreatedDate>
  <Country>France</Country>
  <Category>Accounting</Category>
  <City>Nice</City>
  <Description>Test elien</Description>
  <Email>everbinding.elien@gmail.com</Email>
  <PricingPlanName>Pilot Pricing Plan</PricingPlanName>
  <TotalUsersCount>28</TotalUsersCount>
  <UserId>UA000000218000026</UserId>
  <UserName>Wim Kok</UserName>
  <Website>testplatform.everbinding.nl</Website>
  <FinancialInfo>
    <AvailableBalance>-452.90</AvailableBalance>
    <LastCreditedAmount>10.00</LastCreditedAmount>
    <LastCreditDoneAt>1443178718496</LastCreditDoneAt>
    <LastTransactionProcessedAt>TRA0000002189223370593040902668000003094</LastTransactionProcessedAt>
    <BalanceUpdatedAt>1443813932182</BalanceUpdatedAt>
  </FinancialInfo>
</GetAccountDetailsResponse>
```

![logo](http://everbinding.nl/wp-content/uploads/2014/10/logo-everbinding-nl-e1414512593824.png)