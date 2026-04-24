# Smart Campus API - 5COSC022W Coursework

## API Overview

This is a RESTful API built using JAX-RS (Jersey) for managing Rooms and Sensors across a Smart Campus. 
The API follows REST principles and is built with an embedded Grizzly HTTP server.
 All data is stored in-memory using ConcurrentHashMap data structures.

### Resource Hierarchy
```
/api/v1
├── /rooms
│   ├── GET    - List all rooms
│   ├── POST   - Create a room
│   ├── GET    /{roomId} - Get a specific room
│   └── DELETE /{roomId} - Delete a room (only if no sensors)
└── /sensors
    ├── GET    - List all sensors (optional ?type= filter)
    ├── POST   - Register a new sensor
    ├── GET    /{sensorId} - Get a specific sensor
    ├── DELETE /{sensorId} - Delete a sensor
    └── /{sensorId}/readings
        ├── GET  - Get all readings for a sensor
        └── POST - Add a new reading for a sensor
```

### Technology Stack
- **Java** - Programming language
- **JAX-RS** - Standard specification for building REST APIs in Java
- **Jersey** - JAX-RS implementation
- **Grizzly** - Embedded HTTP server
- **Jackson** - JSON serialization/deserialization
- **Maven** - Build tool and dependency management

---

## How to Build and Run

### Prerequisites
- Java 17 or higher
- Apache Maven 3.9+

### Step 1 - Clone the repository
```bash
git clone https://github.com/anadichiransa/Smart-Campus-API.git
cd Smart-Campus-API
```

### Step 2 - Build the project
```bash
mvn clean install -DskipTests
```

### Step 3 - Run the server
```bash
mvn exec:java -Dexec.mainClass="com.smartcampus.Main"
```

### Step 4 - Access the API
```
http://localhost:8080/api/v1
```

You should see:
```json
{
    "version": "1.0",
    "name": "Smart Campus API",
    "contact": "admin@smartcampus.ac.uk",
    "resources": {
        "rooms": "/api/v1/rooms",
        "sensors": "/api/v1/sensors"
    }
}
```

---

## Sample curl Commands

**1. Get API Discovery Info:**
```bash
curl -X GET http://localhost:8080/api/v1
```

**2. Create a Room:**
```bash
curl -X POST http://localhost:8080/api/v1/rooms -H "Content-Type: application/json" -d "{\"id\":\"LIB-301\",\"name\":\"Library Quiet Study\",\"capacity\":50}"
```

**3. Create a Sensor:**
```bash
curl -X POST http://localhost:8080/api/v1/sensors -H "Content-Type: application/json" -d "{\"id\":\"TEMP-001\",\"type\":\"Temperature\",\"status\":\"ACTIVE\",\"currentValue\":22.5,\"roomId\":\"LIB-301\"}"
```

**4. Add a Sensor Reading:**
```bash
curl -X POST http://localhost:8080/api/v1/sensors/TEMP-001/readings -H "Content-Type: application/json" -d "{\"value\":23.5}"
```

**5. Get All Sensors filtered by type:**
```bash
curl -X GET "http://localhost:8080/api/v1/sensors?type=Temperature"
```

**6. Get all readings for a sensor:**
```bash
curl -X GET http://localhost:8080/api/v1/sensors/TEMP-001/readings
```

**7. Try to delete a Room that has sensors (returns 409 Conflict):**
```bash
curl -X DELETE http://localhost:8080/api/v1/rooms/LIB-301
```

---

## Report - Answers to Questions

### Part 1 - Service Architecture & Setup

**Q: In your report, explain the default lifecycle of a JAX-RS Resource class. Is a new instance instantiated for every incoming request, or does the runtime treat it as a singleton? Elaborate on how this architectural decision impacts the way you manage and synchronize your in-memory data structures (maps/lists) to prevent data loss or race conditions.**

Following the "per-request" lifecycle, JAX-RS creates a new instances of resource class for every incoming HTTP request.
 For each request, instance variables inside the resource class are created fresh for each request and can't be used to store shared data between requests.
 In order to handle this architecture correctly, all shared in memory data must be stored outside the resource class in a separate singleton.
 Therefore I have used "DataStore" singleton class using ConcurrentHashMap (As multiple requests can arrive simultaneously and provides thread-safe operations to prevent race conditions) to store rooms, sensors, and readings.

---

**Q: Why is the provision of "Hypermedia" (links and navigation within responses) considered a hallmark of advanced RESTful design (HATEOAS)? How does this approach benefit client developers compared to static documentation?**

