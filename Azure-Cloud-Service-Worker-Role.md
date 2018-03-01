<h1>IGL Cloud Service</h1>
A simple way to host an IGL service is an <a href="https://azure.microsoft.com/en-us/services/cloud-services/">Azure Cloud Service</a> worker role.  For example, hosting the EchoTask service is shown below:
<pre lang="csharp">ServiceBusMessagingFactory.ConnectionString = "Endpoint=sb://[namespace].servicebus.windows.net/;SharedAccessKeyName=[keyname];SharedAccessKey=[key]";

var workers = new List();

RoleTaskRunner.OnGamePacketCompleted += RoleTaskRunner_OnGamePacketCompleted;
RoleTaskRunner.OnListenerError += RoleTaskRunner_OnListenerError;

workers.Add(RoleTaskRunner.RunAsync(cancellationTokenSource.Token, 
                                                "Echo", 
                                                1,
                                                new TimeSpan(0, 0, 30)));

Task.WaitAll(workers.ToArray());                
</pre>