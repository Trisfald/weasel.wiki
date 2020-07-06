# Server workflow
High level overview of the workflow for weasel `Servers`.

![](https://github.com/Trisfald/weasel/blob/master/resources/server.png)

## About sinks
Local multiplayer can avoid the use of `ClientSinks`, for simplicity.
Sinks can be used for other purposes other than sharing events with clients. One example is autosaving the battle to disk.

## About events
Creating events is up to the user of the library. Keep in mind that some events have requirements in order to be correctly executed.

# Client workflow
High level overview of the workflow for weasel `Clients`.

![](https://github.com/Trisfald/weasel/blob/master/resources/client.png)

# Event workflow
Overview on how the events are processed.

![](https://github.com/Trisfald/weasel/blob/master/resources/event.png)