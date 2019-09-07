_Two systems on the Internet can talk and share data with each other. Data is shared via web services, and web services share a common language, like XML or JSON_

A web service is a software application available over the Internet, used as a means of communication between different software applications running on a variety of platforms and frameworks over a network.

The means of communication between the two systems is via a standard web protocol like HTTP, or HTTPS, via the World Wide Web. There are two main types of web services. SOAP-based web services. SOAP stands for Simple Object Access Protocol. SOAP is an XML-based web service protocol for accessing web services. RESTful APIs. REST stands for Representational State Transfer.REST is an architectural style and approach to communications often used in web service development. 

There are two parties involved in the communication. There is a web service provider, the device, system, or organization providing the data or information, and the service client, the device consuming or requesting the data or information. 

While web services can provide data in a number of different formats, XML and JSON are the most common. These standard text-based formats can be easily recognized and parsed by another program that receives the data. Extensible Markup Language, or XML,has long been a popular way to structure data using a familiar markup language. JavaScript Object Notation, JSON, is a text-based data interchange format derived from the JavaScript scripting language. It is formatted as key-value pairs, and is more lightweight than XML.

## Advantages of web services

Web services offer many advantages. You'll see benefits in reusability, interoperability, usability, and deployability. 

#### Reusability

A web service is a small reusable component that can be used by multiple systems. This can allow organizations to use web services provided by third parties. This reduces their development time and delivers more powerful applications.

#### Interoperability

Web services provide the ability for systems to communicate back and forth, and they provide language transparency. This means the service provider can write the web service in one language like PHP or Node.js then the service client can be written in a totally different language, like Python, Ruby, or Perland they can still communicate because they speak a common language, such as XML or JSON. 

Language transparency also allows you to develop services or client side code using the languages and tools you want.

#### Usability

Web services promote usability. It's an easy way to make the data more accessible to other systems in a secure fashion. The data can be used by a wide range of audiences and platforms.

#### Deployability

They are deployed over standard internet technologies making them easily available on a global level. 

## Considerations of web services (disadvantages)

Web services make sense in a lot of cases. But there are some cases when a web service isn't the best choice. Two common concerns that should be considered are latency and partial failures.

#### Latency 

Latency is the amount of time it takes once a request is made to receive a response. High latency is the term used to indicate any kind of delaythat happens in data communication over a network.

Latency increases when the client and serverare running in different machines and can slow some systems down. Latency is something to consider so that websites and applications have fast response times and good performance

#### Partial failures

A partial failure is when a component like a server or network that is supposed to send a response or data back to the calling client fails to respond. This typically happens when a network is down or the server is overloaded by requests and cannot respond. Clients waiting for a response may crash and not allow the server to return a response. The more web services used in a single application the bigger the risk of experiencing a partial failure. 

## Webservices vs APIs vs Microservices

RESTful APIs and web services are often confused with each other. APIs are the communication and data sharing mechanism between two different applications or systems. This sounds just like a web service, doesn't it? APIs are a natural evolution of web services. Both facilitate information sharing but APIs are more dynamic. Web services evolved in the early 90s, but the complexities with SOAP-based web services led to REST-based APIs.

All web services are APIs, but not all APIs are web services. 

APIs typically have a more lightweight architecture and are good for devices with limited bandwidth like mobile devices.Web services are often dependent on the SOAP protocol to send and receive data over a network, which isn't a lightweight architecture. When comparing web services to APIs, the significance lies in the amount of work required by consumers and providers to package and un-package the data

How are microservices similar to and different from web services and web APIs?. Microservices are fully contained, individual components that communicate with each other in calling clients. 

When making a decision to use an API, a web service, or a microservice, take a look at the business problem you're trying to solve, the type of application you're trying to build, and the capabilities of your calling clients
