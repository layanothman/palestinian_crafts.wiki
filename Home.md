# Project Overview
# Palestinian Crafts Platform: 
 ### Celebrating Tradition, Building Community

**The Palestinian Crafts Platform is more than just an online marketplace — it's a vibrant community dedicated to celebrating Palestinian heritage, fostering connections between artisans and customers, and promoting the rich tradition of Palestinian crafts.**

### Project Goals:

Preservation of Heritage: At its core, the Palestinian Crafts Platform is committed to preserving and promoting traditional Palestinian crafts, ensuring that these valuable cultural treasures are passed down to future generations.

Economic Empowerment: By providing Palestinian artisans with a platform to showcase and sell their products, the platform aims to empower artisans economically and contribute to sustainable livelihoods.

Community Building: The platform serves as a hub where artisans, enthusiasts, and supporters of Palestinian crafts can come together to share ideas, collaborate on projects, and form meaningful connections.

Education and Learning: Through curated courses and educational resources, the platform seeks to educate users about Palestinian crafts, techniques, and cultural significance, empowering them to appreciate and engage with these traditions on a deeper level.


# Architecture Overview
Model-View-Controller (MVC) Architecture
The Palestinian Crafts Platform is built on the Model-View-Controller (MVC) architectural pattern, a widely adopted design pattern for developing web applications.

### Project Structure:
Model: Contains JavaScript modules defining the data schema, business logic, and database interactions.

Controller: Houses JavaScript modules defining route handlers and business logic for handling HTTP requests.

Router: Defines the application's URL routing logic, mapping incoming requests to the appropriate controller methods.

Middleware: Contains middleware functions that intercept and process incoming HTTP requests before they reach the route handlers.

Config: Stores configuration settings and environment variables used throughout the application.
![]("D:\Downloads\WhatsApp Image 2024-04-03 at 12.31.19 AM.jpeg")


### Motivation for Using MVC:
Organized Codebase: MVC provides a structured and organized approach to development, making it easier for developers to navigate and understand the codebase.

Scalability: The modular nature of MVC allows for easy scaling of the application, enabling developers to add new features or modify existing ones without disrupting other parts of the system.

Community Support: MVC is a well-established architectural pattern with extensive community support, numerous resources, and robust frameworks and libraries available for implementation.

Suitability: MVC offers a structured approach to software development, dividing responsibilities into separate components that can be managed and maintained independently. This modular design aligns well with the multifaceted nature of our project, allowing us to effectively manage complex interactions between users, data, and interfaces.

# Technology Stack
Our project leverages modern technologies to deliver a robust and scalable solution:

Node.js and Express.js: We utilize Node.js along with the Express.js framework for server-side development, enabling us to build fast and scalable web applications.

MySQL: MySQL serves as our relational database management system (RDBMS), providing robust data storage and management capabilities. It enables efficient handling of structured data and supports complex queries and transactions.

Axios: Axios is a promise-based HTTP client used for making requests to external APIs, facilitating seamless communication with remote servers.

Postman: Postman serves as our primary tool for API testing and development, offering a user-friendly interface for sending HTTP requests, inspecting responses, and debugging APIs.

Visual Studio: Visual Studio is our chosen integrated development environment (IDE) for writing and managing our Node.js application code. It offers a comprehensive set of features for code editing, debugging, and project management, enhancing our development workflow.

XAMPP (Optional): XAMPP is utilized as our local development environment, providing Apache, MySQL, and PHP services. It streamlines the setup of our development environment and enables us to work with a complete stack locally.

