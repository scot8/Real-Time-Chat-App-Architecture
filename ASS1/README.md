# The use case chosen is a Real-Time chat application.  
This reason for choosing the Chat application is that I have built an AI powdered (model from internet) Web-based chat app not just I have built multiple backend API’s in Spring Boot and NodeJS.

### Section 1: REST and GraphQL for Data Requests and Updates  
REST (Representational State Transfer) is a commonly used approach for API structure, where the available resources (data) are operated upon through different HTTP methods.  
Some examples of HTTP methods along with code from the project are as below. (CHAT APP REST ARCHIETCTURE)

**GET:** A request made to retrieve data; for example, to fetch the history of chats.  
Example: How If might look in a chat app.  
**Endpoint:** /show messages - Gives all messages  
**INSERT IMAGE 1 HERE**

**POST:** You make this request whenever you want to create a new set of data.  
Example: Sending a new message;  
**Endpoint:** /new message  
**INSERT IMAGE 1 HERE**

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
