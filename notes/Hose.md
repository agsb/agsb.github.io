## Shared Pipes

_this is still a stub_

Traditional pipes are created to eliminate temporary files between process on Unix system.

One pipe could serve to one process save information and one process load information, and 1:1 relation.

Named Pipes are persistent but still 1:1, but if could do as 1:N ?  An alternative for MQTT ?

Consider a card with 4kb, a ticket with consistence metadata, a index with number and size;

Consider each pipe as a dual buffer, one locked and one accessed, controled by a switch.

The owner writes on locked buffer and when finish, changes the switch and exchanges the access. 

A pipe shows a block number, sequential for each owner, and a block length, and also keeps a ticket with a uuid, a time stamp and a hash of the information. 

Each card have 4kb or less size and the number is a 32-bit unsigned and round-up;

The information does not vanish after one reads, only when the switch changes.

When the owner needs preserve the information, he must subscribe and copy the block and ticket.

Like MQTT, (Whatsapp, Facebook, Orkut, etc) but for unix process.

## 1:1

    One producer and only consumer

## 1:N

    One producer and many consumers.

## Notes

- A publisher registers a channel, with some stats as: name, description, periodicity, last, next, nsubs.
- A subscriber register to a channel, to view messages from 

- A server keeps only the last message for each channel
- A server must authenticate the publisher and the subscriber
- A channel could be public or shared or private.
- A autentication by TOTP and SSL

A public, anyone could read. 
A shared, with access controled by publisher.
A private, only for publisher.

## Using directories

- /publishers/channel/{stats,type,description}/{last,shar256,uuid}
- /subscribers/subscriber/{channels}/



  