HATEOAS or Hypermedia as the Engine of Application State means API responses will return related resources as well as available actions rather than just returning some data. 
This mechanism allows clients to navigate the whole API dynamically without needing to hardcode URLs.
 As an example, if a client receives a room object, could also receive the links to specific sensors in that room as well. 
As server can change its URL structure without breaking clients, this reduces the coupling between client and server also makes the API self documenting.

---

### Part 2 - Room Management

**Q: When returning a list of rooms, what are the implications of returning only IDs versus returning the full room objects? Consider network bandwidth and client side processing.**

The best approach whether returning only IDs versus returning the full room objects will depend on the use case. 
As the response payload is smaller when returning only the IDs is more bandwidth-efficient. 
However, in this client must make additional request to fetch details for each room and on the other hand this will increase the number of HTTP round trips.
 Eventhough returning full room objects in one response is less efficient in term of payload size, it will reduce the number of requests needed.

---

**Q: Is the DELETE operation idempotent in your implementation? Provide a detailed justification by describing what happens if a client mistakenly sends the exact same DELETE request for a room multiple times.**

Yes, the delete operation is idempotent in this implementation. 
In this API, the first delete request on a room that exits without sensors will successfully delete it and returns 204 no content.
 If the same deleting request is sent again, as the room does not exist the API returns a 404 not found response.

---

### Part 3 - Sensor Operations & Linking

**Q: We explicitly use the @Consumes (MediaType.APPLICATION_JSON) annotation on the POST method. Explain the technical consequences if a client attempts to send data in a different format, such as text/plain or application/xml. How does JAX-RS handle this mismatch?**

As we are using JAX-RS, it will automatically reject the request before it even reaches the resource method and the framework will return HTTP 415 Unsupported Media Type response. During the runtime JAX-RS checks the Content-Type header of the incoming request with the media type declared in the @Consumes annotation. If that two does not match, the request reject immediately and no application code will be executed.

---

**Q: You implemented this filtering using @QueryParam. Contrast this with an alternative design where the type is part of the URL path (e.g., /api/v1/sensors/type/CO2). Why is the query parameter approach generally considered superior for filtering and searching collections?**

Path parameters like /sensors/type/CO2 implies that "type: co2" is a distinct resource with its own identity, which is not accurate. 
Query parameters make it clear that not the base resource but it is just a filter applied to it.
 This approach is more flexible and allows multiple filters to be combined easily.

---

### Part 4 - Deep Nesting with Sub-Resources

**Q: Discuss the architectural benefits of the Sub-Resource Locator pattern. How does delegating logic to separate classes help manage complexity in large APIs compared to defining every nested path (e.g., sensors/{id}/readings/{rid}) in one massive controller class?**

In this application I have used SensorResource delegates /sensors/{sensorId}/readings to SensorReadingResource because of several benefits. 
It improves separation of concerns by keeping each class focused on one responsibility and also codebase more maintainable as adding new functionality to reading does not require modifying the sensor class. 
As each class is smaller and easier to understand, it improves the readability. In large APIs with many nested resources, having everything in one massive controller class would make it extremely difficult to maintain and test.

---

### Part 5 - Advanced Error Handling, Exception Mapping & Logging

**Q: Why is HTTP 422 often considered more semantically accurate than a standard 404 when the issue is a missing reference inside a valid JSON payload?**

A 404 not found response means the requested URL endpoint does not exist. 422 unprocessable entity means the server understands the request format and the endpoint exist but cannot process the request due to a semantic error in the data. (problem is not with the URL but the content of the request). It tells the client that the request was well formed but contained invalid references rather than giving 404 not found error.

---

**Q: From a cybersecurity standpoint, explain the risks associated with exposing internal Java stack traces to external API consumers. What specific information could an attacker gather from such a trace?**

Stack traces reveal the internal package structure and the class names of the application.
 This helps the attackers to understand the codebase and identify their potential target from that they can expose the versions of libraries and frameworks being used, then look up for the vulnerabilities for those specific versions.
 Stack traces can also reveal file paths on the server, database query structures and internal logic flow all of which give attackers valuable information to plan a target.

---

**Q: Why is it advantageous to use JAX-RS filters for cross-cutting concerns like logging, rather than manually inserting Logger.info() statements inside every single resource method?**

Using JAX-RS filters for cross-cutting concerns like logging follows the principle of separation of concerns.
 If logging statements were manually inserted in to every resource method, the logging logic will be duplicated across dozens of methods and eventually it makes harder to maintain.
 If there is need to change the logging format, every method would needed to be updated. Filters apply automatically to every request and response without modifying the any resource class. This approach makes the resources classes cleaner and more focused on their actual business logic rather than infrastructure concerns like logging.