This page will cover the development process of using NetLib for making servers.

In general, writing a game server is basically writing an emulator of your game (I don't think you will be hosting the game on a Nintendo 64, so this is sorta unavoidable). Sadly, writing a multiplayer game is double the work, since you need to write the game twice (once for the N64 ROM and once for the server code), and you will probably need to spend twice as long debugging problems.

The example servers were written in Java, but you can implement them in whatever language you feel comfortable. After all, the game server will be running on a computer, so you have a lot more freedom in this regard!

# Testing
You do not need to purchase a game server to test your projects. When you host a server on your machine, you can connect locally to it using `127.0.0.1:XXXX` (where `XXXX` is the port you opened for your server), or by connecting with another computer in the same network via `192.168.1.YYY:XXXX` (where `YYY` is your machine's local number. You can find this under the "IPv4 Address" of your connection settings). The NetLib Browser application has a manual connect option so that you can join a server that is not registered to the Master Server.

If you only have one Nintendo 64 or flashcart at home, it is also a good idea to write a "fake client" to emulate another player. The fake client does not need to be fully fledged, only the bare minimum necessary to test the connection. For example, to test the Tic-tac-toe game, a fake client was written in Python that requires you to type out raw packets. Anything more complicated than that, I would recommend trying to set up a test with another person who also has an N64 and flashcart, otherwise you are going to be tripling your workload.

# UDP Handler
One of the first things you will need to write is a UDP handler to deal with packet sequence numbers and retransmission. If you are writing your game server in either Java or C++, I would recommend copying the NetLib package wholesale from one of the server examples, or the `packets.cpp` file from the Client App. If you wish to use a different language, then you will need to port one of these UDP handlers over to it.

The one thing that the UDP handler does not do is handle the recipients part of a NetLib packet. It will be your job to read this field and forward the packet to the correct client(s).

# Packets
For the most part, you will only need to touch NetLib packets. As outlined in the previous chapter, packet types are entirely handled by your game/server, so it will be your job to implement what the server does when it receives a packet of a specific type.

If you wish to register your server to the Master Server, this will be the only situation where you will need to implement any handling of S64 packets. The packets your server will need to support are the `ACK`, `REGISTER`, `HEARTBEAT`, and `DISCOVER` packets outlined [in the second chapter](2%29-Packet-Formats#list-of-s64-packet-types). 

# Heartbeat
As mentioned previously, the only way to know if a client has disconnected is if they send a packet saying so (which won't happen if they just turn their N64 off) or if they stop sending messages after X amount of time. It is recommended that for every few seconds that you don't receive anything from a client, you should send a heartbeat packet (a packet of type 0) and see if the player replies back with one as well. If they don't after sufficiently long, the connection is likely broken.

# General Recommendations
1. All the general recommendations from the previous chapter applies.
2. Each client should be handled by a separate thread.
3. When a client first connects to your server, you should assign them a unique identifier number (from 1 to 32) and send this information to them in a packet so that they can know what their client number is. Afterwards, send them all the client numbers of connected players (as well as any other relevant information).
4. If you are making a real-time (non turn-based) game, you will need to synchronize the client's clock to your server's clock, so that every time the player sends a packet with information (such as "I shot a player at X Y Z"), they also append the time which this happened. This is not a trivial task. When a client connects, the server should send the current timestamp to them, and the client can guess the clock based on the value in the packet and how long it took for the server to reply back. This should be done multiple times, and a average value should be calculated. Look at the realtime example to see a way of approaching this.
5. You should regularly perform a cleanup of connections which have gone stale, to ensure you don't run out of memory.
6. You should only send clients position updates of objects that they can see. This will help reduce network traffic, make cheating harder, and give the CPU on the N64 less things to worry about calculating.