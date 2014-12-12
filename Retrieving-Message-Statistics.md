The Postmark API allows you to gain powerful insights into the deliverability and effectiveness of the email you send. The `PostmarkClient` supports retrieving these statistics through the API.

#### Get Outbound Overview:

```csharp
var outboundOverviewStats = await client
	.GetOutboundOverviewStatsAsync("tag1",
        DateTime.UtcNow - TimeSpan.FromDays(3), 
        DateTime.UtcNow);
```

#### Get Sent Counts:

```csharp
 var outboundSentCounts = await client
	.GetOutboundSentCountsAsync("tag1",
		DateTime.UtcNow - TimeSpan.FromDays(3), 
		DateTime.UtcNow)
```

#### Get Bounce Counts:

```csharp
var outboundBounceCounts = await client
	.GetOutboundBounceCountsAsync("tag1",
        DateTime.UtcNow - TimeSpan.FromDays(3), 
        DateTime.UtcNow)
```

#### Get SPAM Complaints:

```csharp
var spamComplaints = await client
	.GetOutboundSpamComplaintCountsAsync("tag1",
		DateTime.UtcNow - TimeSpan.FromDays(3),
        DateTime.UtcNow)
```

#### Get Tracked Email Counts:

```csharp
var trackingCounts = await client
	.GetOutboundTrackingCountsAsync("tag1",
		DateTime.UtcNow - TimeSpan.FromDays(3),
		DateTime.UtcNow)

```

#### Get Open Counts:

```csharp
var openCounts = await client
	.GetOutboundOpenCountsAsync("tag1",
        DateTime.UtcNow - TimeSpan.FromDays(3),
        DateTime.UtcNow);
```

#### Get Platform Usage:

```csharp
var platformUsage = await client
	.GetOutboundPlatformCountsAsync("tag1",
        DateTime.UtcNow - TimeSpan.FromDays(3),
        DateTime.UtcNow);
```

#### Get Client Usage:

```csharp
 var mailClientCounts = await client
	.GetOutboundClientUsageCountsAsync("tag1",
            DateTime.UtcNow - TimeSpan.FromDays(3),
            DateTime.UtcNow);
```

#### Get Read Times:

```csharp
var readTimes = await client
	.GetOutboundReadtimeStatsAsync("tag1",
		DateTime.UtcNow - TimeSpan.FromDays(3),
		DateTime.UtcNow);
```