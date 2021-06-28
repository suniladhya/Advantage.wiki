
WCF and Web services are soap based services.
They use HTTP as the transport level protocol. i.e, HTTP to tunnel the soap messages across the Internet.

All clients are not suitable to handle the soap messages.
Soap Messages are internally XML which might be difficulty for some client(eg. JQuery)

Rest: 
* Architectural Style using HTTP Verbs
* Get, Post, put, Patch, Delete
* Every Resource/ functionality is identified with URI
* Microsoft implementation "HTTP REST Services" of is Web API


WCF Rest was supposed to over come the short comings.
Disadvantage: difficulty in configuration
As it was to support SOAP not REST


HTTP Header:
* Provides information on what kind of responce a client cant can accept(Accept: application/ xml)
* Content Negotiation : Based on the clients requerement, the server sends in the required format

* 
Get: Item
Post: New Item => Status code Only
Put: Update Item => Status Code Only
Delete: Delete an Item => Status code only

Model Binding: How Data comes to the Server
Adding Model Validaion:
eg. in coming Model -> []Required]



