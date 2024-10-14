# The use case chosen is a Real-Time chat application.  
This reason for choosing the Chat application is that I have built an AI powdered (model from internet) Web-based chat app not just I have built multiple backend API’s in Spring Boot and NodeJS.

## Section 1: REST and GraphQL for Data Requests and Updates  
REST (Representational State Transfer) is a commonly used approach for API structure, where the available resources (data) are operated upon through different HTTP methods.  
Some examples of HTTP methods along with code from the project are as below. (CHAT APP REST ARCHIETCTURE)

**GET:** A request made to retrieve data; for example, to fetch the history of chats.  
Example: How If might look in a chat app.  
**Endpoint:** /show messages - Gives all messages  
![image1](https://github.com/user-attachments/assets/22802158-ac27-426f-a86f-56c14c469afa)

**POST:** You make this request whenever you want to create a new set of data.  
Example: Sending a new message;  
**Endpoint:** /new message  

![image2](https://github.com/user-attachments/assets/d171eef4-2823-46fd-bae2-201eb76e4b66)



**PUT:** We use an endpoint whenever we want to make changes to existing data. One best example is the edit feature in messages after sending it.  
Example: It would have an ID or something stored with the message that we can relocate in the database and make changes.  
**Endpoint:** /messages/{messageId}

**DELETE:** We make this request whenever we want to delete a message.  
Example: Deleting an existing message.  
**Endpoint:** /messages/{messageId}

### Advantages of using REST API  
- Rest APIs are very simple and easy to understand and use them. They all follow almost the same principle when we have to build REST APIs. Just that they would give different syntax.  
- It can work with various layers such as load balancers or proxies etc.

The biggest problem with this scenario is that since it’s a chat app, it will require us to call APIs every time we want to use the function. To avoid this, we can use something better that will be efficient in the long run, i.e., GraphQL.

---

## GraphQL

GraphQL provides the client with the capability to request only the data it needs in one request. It uses a single API endpoint but enables the client to specify how the queries shall be treated.  
Now, if the chat app were to be made, endpoints would look like this:

These two basic concepts are called Queries and Mutations.  
- **Queries** fetch data, very similar to GET in REST. They can retrieve chat messages or single-user messages.  
- **Mutations**, on the other hand, are used to modify data, similar to PUT and DELETE in REST.  
- In some cases, we also have something called **Subscription**.

(GraphQL CHAT APP ARCHITECTURE)

### Example of QUERY
```graphql
Query {
  Messages {
    Id
    Message
    Sender
    Time
  }
}
```

### Example of MUTATION
```graphql
Mutation {
  SendMessage(Message: "Hey GraphQL", Sender: "Rohan Scott") {
    Id
    Message
    Sender
    Time
  }
}
```

### Example of updating a message:
```graphql
Mutation {
  updateMessage(Id: "Id", Message: "Hey GraphQL, the real here") {
    Id
    Message
    Sender
    Time
  }
}
```

### Example of deleting a message:
```graphql
Mutation {
  deleteMessage(Id: "Id") {
    Id
    Message
    Sender
    Time
  }
}
```

## GraphQL vs REST Analysis from the Above Example
- Sp, from the above example, we can clearly see that when it comes to REST, we would have to create multiple endpoints for different sets of operations. In GraphQL, we just need to create a single endpoint for all operations.
- In REST, it can lead to over-fetching and under-fetching, but in GraphQL, we can easily avoid this issue.

---

## Section 2: WebSockets for Real-time Communication

**WebSocket’s CHAT APP ARCHITECTURE** (this is an approx. answer):

1. **First:** We create a WebSocket server  
   ```javascript
   const socket = new WebSocket();
   ```

2. **Second:** Sending messages to the server. We’re going to use JSON and `stringify` here:  
   ```javascript
   socket.send(JSON.stringify({ sender: 'Rohan Scott', content: 'Hello Websocket!', messageType: 'first message' }));
   ```
   The message type can be defined using a switch so that we can state conditions like when the user is typing and stuff.

3. **Third:** Using `socket.onmessage`, we try to listen for messages from the server.

4. **Fourth:** Finally, we broadcast the messages to all the connected clients.

The way WebSockets handle real-time communication is that it allows two-way communication between a client and server, i.e., from the browser to the WebSocket server.  
From the above example, it's evident that as soon as it receives messages directly pushed to the server, later the server can instantly send the message to all connected clients.

### The key advantages of WebSockets are below:
- Connects using handshakes
- Both directions, which allow data to be sent and received at the same time.

### Reasons

|                | REST                                             | GRAPHQL                                         | WEBSOCKETS                                                   |
|----------------|--------------------------------------------------|------------------------------------------------|-------------------------------------------------------------|
| Connection Model | Each is an individual request and response, and the connection will be closed after the response is finished. | This is similar to REST but does have options for real-time updates. | Keeps the connection open to support two-way communication all the time. |
| Real-time data flows. | REST needs repeated requests, which might again be slow and inefficient | GraphQL can handle real-time updates, but initial data would still come in separate requests. | WebSockets notify the client with instantaneous updates like if it were almost there. |
| Efficiency      | REST shouldn't be very efficient in getting real-time updates simply because of repeated requests. | Presents itself much more efficiently than REST to get data but is less good for real-time updates than WebSockets. | WebSockets prove to be very efficient with real-time updates because they keep the connection always open. |

