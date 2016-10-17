### HTTP

* HTTP 1.1 is defined in [RFC 2616](https://www.ietf.org/rfc/rfc2616.txt). 

* The protocol defines the semantics and the rules of communication between two software processes, running on the same machine or on different machines.

* HTTP is an application level protocol, implemented by application software such as the popular Web Browsers(Chrome, Firefox, IE, Safari, Opera) or the Web Servers(nginx, IIS, Apache, Tomcat). But it need not be. Any application that "listens" to an incoming http request, understands it and responds to a request can be a server in this or any application that can send a well formed request message, can be part of this model.

* The http protocol adheres to a `client-server` model. 

* `client` send request, `server` responds.

* This is also known as the `request-response` model.  

* Each request is independent of the other, so http is `stateless`.

* Network software is often visualized as a `stack`, with the application at the top of the stack.

* Thus the `TCP/IP Stack` has an application level protocol such as `http`, `dns` at the top.

|TCP/IP Stack|
|-----------|
|HTTP|
|TCP|
|IP|
|H/W interface layer|
