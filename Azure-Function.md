Hosting the IGL Service as an <a href="https://azure.microsoft.com/en-us/services/functions/">Azure Function</a> is ideal in many circumstances because of its <a href="https://docs.microsoft.com/en-us/azure/azure-functions/functions-scale">scalability</a> and <a href="https://azure.microsoft.com/en-us/pricing/details/functions/">low cost of hosting</a>. With 1 million free executions a month, most indie games will have zero cost during the initial phases of a new game.

The Echo <a href="https://github.com/spikesoftware/IndieGamesLab/wiki/Terminology">Service </a>is triggered when a new <a href="https://github.com/spikesoftware/IndieGamesLab/wiki/Terminology">GameEvent </a>is posted to the Echo <a href="https://github.com/spikesoftware/IndieGamesLab/wiki/Terminology">Queue</a>.  The service will then publish a new message to the player's PlayerEvents <a href="https://github.com/spikesoftware/IndieGamesLab/wiki/Terminology">Topic</a>.  The following illustrates the behavior of the Echo <a href="https://github.com/spikesoftware/IndieGamesLab/wiki/Terminology">Service</a>:
![Function Overview](https://github.com/spikesoftware/IndieGamesLab-Samples/blob/master/assests/functionoverview.png)

The IGL.Samples project has the files required to host the Echo Service as well as a sample Echo client for testing the service.

While the 1 million free executions lasts, the service will be available to testing while the cost of the IGLBackbone is less than IGL's monthly budget.

The IGLBackbone current status is <span style="color: #339966;"><strong>AVAILABLE</strong></span>.