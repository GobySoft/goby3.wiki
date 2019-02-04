## Problem

Applications may start executing and publish messages before the logger service has started, due to inherent race conditions in the startup of multiple applications.

## Proposal

Goby applications should wait at the end of their `configure` phase until a go-ahead signal has been published.

The client building on top of Goby3 would have to provide the logic for firing the starter pistol. As an example, we might have a script that waits until a certain set of systemd services are active, and then publishes the message. (Note, this would require a way for a shell script to publish a message.)

However, `gobyd` should *not* immediately release all applications from the `configure` phase; it should wait until *all* applications have completed their `configure` routines, and only *then* release everyone. This would further mitigate race conditions where an application has not had time to subscribe to a specific group before messages start being published to it.

Any application that starts after the go-ahead message does not need to be held at `configure`; the system has already declared, by omitting it from the startup gate script, that it is not needed at startup.