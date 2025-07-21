This page will cover the development process of using NetLib for making multiplayer N64 ROMs.

# Adding the Library to your Project
This is relatively easy, just drag and drop the `netlib.c` and `netlib.h` files in the [N64 Library](https://github.com/buu342/N64-NetLib/tree/main/N64%20Library) folder of this repo into your project, and then add them to your project's makefile. Then add `netlib_initialize()` to your game's initialization function.

## Libultra
If you are using Libultra, NetLib will also require your project to have UNFLoader's USB library as well. Grab the `usb.c` and `usb.h` file from [here](https://github.com/buu342/N64-UNFLoader/tree/master/USB%2BDebug%20Library).

## Libdragon
Libdragon already includes the USB library, so no need to add it to your project. You will, however, need to uncomment the line `#define LIBDRAGON  1` in `netlib.h`.

# Sending Packets
Every packet needs to have a type value associated with them, as this will allow the server to know what type of information you are sending. I recommend keeping an enumeration somewhere with the list of packet types and using this throughout your program. A packet type is any number from 1 to 255 (0 is reserved for heartbeat packets), it is up to you to decide them!

To start writing a packet, use the `netlib_start` function to begin writing a packet with a specific type. After calling the start function, you append data to the packet using the `netlib_writeX` functions as many times as you need (be it to write bytes, ints, floats, strings...). You can optionally set flags on a packet using `netlib_setflags`. A packet will have a flag value of 0 by default, meaning it will use sequence numbers to manage acknowledgements.

To finally send the packet, you have three options:
1. `netlib_broadcast` - Send this packet directly to all connected players, ignoring any validation from the server. This should obviously only be used for unimportant data.
2. `netlib_send` - Send this packet to a specific player, ignoring any validation from the server. This is good for things like team chat, where you only want specific players to know about some information.
3. `netlib_sendtoserver` - Send this packet to the server.

:warning: Packets have a max size of 4096, going over this will throw an error/cause a buffer overflow. UDP packets are more likely to be lost the bigger they are, so ideally try to keep them under 512 bytes. If large packets need to be sent, compress them or split them into parts.

:warning: Reading data from packets should be as robust as possible, to ensure that malicious clients don't crash your game with a bad packet.

# Receiving Packets
In order to receive packets, the library needs to poll the USB. This is done by calling the `netlib_poll` function as often as possible, ideally once per game loop.

To handle the packets received from USB, the library uses a callback system. All you need to do is associate a packet type's to a function using `netlib_register`. When the library receives a packet of a registered type, it will automatically call the function that is associated with it. For optimization reasons, these are all stored in an array, which take up memory, so by default, the library only allows up to 64 callbacks to be registered. If you need to increase this limit (all the way to 255), you can increase the value of `MAX_UNIQUEPACKETS` in `netlib.h`. If you need even more packet types, you can overwrite already registered types with `netlib_register`, or write your own packet type system within the already existing one (by embedding the extra type data into the packet itself).

To extract data from a packet, use the `netlib_readX` functions inside of your callback function. Avoid using other USB functions inside of callback functions to prevent issues with NetLib.

# Client Numbers
NetLib provides the concept of "Client Numbers" built into it to help you identify your player from everyone else. This can be done by calling the `netlib_setclient` function. You can then retrieve your client number with `netlib_getclient`. A client's number should always be between 1 and 32 (meaning servers can only support up to 32 players). A client number of zero should be treated as "I am not yet assigned a client number".

The client number should be something which is sent to you by the server and not something you self identify. 

# Timeouts
The only way to know if the connection to the server is still alive is by constantly pinging it. A heartbeat system should be used for this, of which packet type 0 is reserved specifically for. You can embed data in the heartbeat packet if you want! My recommendation is to only send heartbeats if the server sends you a heartbeat packet specifically.

NetLib provides the `netlib_callback_disconnect` function to allow you to register a function to execute when the game has gone X milliseconds without receiving any packets from the server (this should be something relatively large, like 5000 milliseconds) so that the player can know that the connection has been lost. Similarly, you can use `netlib_callback_reconnect` to register a function for when the connection has been re-established after a disconnect.

# Shutting Down
Some cartridges tend to freeze up when the USB buffer is left with unserviced data in them, and the only way to fix it is to unplug the USB and plug it back in. It is a good idea to provide users with a "disconnect" option in the game where the USB buffers can be cleared safely after some time has passed (as the server will probably have sent some packets when the player pressed the disconnect button). 

I did not add any safe disconnect option in the example games, but it shouldn't be very difficult to add some in. Just a matter of polling netlib for a few seconds (I recommend 5) to ensure the player has been properly disconnected from the game.

# General Recommendations
1. Never ever ever **ever** trust the client, they could be cheating. The server should be the final arbiter if what is right and wrong. 
2. If you project does not use [a tick system](https://youtu.be/B-9yvTn2SCQ?t=751), and you intend on having a real-time multiplayer game, this should probably be one of the first things you implement in your engine before tackling multiplayer.
3. Avoid sending too many packets too quickly. You might end up triggering the server router's congestion avoidance which will slow down all traffic it receives (to avoid DDoSing, for instance). 
4. Packets do not employ any compression. If you need to regularly send large amounts of data, consider using compression.
5. Not all packets are important. For instance, if you are constantly sending the server position updates, you should consider using the `UNRELIABLE` flag because if one of those packets goes missing it won't matter as a more up-to-date value will arrive soon.
6. If you haven't, go through the resources in the [Further Reading](1%29-Basic-Internet-Theory#further-reading) section of the first page.

# The Importance of Volatile
The `volatile` keyword in C is important when it comes to multi-threaded software in C, and when writing multiplayer games for the N64 it is no different.

Fetching values from RAM is a process that takes time, so CPUs contain a small bit of internal memory called the "cache". Variables are stored in this cache while the code is executing, and then the CPU will only write back all of the values in its cache to RAM when it deems necessary. This is much faster than the CPU reading the value and writing it to RAM every time. The big downside of this is that if the value in RAM changes due to some outside force (for instance, a different thread changing it), the CPU has no way of knowing about this and runs the risk of overwriting this value when writing back the cache to RAM. The `volatile` keyword in a variable tells the compiler to make no assumptions about the state of this variable at any time, meaning that the CPU will avoid caching this value and will read and write to it directly from RAM. This will make accessing these variables slow, so use with care!

If you are using multiple threads, and you have variables which are accessed by said threads, you should mark them as `volatile` or you might have a hard time trying to debug why a network packet isn't changing a variable's value like you were expecting.