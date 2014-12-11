# Peer Mailbox Service `/mailbox` #

The Peer Mailbox Service provides messages to peers which are behind proxies or not available due to other reasons. Peers of the system have to be configured in such a way that messages are sent to the mailbox service rather than the peer itself (can be done by adding the peer channel address of type 'REST' and with the single parameter 'http://localhost:8080/mailbox/{peerId}'.

Peers can then query the mailbox service in order to receive those messages.

## Mailbox REST APIs ##
[Mailbox API `/`](Mailbox-API)

## Internal Mailbox REST APIs ##
[Internal Mailbox API `/`](Internal-Mailbox-API)