## Getting started
- A Node.js app runs in a single process, without creating a new thread for every request. 
- When Node.js performs an I/O operation, like reading from the network, accessing a database or the filesystem, instead of blocking the thread and wasting CPU cycles waiting, Node.js will resume the operations when the response comes back.
-In Node.js the new ECMAScript standards can be used without problems

- When started with the --inspect switch, a Node.js process listens for a debugging client. By default, it will listen at host and port 127.0.0.1:9229. Each process is also assigned a unique [UUID](https://tools.ietf.org/html/rfc4122). Inspector clients must know and specify host address, port, and UUID to connect. A full URL will look something like ws://127.0.0.1:9229/0f2c936f-b1cd-4ac9-aab3-f63b0f33d55e.

- Node.js can now act as a WebSocket client, but Node.js v22 does not provide a built-in native WebSocket server implementation. 

