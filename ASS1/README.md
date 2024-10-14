# Use case chosen is a Real Time chat application.
This reason for choosing the Chat application is that I have built a AI powdered (model from internet) Web based chat app not just I have built multiple backend API’s in spring boot and NodeJS.

## Section 1: REST and GraphQL for Data Requests and Updates

REST (Representational State Transfer) is a commonly used approach for API structure, where the available resources (data) are operated upon through different HTTP methods.

** Some examples of HTTP methods along with code from project are as below. (CHAT APP REST ARCHIETCTURE) **

GET: A request made to retrieve data; for example, to fetch past history of chats.

Example: How If might look in an chat app.

Endpoint: /showMessages - Gives all messages

INSERT IMAGE 1 HERE

POST: You make this request whenever you want to create a new set of data.

Example: Sending a new message;

Endpoint: /newMessage

INSERT IMAGE 1 HERE

PUT: We use endpoint whenever we want to make changes to existing data. One best example is the edit feature in messages after sending it.

Example: It would have an id, or something stored with the message that we can relocate them in the database and make changes.

Endpoint: /messages/{messageId}

DELETE: We make this request whenever we want to delete message.

Example: Deleting an existing message.

Endpoint: /messages/{messageId}

Advantages of using REST API

- Rest APIs are very simple and easy to understand and use them. They all follow almost same principle when we have to built REST APIs. Just that they would gave different syntax.
- It can work with various layers such as load balancers or proxies etc.

The biggest problem with this scenario is that since it’s a chat app it will require to call APIs every time when want to use the function to avoid this we can use something better which will be efficient in long run i.e. GraphQL.

GraphQL

GraphQL provides the client with the capability to request only the data it needs and in one request. It uses a single API endpoint but enables the client to specify how the queries shall be treated.

Now if the chat app was to be made it endpoints will look like this

These two basic concepts called as Queries and Mutations, **Queries** fetches data very similar to GET in REST. It can get chat messages or single users message.

**Mutations** on the other hand are used to modify data. Example like PUT, DELETE IN REST

And some cases we also something called subscription.

(GraphQL CHAT APP ARCHIETCTURE)

**Example of QUERY**

Query {

Messages {

Id

Message

Sender

time

}

}

**EXAMPLE OF MUTATION**

Mutation{

SendMessage(Message: “Hey GraphQL, sender:”Rohan Scott”){

Id

Message

Sender

time

}

}

**Below is an updated message we are trying to send**.

Mutation{

updateMessage(Id: “Id”, Message”Hey GraphQL, the real here”){

Id

Message

Sender

time

}

}

Mutation{

deleteMessage(Id: “Id”){

Id

Message

Sender

time

}

}

**GraphQL vs REST analysis from the above example**

- So from the above example we can clearly see that when it comes to REST, we would have to create multiple endpoints for different set of operations whereas in GraphQL we just have to create a single endpoint for all operations.
- In rest it can lead to over-fetching and under-fetching but it GraphQL we can easily avoid it.

**Section 2: WebSockets for Real-time Communication**

WebSocket’s CHAT APP ACHITECTURE (this is an approx. answer)

1<sup>ST</sup>: We create a websocket server

const socket = new WebSocket();

2<sup>nd</sup>: Sending messages to the server, We gonna use JSON.stringify here

socket.send(JSON.stringify({ sender: 'Rohan Scott', content: 'Hello Websocket!', messageType: 'firstMessage' }));

messageTYpe can be defined using a switch so that we can state conditions like when the user is typing and stuff

3<sup>rd</sup> : using socket.onmessage we try to listen for messages from the server

4th : Finally we broadcast the messages to all the connected clients.

They way websockets handle real time communication is that it allows two way communication between a client and server i.e from the browser to server (webscoket server)

From the above example, its evident that that as soon as it receives messages to directly pushes to the server and later the server can instantky send the message to all connected clients.

Key advantages of websocktet are below

- Connects using handshakes
- Both direction, which allws data to be send and received at the same time.

| Reasons | REST | GRAPHQL | WEBSOCKETS |
| --- | --- | --- | --- |
| Connection Model | Each is an individual request and response, and the connection will be closed after the response is finished. | this is similar to REST but does have options for real-time updates. | **keeps connection open to support two-way communication all the time.** |
| Real time data flows | REST needs repeated requests, which might again be slow and inefficient | GraphQL can handle real-time updates, but initial data would still come in separate requests. | **WebSocket’s notify the client with instantaneous updates like if it were almost there.** |
| Efficiency | REST shouldn't be very efficient with respect to getting real-time updates simply because of repeated requests | presents itself much more efficiently than REST to get data but less good for real-time updates than WebSockets | **WebSockets prove to be very efficient with real-time updates because it keeps the connection always open** |

**Section 3: Technology Recommendation and Justification**

In my opinion I would use a combination of graphQL + websocket. The main reason behind this approach is make my app really efficient and scalable. (honestly speaking I haven’t used both these techonolgies before so using them its going to improve myself)

- GraphQL allows clients to precisely request what they need (user profiles, chat room details, message history) with a single query request. In this way, over-fetching-a common REST case of uncessarily large amounts of data-is avoided.
- WebSockets keep an open connection alive between the client and the server, resulting in real-time updates. Such functionality is of utmost necessity, especially in any chat systems where instant delivery of messages is expected by a user.

**Justification for Choosing GraphQL + WebSockets with considering factors.**

1. Handling Complex Data

- GraphQL: Within a chat application, a user may fetch multiple types of data in a single view-such as user profile, message history, or room information. It allows us to fit the request to actual data we need, avoiding over-fetching and under-fetching.
- For instance, when a user opens a chat, they may need only the last 25-40 messages. With GraphQL, it's simple enough to just request those 25-40 messages and the user details in a single request to the server.
- Especially in chat apps, where users may belong to a multitude of conversations, they can pull only the data of interest.
- Benefit: Makes data fetching easier and reduces the amount of data sent

1. Real time updates

- WebSocket: Maintain a connection open between the client and server, allowing constant two-way communication. It was made especially for the real-time feature, like instant receipt of new messages, or knowing when someone is typing from the perspective of a chat app (ex: typing feature we have seen in Instagram, teams etc.
- Benefit: With it, information gets fed right in, making the application feel speedy and reactive; something that is very important with regard to a chat environment

1. Scalability

- Graph QL: is very much adaptable, making it capable of managing complex data in an efficient manner by strictly calling forth data that is required. This reduces the burden on the server-end.
- The adage is that the more users, rooms, and messages there are on a chat app, the better the combination of GraphQL and WebSockets scales. GraphQL serves to reduce unnecessary data loads while WebSockets serve as the substitute for annoying polling, making it simple to scale with incoming real-time interactions.
- Benefits: It works well for applications that work with huge data or user activities since it does not slow down with growth.

1. Ease of Use for Developers

\- GraphQL simplifies API requests by reducing multiple queries into one, making for a more coherent and manageable code as the application grows.

\- WebSockets enable efficient real-time communication without requiring the developer to implement complex polling or continuous HTTP requests.
