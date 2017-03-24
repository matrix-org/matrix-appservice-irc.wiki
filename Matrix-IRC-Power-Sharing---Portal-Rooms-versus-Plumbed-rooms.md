Adapted from: [Issue-91](https://github.com/matrix-org/matrix-appservice-irc/issues/91#issuecomment-232707867), from a comment written by Matrix Developer [Kegan](https://matrix.to/#/@kegan:matrix.org), a.k.a. GitHub contributor [Kegsay](https://github.com/Kegsay).  
It is assumed to be currently correct, at the time of this writing.  However, the Developers may decide to change the way things are to work.    
***

Both of these cases apply to Matrix rooms that are "bridged" to IRC channels.

## Portal Rooms:
Currently, there are rooms seen on Matrix, that often have only a single alias, local to the HomeServer where the IRC Bridge resides, which is prepended by the name of the IRC network:  

i.e. `#freenode_#channel:matrix.org`.  

Many of these rooms appear in the Matrix directory automatically.  A user may join via such an alias, any channel on a bridged IRC network, that their Matrix client is able to join, or create.  These rooms are treated as what are call "Portal" rooms.  They provide a portal for Matrix users to join IRC channels as if they were a regular IRC user, on a traditional IRC client.  

The Matrix users initially have no special status in a Matrix IRC Portal room or IRC, unless given by IRC channel Operators.  And, there may be other factors limiting who may join, such as needing an IRC "key", or invitation.  In these rooms, the balance of power very much resides on the IRC channel, and the Matrix side purposefully doesn't try to intrude too much into that.



## Plumbed Rooms:
Rooms that are created by a native Matrix user, grant the Admin' power to that user's MXID.  When this Admin', or another with sufficient Power Level subsequently gets permission to make the room bridged or "piped" into IRC, they are called "Plumbed" rooms.  An Op' (Operator) on the IRC side must give permission for the room to be "Plumbed".  

Other Matrix users can join, by alias, what appears to be a contemporary Matrix room.  But, it is also bridged to IRC.

In this model, the balance of power very much resides on Matrix (it has to, as different networks have different ideas of "permissions" and only Matrix can serve as the mediator between them). The moderators of the room are Matrix users, and they can control guest access, where to plumb the room into, etc.