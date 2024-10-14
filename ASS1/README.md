# The use case chosen is a Real-Time chat application.  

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


---

## Section 3: Technology Recommendation and Justification

In my opinion, I would use a combination of GraphQL + WebSockets. The main reason behind this approach is to make my app efficient and scalable. (Honestly speaking, I haven’t used both these technologies before, so using them is going to improve me.)

- **GraphQL** allows clients to precisely request what they need (user profiles, chat room details, message history) with a single query request. In this way, over-fetching, which is a common REST case of unnecessarily large amounts of data, is avoided.
  
- **WebSockets** keep an open connection alive between the client and the server, resulting in real-time updates. Such functionality is of utmost necessity, especially in any chat system where instant delivery of messages is expected by a user.

### Justification for Choosing GraphQL + WebSockets Considering Factors:

1. **Handling Complex Data**
   - **GraphQL:** Within a chat application, a user may fetch multiple types of data in a single view, such as user profile, message history, or room information. It allows us to fit the request to the actual data we need, avoiding over-fetching and under-fetching.
   - For instance, when a user opens a chat, they may need only the last 25-40 messages. With GraphQL, it's simple enough to just request those 25-40 messages and the user details in a single request to the server.
   - Especially in chat apps, where users may belong to a multitude of conversations, they can pull only the data of interest.
   - **Benefit:** Makes data fetching easier and reduces the amount of data sent.

2. **Real-Time Updates**
   - **WebSockets:** Maintain a connection open between the client and server, allowing constant two-way communication. It was made especially for real-time features, like the instant receipt of new messages, or knowing when someone is typing from the perspective of a chat app (e.g., the typing feature we have seen in Instagram, Teams, etc.).
   - **Benefit:** With it, information gets fed right in, making the application feel speedy and reactive; something that is very important in a chat environment.

3. **Scalability**
   - **GraphQL:** is very adaptable, making it capable of managing complex data efficiently by strictly calling forth data that is required. This reduces the burden on the server end.
   - The adage is that the more users, rooms, and messages there are on a chat app, the better the combination of GraphQL and WebSockets scales. GraphQL serves to reduce unnecessary data loads while WebSockets serve as a substitute for annoying polling, making it simple to scale with incoming real-time interactions.
   - **Benefits:** It works well for applications that deal with huge data or user activities since it does not slow down with growth.

4. **Ease of Use for Developers**
   - **GraphQL** simplifies API requests by reducing multiple queries into one, making for a more coherent and manageable code as the application grows.
   - **WebSockets** enable efficient real-time communication without requiring the developer to implement complex polling or continuous HTTP requests.

---

## References

1. ChatGPT. (2024). [Chatgpt.com](https://chatgpt.com/c/670a4176-e274-8003-81db-7de841479164)

2. Build software better, together. (2024). [GitHub](https://github.com/copilot)

--- 
