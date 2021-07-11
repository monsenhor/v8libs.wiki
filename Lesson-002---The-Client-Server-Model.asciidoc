= The Client-Server Model

The client-server model is a distributed application structure that partitions tasks or workloads between the providers of a resource or service, called servers, and service requesters, called clients.[1] Often clients and servers communicate over a computer network on separate hardware, but both client and server may reside in the same system. A server host runs one or more server programs, which share their resources with clients. A client usually does not share any of its resources, but it requests content or service from a server. Clients, therefore, initiate communication sessions with servers, which await incoming requests. Examples of computer applications that use the client-server model are email, network printing, and the World Wide Web.

Originally JavaScript was made to run on the client-side, in the Web Browser, embedded in the HTML code. The HTTP protocol, used by all Web Browsers and Web Servers, does not permit a persistent communication. The process can be resumed as:

----
Client                     Server

Call for a page   ----->   Prepare the page

Receive the page  <-----   Serve the page and cut the connection
----

To process data exchanged between the Client and the Server under HTTP, it's necessary to use the Common Gateway Interface protocol (CGI), consisting of environment variables. The client request method can be, normally, Post, which hidden the Data or Get, which sends the query variables in the very URL.
