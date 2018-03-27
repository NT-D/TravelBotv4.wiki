# Proactive Messaging
Here is a quick sample to implement 'true' proactive messaging triggered outside from an external service.

# Context:
1. User 'subscribes' to a notification service (Real World: -> **User to Bot** ->"Tell me when my Pizza is ready")
2. Bot drops that request with the `ConversationReference` to a Queue (Azure Storage Queue)
3. Azure Functions gets triggered based on the new item added to the queue.
4. Azure Function calls the API controller in the bot to deliver the message using the `ConversationReference` object
5. Bot creates a new activity, new `BotFrameworkAdapter` and Bot to `CreateContext()`

Follow this method to create [ConversationReference](https://github.com/Microsoft/botbuilder-dotnet/blob/c28ba8e26ad2b2a37a135693c919a0fec3b686eb/libraries/Microsoft.Bot.Builder.Core/TurnContext.cs#L283)

# Code:

#### Here the bot takes a request from the User and adds it to a Azure Storage Queue: 
```csharp
    public class ProactiveSubscribe : TopicBase
    {
        public override async Task<ResumeAfter> Start(BotContext context)
        {
            context.Reply("You are now subscribed to some notification!");
            //context.State.User["Subscriber"] = context.ConversationReference;

            // Retrieve storage account from connection string.
            CloudStorageAccount storageAccount = CloudStorageAccount.Parse("<DataConnectionString>");

            // Create the queue client.
            CloudQueueClient queueClient = storageAccount.CreateCloudQueueClient();

            // Retrieve a reference to a queue.
            CloudQueue queue = queueClient.GetQueueReference("<QueueName>");

            // Create a message and add it to the queue.
            CloudQueueMessage message = new CloudQueueMessage(JsonConvert.SerializeObject(context.ConversationReference));
            await queue.AddMessageAsync(message);

            return null;
        }
    }
```

#### Here I receive the message from an Azure Function:

```csharp
   public class DeliveryController : Controller
    {
        public static BotFrameworkAdapter ActivityAdapter;
        public static Bot Bot;

        [HttpPost]
        public IActionResult Post([FromBody] ProactiveMessage ProactiveMsg)
        {
            async Task<object> ProactiveCallback(BotContext context)
            {
                var activity = new Activity
                {
                    Type = ActivityTypes.Message,
                    Recipient = ProactiveMsg.ProactiveConversationReference.User,
                    From = ProactiveMsg.ProactiveConversationReference.Bot,
                    Id = ProactiveMsg.ProactiveConversationReference.ActivityId,
                    Text = ProactiveMsg.Message,
                    ChannelId = ProactiveMsg.ProactiveConversationReference.ChannelId,
                    Conversation = ProactiveMsg.ProactiveConversationReference.Conversation,
                    ServiceUrl = ProactiveMsg.ProactiveConversationReference.ServiceUrl
                };
                context.Responses.Add(activity);
                return null;
            }

            ActivityAdapter = new BotFrameworkAdapter("<AppId>", "<AppPassword>");
            Bot = new Bot(ActivityAdapter);
            Bot.CreateContext(ProactiveMsg.ProactiveConversationReference, ProactiveCallback);

            return Ok(ProactiveMsg);
        }
    }

    public class ProactiveMessage
    {
        public ConversationReference ProactiveConversationReference { get; set; }
        public string Message { get; set; }
    }
```


### And lastly, for reference, here is the Azure Functions code that calls back to the bot:

```csharp
#r "Newtonsoft.Json"

using System;
using System.Text;
using Newtonsoft.Json;

public async static void Run(string myQueueItem, TraceWriter log)
{
    log.Info($"C# Queue trigger function processed: {myQueueItem}");
    
    RootObject ro = JsonConvert.DeserializeObject<RootObject>(myQueueItem);

    log.Info(ro.user.name);
    
    await Task.Delay(5000);

     using (var client = new HttpClient())
    {
        var content = new ResponseContent{
            ProactiveConversationReference = ro,
            Message = "Here is your notification!"
        };
        
        //The URL of your hosted Bot
        client.BaseAddress = new Uri("http://upskillhackt1.azurewebsites.net"); 
        
        //Name of your controller that will receive the message
        var result = await client.PostAsync("/api/delivery", new StringContent(JsonConvert.SerializeObject(content), Encoding.UTF8, "application/json")); 
        string resultContent = await result.Content.ReadAsStringAsync();
        log.Info(resultContent);
    }

}


//Response Object
public class ResponseContent
{
    public RootObject ProactiveConversationReference { get; set; }
    public string Message { get; set; }
}

public class User
{
    public string id { get; set; }
    public string name { get; set; }
}

public class Bot
{
    public string id { get; set; }
    public string name { get; set; }
}

public class Conversation
{
    public object isGroup { get; set; }
    public string id { get; set; }
    public object name { get; set; }
}

public class RootObject
{
    public string activityId { get; set; }
    public User user { get; set; }
    public Bot bot { get; set; }
    public Conversation conversation { get; set; }
    public string channelId { get; set; }
    public string serviceUrl { get; set; }
}

```