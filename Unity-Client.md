The purpose of the project is to illustrate how a Unity game can send messages to and receive messages from the IGL Backbone.  The project contains a scene that has a button to start listening and a button to send a message.  The result of a message is shown in a message box as illustrated below:

![Client](https://github.com/spikesoftware/IndieGamesLab-Samples/blob/master/assests/unity1.png)

When a message is received, then a message is shown in the console:

<a href="http://azuregames.azurewebsites.net/wp-content/uploads/2016/12/unity2.png"><img class="alignnone size-full wp-image-2251" src="http://azuregames.azurewebsites.net/wp-content/uploads/2016/12/unity2.png" alt="unity2" width="407" height="365" /></a>
<h1>EchoTester</h1>
The Canvas object contains a script with the following implementation.
<h2>Setting up initial configuration</h2>
On the start, some initial configuration is required as well as setting up an event handler for GameEvent messages received and for when errors are encountered in the ServiceBusListener.

Note the settings below are for the IGL Backbone Service and its status can be viewed on the services tab.
<pre lang="csharp">void Start () {

_instance = Guid.NewGuid();

//// initial setup of IGL
 IGL.Client.Configuration.IssuerName = "IGLGuestClient";
 IGL.Client.Configuration.IssuerSecret = "2PenhRgdmlf6F1oNglk9Wra1FRH31pcOwbB3q4X0vDs=";
 IGL.Client.Configuration.ServiceNamespace = "indiegameslab";

IGL.Client.Configuration.GameId = 100;
 IGL.Client.Configuration.PlayerId = "TestingTesting";

_listener = new IGL.Client.ServiceBusListener();
 
 IGL.Client.ServiceBusListener.OnGameEventReceived += ServiceBusListener_OnGameEventReceived;
 IGL.Client.ServiceBusListener.OnListenError += ServiceBusListener_OnListenError; 
}</pre>
<h2>Listening for GameEvents</h2>
The following show the implementation of the event handlers and both write a message to the console.
<pre lang="csharp">private void ServiceBusListener_OnListenError(object sender, System.IO.ErrorEventArgs e)
{
 Debug.LogErrorFormat("Error:{0}", e.GetException().Message);
}

private void ServiceBusListener_OnGameEventReceived(object sender, IGL.GamePacketArgs e)
{
 if (e.GamePacket.GameEvent.Properties["Instance"] == null ||
 e.GamePacket.GameEvent.Properties["Instance"] != _instance.ToString())
 return;

 var sentTime = DateTime.Parse(e.GamePacket.GameEvent.Properties["Created"]);
 
 Debug.LogFormat("Packet:{0} Round Trip in {1} milliseconds.", 
 e.GamePacket.PacketNumber,
 DateTime.UtcNow.Subtract(sentTime).TotalMilliseconds);
}</pre>
The IGL.ServiceBusListener() contains a method that performs an async retrieve from the IGL Backbone for messages addressed to the player.  <em>Though this message is called in Update(), only one request to the Backbone will be sent at a time.</em>
<pre lang="csharp">void Update()
{
 if (_listenForMessages == true)
 {
 _listener.ListenForMessages();
 }</pre>
<h2>Sending a GameEvent</h2>
The SendEchoMessage() method is called when the send button is pressed and submits a simple GameEvent to the IGL Backbone:
<pre lang="csharp">public void SendEchoMessage()
{ 
 var gameEvent = new IGL.GameEvent
 {
 Properties = new Dictionary&lt;string, string&gt;()
 {
 { "Created", DateTime.UtcNow.ToString() },
 { "Instance", _instance.ToString() }
 }
 };

 bool wasSuccessful = IGL.Client.ServiceBusWriter.SubmitGameEvent("Echo", 1, gameEvent);

 MessageDisplay.text = "Sent message without error: " + wasSuccessful.ToString() + Environment.NewLine + MessageDisplay.text;
}</pre>