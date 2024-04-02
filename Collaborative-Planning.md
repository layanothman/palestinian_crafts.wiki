* The "Collaborative Planning" feature empowers craftsmen and customers on the Palestinian Crafts platform to engage in seamless communication, project planning, and task coordination, fostering a collaborative environment conducive to creativity and productivity.


### Methods of Collaboration:

* Integrated Communication Tools

* Project Planning 

* Event Management

* Educational Courses

* Integration with YouTube API

# Integrated Communication Tools (Chat system)
It provides endpoints to manage user interactions, allowing users to:

Retrieve users sharing specific locations or interests. Initiate chats by sending messages between users.

# Project Planning 

Our platform offers robust project planning tools, allowing craftsmen to initiate, organize, and manage projects effectively. Team members can be invited, tasks assigned, deadlines set, and progress tracked, ensuring streamlined project execution.
### Functions:
* **Create Project**

 Craftsmen can initiate new crafting projects, outlining project details, objectives, requirements, and timelines.

 Method: POST

 `http://localhost:3004/addProduct`

* **Edit Project**

 Craftsmen can modify the details of existing projects, including updating project descriptions, adjusting timelines, adding or removing collaborators, and revising project objectives.

 Method: PUT

 `http://localhost:3004/updateProject`

* **Delete Project**

 Craftsmen can remove projects from the platform that are no longer active or relevant.

 Method: DELETE

 `http://localhost:3004/deleteProject`

* **List Projects**

 Customers can explore a curated list of available crafting projects on the platform, categorized by craft type, skill level, and project status.

 Method: GET

 `http://localhost:3004/project`

* **Search for Projects**

 Customers can search for specific projects based on keywords, such as project name or craftsman name.

 Method: GET

 `http://localhost:3004/project/search?searchType=projectOwner&searchTerm=Deema Hamoudeh`

 `http://localhost:3004/project/search?searchType=projectName&searchTerm=embroidery`

* **Filter Projects**

 Customers can filter the list of projects based on various criteria, including craft, type, material, group size, and status.

 Method: GET

 `http://localhost:3004/project/filter?group_size=10`
 `http://localhost:3004/project/filter?type=fabric`
 `http://localhost:3004/project/filter?crafts=embroidery`

# Event Management

This module handles event-related functionalities such as adding events, deleting events, updating events, and retrieving all events.

### Functions:

**addEvent:** Allows users to add events by providing event details such as event name, event description, location, craft, and status. It checks for existing events with the same details for the user and adds a new event to the database.
**deleteEventByNameAndUID:** Enables users to delete events by providing the event name and user ID. It deletes the event with the specified name for the given user from the database.
**updateEvent:** Allows users to update events by providing updated event details. It checks if the user is allowed to update events, verifies the existence of the event, and updates the event details in the database.
**getAllEvents: **Retrieves all events from the database and returns them as a response.


# Educational Courses
Curated educational courses cover a wide range of crafting topics, catering to diverse skill levels and interests. Craftsmen can incorporate various learning materials, including videos, tutorials, workshops, and assignments, to offer comprehensive learning experiences to customers.

### Functions:

* **Create Course:**

Allows craftsmen to create new courses on the platform.

Endpoint:` /addCourse`

Method: POST

`http://localhost:3004/addCourse`

* **Edit Course:**

 Enables craftsmen to modify existing courses.

Endpoint: `/updateCourse`

Method: PUT

`http://localhost:3004/updateCourse`

* **Delete Course:**

 Allows craftsmen to remove courses from the platform.

Parameters: Course ID.

Endpoint: `/courses/deleteCourse`

Method: DELETE

`http://localhost:3004/deleteCourse`

* **List Courses:**

Displays a list of available courses on the platform.

Endpoint: `/course`

Method: GET

`http://localhost:3004/course`

# Integration with YouTube API

Enhancing the learning journey, our platform integrates with the YouTube API, granting users access to a vast repository of craft-related content. Customers can explore tutorials, demonstrations, and inspirational videos directly within the platform, enriching their crafting knowledge and inspiring creativity.

### Functions: 

* **Search for Videos by Keywords:**

Searches YouTube for videos matching the specified keywords.

Method: GET

`http://localhost:3004/searchVideos/embroidery`

* **Find Video by ID:**

Retrieves details about a specific video on YouTube based on its unique ID

Method: GET

`http://localhost:3004/videos/2ATJuHN-C9A`


