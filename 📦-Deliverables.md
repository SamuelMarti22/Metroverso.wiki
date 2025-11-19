# Deliverables

1. [Deliverable 1: Project definition and Software Requirements Specification](#deliverable-1-project-definition-and-software-requirements-specification)
2. [Deliverable 2: Solution design and Functionality preview](#deliverable-2-solution-design-and-functionality-preview)
3. [Deliverable 3: MVP](#deliverable-3-mvp)
4. [Deliverable 4: MVP + Documentation](#deliverable-4-mvp--documentation)

---

<details>
  <summary>Deliverable 1: Project definition and Software Requirements Specification</summary>

## Deliverable 1: Project definition and Software Requirements Specification

### 1. Introduction

#### 1.1 Product Perspective

MetroVerso is a standalone web application focused on improving the user experience of the Medellín Metro system by providing route planning and station information. Although it currently functions independently, it is conceptually part of a broader transportation information ecosystem. In future iterations, it could integrate with existing transit data platforms or city mobility systems to enhance its features.

At this stage, MetroVerso is not embedded in a larger system, and it does not depend on external components to function. All required functionalities are self-contained within the system. However, the system has been designed with modularity in mind, allowing for future connections through defined system interfaces, should integration with larger systems become necessary.

<details>
  <summary>System Interfaces</summary>
The system is being developed with the potential to interact with external geographic or transit data sources. Interfaces can be added to support such connections if needed, without affecting the core structure of the application.
</details>

<details>
  <summary>User Interfaces</summary>
The user interacts with MetroVerso through a graphical web interface. The application presents a map-based view (leveraging tools like Mapbox), with visual markers for metro stations, possible routes, and other related data. Interactions include selecting origin and destination stations, viewing route suggestions, and accessing station details.
</details>

<details>
  <summary>Hardware Interfaces</summary>
No specific hardware dependencies exist. The system is designed to run on any device with a modern web browser and internet access.
</details>

<details>
  <summary>Software Interfaces</summary>
The system uses third-party libraries and tools for mapping and spatial calculations. For example, libraries like Mapbox and Turf.js may be used to render maps and calculate routes. It is built using Django and follows the MVT (Model-View-Template) architecture.
</details>

<details>
  <summary>Communications Interfaces</summary>
The application communicates via standard web protocols (e.g., HTTP/HTTPS). Data exchange between client and server follows typical request-response cycles.
</details>

<details>
  <summary>Memory Constraints</summary>
The application is lightweight and does not require significant memory or processing power. It is designed to function efficiently in standard web browsers without extensive resource usage.
</details>

<details>
  <summary>Operations</summary>
The software is deployed as a web application and is accessed via browser. Installation is not required on client devices.
</details>

<details>
  <summary>Site Adaptation Requirements</summary>
The system does not currently require any specific configuration based on geographic location or hardware setup. All users access the same version of the application regardless of location.
</details>

#### 1.2 Product functions

MetroVerso will offer the following main functionalities:

- Route Planning: Allows users to select a departure and arrival station and receive the optimal route within the Medellín Metro system, including transfers if necessary.

- Station Information: Displays key data for each station such as schedules, connections, available services, and accessibility options.

- Interactive Map: A visual and intuitive map showing the Metro network with its lines, routes, and stations, allowing navigation by clicking or searching by name.

- Basic Accessibility: The interface considers contrast, readability, and simple navigation, with the possibility to expand accessibility features in future versions.

#### 1.3 User Characteristics

The target users of MetroVerso include:

- Frequent users of the Medellín Metro system, such as students, workers, tourists, and general citizens.

- Varied educational backgrounds, ranging from users with basic education to those with technical or professional training.

- Diverse digital literacy levels, from users with minimal experience using technology to more advanced users.

- Accessibility considerations, as some users may have visual or motor impairments. While the initial version of the system addresses general accessibility principles, future updates aim to enhance support for users with disabilities.

- Potential multilingual needs, considering Medellín is a tourist destination, future versions could include support for multiple languages.

#### 1.4 Limitations
Although MetroVerso is designed to be a robust and user-friendly application, there are certain limitations that may affect its full functionality or scalability in specific contexts. These limitations should be considered during the development and future enhancement of the system:

<details>
  <summary>Regulatory policies</summary>
The system must comply with local data protection regulations (e.g., Colombia’s Law 1581 of 2012) if personal or sensitive user data is collected in the future.
</details>

<details>
  <summary>Hardware limitations</summary>
 No special hardware is required; however, performance may vary on older or low-spec mobile devices.
</details>


<details>
  <summary>Interfaces to other applications</summary>
The current version does not integrate with external APIs, but it is designed to allow future integration with open data platforms such as those from the Metropolitan Area or SITVA.
</details>


<details>
  <summary>Parallel operation</summary>
 Not currently considered.
</details>

<details>
  <summary>Audit functions</summary>
 Not required at this stage, though these may be implemented in future if user data management becomes necessary.
</details>

<details>
  <summary>Control functions</summary>
 No external supervision or control mechanisms are needed.
</details>

<details>
  <summary>Signal handshake protocols</summary>
 Not applicable, as the system is not based on physical-level communication protocols.
</details>

<details>
  <summary>Quality requirements</summary>
 The system aims to provide high availability, low response times, and a smooth user experience.
</details>

<details>
  <summary>Criticality of the application</summary>
 While MetroVerso is not a mission-critical system, it supports users' daily mobility needs. Therefore, the system is expected to be reasonably reliable and consistently available.
</details>

<details>
  <summary>Safety and security considerations</summary>
Security is limited to front-end protection in the current version. If authentication or personal data handling is added later, HTTPS and access control protocols will be required.
</details>

<details>
  <summary>Physical/mental considerations</summary>
The interface is designed to be intuitive and low in cognitive load, making it accessible for older adults or users with attention difficulties.
</details>

### 2. References:

#### 2.1 Problem
The Metro system is the main mode of public transportation in the city of Medellín. However, many of its users face difficulties moving efficiently, especially when they are far from the main lines. This situation is largely due to a lack of knowledge about routes, stations, and complementary services such as feeder buses, integrated buses, and trams, which leads to delays, frustration, and obstacles in reaching their destinations.

In order to justify the need for our project, a survey was conducted among 31 users about their experiences using the Metro system in Medellín, from which we obtained, among 
others, the following results:

<img width="747" height="380" alt="image" src="https://github.com/user-attachments/assets/dee20f86-9ee3-42cc-ac2b-d06d09e95989" />

<img width="751" height="366" alt="image" src="https://github.com/user-attachments/assets/9c741bf1-3a2d-4a66-8b6e-e3d3e8283ba5" />

The responses obtained demonstrate a real problem regarding the lack of awareness of nearby stations, optimal routes, and transfers within the Metro system. Based on these findings, we sought to develop a web application that would help users better plan their journeys, reducing travel time and errors. We also provide a link to the survey results as additional material: 

https://docs.google.com/forms/d/15rMB7u0e6HkfRfVn3wGmyWkFxiD-dTQLFWiKcsoGMsg/edit#question=1795873116&field=44529885 

#### 2.2 Comparatives
Apps like Google Maps and Moovit provide general transit directions, but they fall short in the context of Medellín’s Metro system:
<br>
- Not specialized in the Metro network of Medellín.
<br>
- Limited integration of complementary services like feeder buses and trams.
<br>
- Lack of local context, which affects route accuracy and usability.
<br>
Our application is specifically designed for the Medellín Metro, offering integrated, context-aware navigation that improves user experience and decision-making.

#### 2.3 Platforms
The system will be developed as a responsive web application, ensuring accessibility from:
<br>
- Desktop computers
- Mobile devices (smartphones and tablets)
It will take advantage of geolocation capabilities available on supported devices to provide location-aware features and improve navigation within the metro system.

#### 2.4 Data Input and Output
Input: Starting point on the map, destination point on the map (at the code level, these are coordinates)
Output: Best route to get from the starting point to the destination via the Metro system.
<br>
Example of system input/output flow:

1. Input: The user selects on the map:
- Starting point: Universidad EAFIT
- Destination point: Placita de Flores

2. The system converts these addresses to coordinates:
- Start: (-34.6037, -58.3816)
- Destination: (-34.6156, -58.4336)

3.  Intermediate exit: The system displays the 3 stations closest to the starting point:
    1. Aguacatala Station – 300 m
    2. Ayurá Station – 450 m
    3. Poblado Station – 600 m

4. The user selects Station A.

5. Final exit:
The optimal route from Station A to the destination point is displayed on the map with step-by-step directions.

#### 2.5 Main Technologies
| #  | Source | Short note |
|----|--------------------------------|--------------------------------------------------|
| 1  | **Python** – [python.org](https://www.python.org) | General-purpose programming language |
| 2  | **JavaScript** – [developer.mozilla.org](https://developer.mozilla.org) | Main programming language for web development |
| 3  | **Django** – [docs.djangoproject.com](https://docs.djangoproject.com) | Python web framework for backend development |
| 4  | **MVT (Model–View–Template)** – [docs.djangoproject.com](https://docs.djangoproject.com/en/stable/misc/design-philosophies/#model-view-template) | Architectural pattern used by Django |
| 5  | **SCRUM** – [scrum.org](https://www.scrum.org) | Agile methodology for project management |
| 6  | **Bootstrap** – [getbootstrap.com](https://getbootstrap.com) | Front-end framework for responsive UI design |

#### 2.6 Specific Technologies
| #  | Source | Short note |
|----|--------------------------------|--------------------------------------------------|
| 1  | **Monolith** – [Wikipedia](https://en.wikipedia.org/wiki/Monolithic_application) | Architecture chosen for the system development |
| 2  | **D3.js** – [d3js.org](https://d3js.org) | JavaScript library for data visualization, applied to the map |
| 3  | **turf.js** – [turfjs.org](https://turfjs.org) | Specialized library for geospatial analysis |
| 4  | **Mapbox API** – [mapbox.com](https://www.mapbox.com) | Service for interactive maps and geographic visualization |
| 5  | **AWS (for database)** – [aws.amazon.com](https://aws.amazon.com) | Cloud service for project data storage |


### 3. Specific requirements

#### 3.1 Functions

| ID   | Requirement (exact wording) | Priority |
|------|-----------------------------|----------|
| FR01 |  IF the user selects origin and destination points, THEN THE system SHALL PROVIDE the user WITH THE ABILITY TO visualize the selected points on THE map. | Must |
| FR02 | THE system SHALL PROVIDE the user WITH THE ABILITY TO view an interactive map of Medellín that is visible, navigable, and loads correctly.| Must |
| FR03 | IF the destination point is not a metro system station,THEN THE system SHALL add the nearest station to the routing BETWEEN the origin AND destination points. | Must |
| FR04 | IF the user selects an origin point and a destination point, THEN THE system SHALL connect the corresponding nodes starting from the origin point towards the destination point.| Must |
| FR05 | IF a transfer is required when calculating the route BETWEEN the selected stations AND the transfer stations, THE system SHALL display it to the user. | Must |
| FR06 | THE system SHALL identify the station in which the user must make the transfer. | Must |
| FR07 | THE system SHALL PROVIDE the user WITH THE ABILITY TO access information on how to make the transfer in a clear and intuitive manner to guide them.| Must |
| FR08 | IF selecting a route involves more than one transfer, THEN THE system SHALL display all transfer stations in order. | Must |
| FR09 | THE system SHALL identify the user using GPS to monitor real-time movement ON the map. | Must |
| FR10 | THE system SHALL PROVIDE the user WITH THE ABILITY TO select one station out of THE three closest stations. | Must |
| FR11 | THE system SHALL calculate the three nearest stations based on the user's location. | Must |
| FR12 | THE system SHALL validate that the added location is within the range defined on the map. | Must |
| FR13 | THE system SHALL notify the user IF AND ONLY IF the added location fails validation. | Must |
| FR14 | THE system SHALL PROVIDE the user WITH THE ABILITY TO add the destination location. | Must |
| FR15 | THE system SHALL identify a point on the map by interpreting a user-provided input in the form of coordinates. | Must |
| FR16 | THE system SHALL display the stations and routes of the Medellín Metro system organized as interconnected nodes, ensuring their location accuracy is within ±10 meters. | Must |
| FR17 | IF the user accesses the search functionality, THEN THE system SHOULD PROVIDE the user WITH THE ABILITY TO input the name of a station and return matching station names from the internal database within 2 seconds. | Should |
| FR18 | THE system SHOULD collect the times between stations using the nodes. | Should |
| FR19 | THE system SHOULD calculate the total travel time based on the collection of times BETWEEN the origin station AND the destination station. | Should |
| FR20 | THE system SHOULD calculate the trip value from the selected service value. | Should |
| FR21 | THE system SHOULD display the calculated value. | Should |
| FR22 | IF the Metro system is operating, THEN THE system SHOULD inform the user by displaying the status as “Operating.” | Should |
| FR23 | THE system SHOULD determine whether the user can reach all stations by comparing the estimated travel time with the current time. | Should |
| FR24 |IF the user is unable to reach their destination near closing time, THEN THE system SHALL display an alert notification to the user.| Should |
| FR25 | THE system SHOULD display the opening and closing times from the metro system stations. | Should |
| FR26 | THE system SHOULD display to the user the services offered by each station. | Should |
| FR27 | IF the user presses the "Start Trip" button, THEN THE system SHOULD determine whether the user can reach the selected destination on time.| Should |
| FR28 | IF the user arrives at the destination station, THEN THE system SHOULD record both the trip start time and the exact arrival time in the database| Should |
| FR29 | THE system SHOULD recognize the generated route. | Should |
| FR30 | THE system COULD identify the available routes BETWEEN an origin station AND a destination station to show all possible options to the user. | Could |
| FR31 | THE system COULD evaluate each route using a weighting algorithm to assess its suitability from different criteria.| Could |
| FR32 | THE system COULD recommend the route with the fewest transfers among the available options to minimize the number of line changes. | Could |
| FR33 | THE system COULD recommend the route with the lowest estimated cost among the alternatives to optimize the user's expenses. | Could |
| FR34 | THE system COULD recommend the route with the shortest estimated travel time to reduce the total duration from the journey. | Could |
| FR35 | THE system COULD calculate the remaining distance to the destination station when the user is moving along the route. | Could |
| FR36 | IF the distance is less than 20 meters, THEN the system COULD send a proximity notification to alert the user of arrival. | Could |


#### 3.2 Usability requirements
| ID   | Requirement (exact wording) | Priority |
|------|-----------------------------|----------|
| UR01 | THE system SHOULD display a visible option to select the language.  | Should |
| UR02 | THE interface SHOULD allow the user to choose BETWEEN at least two options: English AND Spanish to customize the user experience. | Should |
| UR03 | THE system SHOULD store the language selection locally to prevent the user from having to reselect it in future uses. | Should |
| UR04 | THE user interface SHOULD update immediately or after reloading to display the texts in the selected language. | Should |
| UR05 | The system SHOULD provide all visible interface elements (buttons, titles, menus, messages, etc.) WITH THE ABILITY TO be available in both English and Spanish to ensure consistency in language switching. | Should |
| UR06 | IF the user has not selected a language previously,THEN THE system SHOULD display a default language (e.g., Spanish) to ensure a functional default experience. | Should |

#### 3.3 Logical database requirements

<table border="1" cellspacing="0" cellpadding="6">
  <thead>
    <tr>
      <th>DBR ID</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>DBR01</td>
      <td>THE system SHOULD BE ABLE TO save each station on the route TOWARDS a database.</td>
    </tr>
    <tr>
      <td>DBR02</td>
      <td>THE system SHOULD recognize the most frequented stations according to the number of times they are repeated in the different routes created for users.</td>
    </tr>
    <tr>
      <td>DBR03</td>
      <td>THE system SHOULD BE ABLE TO store all trip records TOWARDS a database.</td>
    </tr>
    <tr>
      <td>DBR04</td>
      <td>THE system SHOULD group similar trips (same route) to analyze them collectively.</td>
    </tr>
    <tr>
      <td>DBR05</td>
      <td>THE system COULD BE ABLE TO store the routes entered by the user TOWARDS a database to keep a search history.
</td>
    </tr>
    <tr>
      <td>DBR06</td>
      <td>THE system COULD BE ABLE TO retrieve previously entered routes for a user FROM the database to allow later access.</td>
    </tr>
    <tr>
      <td>DBR07</td>
      <td>THE system COULD display the last three routes entered by the user to provide quick access to the most recent routes.</td>
    </tr>
  </tbody>
</table>


#### 3.4 Constraints

<table border="1" cellspacing="0" cellpadding="6">
  <thead>
    <tr>
      <th>DC ID</th>
      <th>Description</th>
      <th>Technical Notes / Recommendations</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>DC-01</td>
      <td>THE website SHALL use Mapbox as the only basemap provider, WITH validation criteria of a maximum of 50,000 map loads per month in the free plan.</td>
      <td>Implement API key security, monitor map load usage via Mapbox dashboard, set usage alerts.</td>
    </tr>
    <tr>
      <td>DC-02</td>
      <td>Turf.js version 3.2.x SHALL provide required functions that are not available in other versions.</td>
      <td>Lock version in package.json; verify compatibility with Mapbox GL JS.</td>
    </tr>
    <tr>
      <td>DC-03</td>
      <td>AFTER the deployment location is defined, THE project SHALL be deployed from Colombia to a server, with the Django (PostgreSQL) database hosted on the same server to reduce latency.</td>
      <td>Consider hosting on a local Colombian provider or edge location; ensure server is optimized for PostgreSQL.</td>
    </tr>
    <tr>
      <td>DC-04</td>
      <td>IF precise location data is required for routing,THEN THE system SHALL STORE it</td>
      <td>Implement data retention policies; use anonymization techniques; schedule automatic deletion jobs.</td>
    </tr>
    <tr>
      <td>DC-05</td>
      <td>IF connectivity is lost, THEN THE website SHALL operate offline by storing the last route and station data in local storage and syncing when connectivity is restored.</td>
      <td>Use IndexedDB or LocalStorage; implement service workers for offline mode.</td>
    </tr>
    <tr>
      <td>DC-06</td>
      <td>THE website SHALL be fully usable on both mobile devices and desktop computers with optimal performance on both.</td>
      <td>Apply responsive design; test on multiple devices; ensure performance optimization.</td>
    </tr>
  </tbody>
</table>


### 4. Video
In this video, we introduce the people behind Metroverso and share how this project was born to transform the experience of traveling on the Medellín Metro.
https://drive.google.com/file/d/1C-ZYijTa9JiRgdhWQ7E5nCpq2LCB4QHu/view?usp=sharing

### 5. Project management 

| Name | What should we continue to do (best practices)? | What should we start doing (process improvements)? | What should we stop doing (process problems and bottlenecks)? |
|------|-------------------------------------------------|----------------------------------------------------|---------------------------------------------------------------|
| David Alejandro Gutiérrez Leal |We should continue with clear communication, well-structured weekly meetings, and effective task division. The mutual support and collaborative approach have kept us organized, productive, and aligned as a team.  | We should start checking and joining our work in smaller steps. This will help keep everything aligned, avoid last-minute problems, and let each person work more on their own. | We should stop delaying integration until the last stages. The sooner we combine our work, the easier it will be to spot issues and keep the project moving smoothly. |
| Johan Samuel Rico Nivia | We should continue maintaining good communication and dividing the requirements clearly. Our weekly meetings have been very effective. | We should start integrating our work more frequently, ideally every time we achieve a significant progress on a task. This will help keep the project synchronized and detect issues earlier. | We should stop working on separate branches until the very end. Instead, we should use the main branch more frequently to ensure the project stays synchronized and to see how everything is coming together. |
| Laura Andrea Castrillón Fajardo | I would like to maintain the group’s current communication and work rhythm, as well as the weekly meetings, which have been productive. I also appreciate the division of tasks in the wiki and the team’s punctuality in completing them (after learning the importance of documenting them). | I would like us to improve how functionalities are integrated during development, as it can sometimes be complex. We should also approach requirements in a way that avoids long waits for dependencies, ensuring that one person can handle a complete set of related requirements. | We should stop keeping the code so separated out of fear of breaking the main branch or making it look “messy.” |
| Laura Restrepo Berrio |We should continue with the good communication we’ve maintained, as well as the weekly meetings that have helped us stay aligned. I also appreciate the collaborative way of approaching problems and supporting each other when tasks get complex.  |We should start integrating functionalities more frequently during development, instead of leaving integration to the very end. This will allow us to detect issues earlier and ensure that dependencies between tasks don’t slow down the process.  |  We should avoid working in isolation on separate branches for too long, as this has negatively impacted integration. It’s better to integrate with more confidence and communication so we can move faster and detect problems early.|
| Samuel Martínez Arteaga |I really liked the communication, the weekly sessions and the way we are working, in constant communication and mutual support.|We should start separating functions better, trying to make sure that one person's work doesn't depend so much on another's. We should also start updating the mainframe more frequently.|Start updating the main more, without so much fear of breaking things, but rather have a little more communication to put that fear aside, and start implementing the functionalities more quickly and efficiently.|

</details>

<details>
  <summary>Deliverable 2: Project definition and Software Requirements Specification</summary>

## Deliverable 2: Project definition and Software Requirements Specification

### 1. Architecture & Data

#### 1.1 Deployment Diagram

<img width="1539" height="769" alt="imagen" src="https://github.com/user-attachments/assets/c6afe9af-dba6-4e58-9ce1-0015fd30567e" />

#### 1.2 Component Diagram
The MetroversoApp component centralizes the management of the application’s main functionalities, encompassing the user interface, route processing, and data management.

- The user interface: includes accessibility options such as language change and persistence, as well as the display of real-time information (interactive maps, notifications, schedules, and operational status).

- The system functionalities: allow the calculation of optimal routes, display of travel times, recommendation of alternatives, validation of locations through GPS, and sending of notifications related to proximity or station closures.

- The data management: ensures the storage and retrieval of relevant information such as generated routes, frequently used stations, search history, and services available at each station.

In this way, all requirements (functional, user, and database) are integrated into a single component, since they depend on each other to provide a consistent and efficient user experience.

<img width="1920" height="750" alt="image" src="https://github.com/user-attachments/assets/b81c744c-f218-4e03-a77e-c2d82642e779" />

#### 1.3  Data Model

<img width="1291" height="705" alt="imagen" src="https://github.com/user-attachments/assets/1e115228-3802-4b20-b77a-70894828d6cd" />

### 2.  Mockups

#### Languaje selection (UR01–UR06):

<img width="1713" height="600" alt="image" src="https://github.com/user-attachments/assets/6a273c27-ac04-421f-b1b5-40aca6628fe0" />
<img width="1707" height="605" alt="image" src="https://github.com/user-attachments/assets/e8ac1b4f-d488-46eb-8900-413cb0eacaaf" />
<img width="1720" height="613" alt="image" src="https://github.com/user-attachments/assets/f74e3e2d-4df0-4ee8-ae9f-d7b63603cb97" />

#### Map and route display (FR04, FR16, FR29):
<img width="1706" height="615" alt="image" src="https://github.com/user-attachments/assets/b0f077b2-ca04-4f5e-81ed-4980637f81c0" />
<img width="1705" height="616" alt="image" src="https://github.com/user-attachments/assets/4f72727e-9636-4adc-8d0d-9e6ca90ab1cd" />
<img width="1606" height="672" alt="image" src="https://github.com/user-attachments/assets/c844a26c-4630-47ba-80f5-55da6721fbe2" />

#### Schedules and operating status (FR22, FR25):
<img width="1710" height="613" alt="image" src="https://github.com/user-attachments/assets/08dd5c50-723d-443a-b9d5-7b80ef7d60b5" />
<img width="1707" height="614" alt="image" src="https://github.com/user-attachments/assets/c663f8da-6aa4-4e98-8a95-c7ca5a90ee57" />

#### Travel time calculation (FR18, FR19, FR27):
<img width="1789" height="673" alt="image" src="https://github.com/user-attachments/assets/3da20c88-c4c2-4391-9fe0-d253593c82b4" />
<img width="1606" height="672" alt="image" src="https://github.com/user-attachments/assets/e3b82b69-6812-4ff3-be5f-ee740badd8aa" />

#### Preventive door closure alert (FR23, FR24):
<img width="1789" height="673" alt="image" src="https://github.com/user-attachments/assets/a49a13ba-ba17-407c-b7a2-746b1bb6a0cf" />

### 4. Video

https://drive.google.com/file/d/1Z_GT3sTOu2riactQKTEN7OpNk_R4FNGx/view?usp=sharing 

</details>

<details>
  <summary>Deliverable 3: MVP</summary>

## Deliverable 3: MVP

### 1. Architecture & Data

#### 1.1 Deployment Diagram

![Imagen de WhatsApp 2025-10-15 a las 22 48 58_1ee0245e](https://github.com/user-attachments/assets/09412cea-2899-4b10-85dd-001b370b388f)

**Changes made from the previous diagram:**

* _**Added new tables:**_ auth_user, BlogPost, PointOfInterest, and StationService to the SQLite database.

* Added the copy library to the project environment.

* Included the new external component TomTom in the client layer.

* Maintained HTML connections between client and server.

* Updated structure to explicitly display execution environments and internal project dependencies.

#### 1.2 Component Diagram
<img width="1910" height="941" alt="Component Diagram" src="https://github.com/user-attachments/assets/3e8a0946-eb53-485b-a0cc-33985c55f9de" />

Link to the miro for greater clarity https://miro.com/app/board/uXjVJOkFCqI=/?share_link_id=972159236972

The component diagram shows the modular structure of the MetroVersoApp system, highlighting the dependencies between different project modules.
During this sprint, the core architecture was preserved while new functional requirements were integrated to handle blog posts, points of interest, and station services.

#### 1.3  Data Model

<img width="1789" height="673" alt="Diagrama ER de DBMS (notación UML)" src="https://github.com/user-attachments/assets/9dd36efb-4ee9-4f9d-bb6d-83858a08cd84" />




**Changes made from the previous model:**

* _**New auth_User table:**_ handles authentication with credentials, status, and registration dates, integrated with Django’s user system.

* _**New BlogPost table:**_ stores posts of type route or comment, linked to users and shared routes.

* _**New PointOfInterest table:**_ stores data about locations near stations, classified by category and distance.

* _**New StationService table:**_ manages services at each station (type, description, hours, floor, notes).

* Added time fields (start_time, end_time) to the Route table to record travel duration.

* Expanded the perfil field in User to include values such as Frecuente, AdultoMayor, Estudiantil, PcD.

* All foreign key relationships were adjusted to ensure referential integrity between users, routes, and stations.

### 2. Corporate Image

#### Logo

<img width="300" alt="image" src="https://github.com/user-attachments/assets/d8d51e3b-689f-44f8-92cc-37cc866a8455" />

#### Slogan

_'Cada ruta tiene una historia, y la tuya comienza con Metroverso'_

_'Every route has a story, and yours begins with Metroverso'_

#### Color Palette

<img width="700" alt="image" src="https://github.com/user-attachments/assets/8c6e32d2-28e4-46b1-a8bb-60a015f3fa14" />

- #0F1B26
- #194159
- #4189A6
- #68A672
- #F2EDE4

#### Integration of Brand Identity

The integration of the brand identity can be observed in the interface through the use of the color palette.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/82cd8fbc-9535-48c4-be5a-3b517ba683b4" />


### 4. Video

https://www.youtube.com/watch?v=Z93bzf61onw

</details>

## Deliverable 4: MVP + Documentation

### 1. Project requirements

| Requirement identifier | Requirement Description | Developed (Yes / No) | Sprint |
|------------------------|--------------------------|----------------------|---------|
| FR01 | IF the user selects origin and destination points, THEN THE system SHALL PROVIDE the user WITH THE ABILITY TO visualize the selected points on THE map. | Yes | Sprint 1 |
| FR02 | THE system SHALL PROVIDE the user WITH THE ABILITY TO view an interactive map of Medellín that is visible, navigable, and loads correctly. | Yes | Sprint 1 |
| FR03 | IF the destination point is not a metro system station,THEN THE system SHALL add the nearest station to the routing BETWEEN the origin AND destination points. | Yes | Sprint 1 |
| FR04 | IF the user selects an origin point and a destination point, THEN THE system SHALL connect the corresponding nodes starting from the origin point towards the destination point. | Yes | Sprint 1-2 |
| FR05 | IF a transfer is required when calculating the route BETWEEN the selected stations AND the transfer stations, THE system SHALL display it to the user. | Yes | Sprint 1 |
| FR06 | THE system SHALL identify the station in which the user must make the transfer. | Yes | Sprint 1 |
| FR07 | THE system SHALL PROVIDE the user WITH THE ABILITY TO access information on how to make the transfer in a clear and intuitive manner to guide them. | Yes | Sprint 1 |
| FR08 | IF selecting a route involves more than one transfer, THEN THE system SHALL display all transfer stations in order. | Yes | Sprint 1 |
| FR09 | THE system SHALL identify the user using GPS to monitor real-time movement ON the map. | Yes | Sprint 1 |
| FR10 | THE system SHALL PROVIDE the user WITH THE ABILITY TO select one station out of THE three closest stations. | Yes | Sprint 1-2 |
| FR11 | THE system SHALL calculate the three nearest stations based on the user's location. | Yes | Sprint 1 |
| FR12 | THE system SHALL validate that the added location is within the range defined on the map. | Yes | Sprint 1 |
| FR13 | THE system SHALL notify the user IF AND ONLY IF the added location fails validation. | Yes | Sprint 1 |
| FR14 | THE system SHALL PROVIDE the user WITH THE ABILITY TO add the destination location. | Yes | Sprint 1 |
| FR15 | THE system SHALL identify a point on the map by interpreting a user-provided input in the form of coordinates. | Yes | Sprint 1 |
| FR16 | THE system SHALL display the stations and routes of the Medellín Metro system organized as interconnected nodes, ensuring their location accuracy is within ±10 meters. | Yes | Sprint 1-2 |
| FR17 | IF the user accesses the search functionality, THEN THE system SHOULD PROVIDE the user WITH THE ABILITY TO input the name of a station and return matching station names from the internal database within 2 seconds. | Yes | Sprint 2 |
| FR18 | THE system SHOULD collect the times between stations using the nodes, ensuring that the travel time data is consistent with the actual Metro network. | Yes | Sprint 2 |
| FR19 | THE system SHOULD calculate the total travel time based on the collection of times BETWEEN the origin station AND the destination station. | Yes | Sprint 2 |
| FR20 | THE system SHOULD calculate the trip value from the selected service value. | Yes | Sprint 3 |
| FR21 | THE system SHOULD display the calculated value. | Yes | Sprint 3 |
| FR22 | IF the Metro system is operating, THEN THE system SHOULD inform the user by displaying the status as “Operating.” | Yes | Sprint 2 |
| FR23 | THE system SHOULD determine whether the user can reach all stations by comparing the estimated travel time with the current time. | Yes | Sprint 2 |
| FR24 | IF the user is unable to reach their destination near closing time, THEN THE system SHALL display an alert notification to the user. | Yes | Sprint 2 |
| FR25 | THE system SHOULD display the opening and closing times from the metro system stations. | Yes | Sprint 2 |
| FR26 | THE system SHOULD display to the user the services offered by each station. | Yes | Sprint 3 |
| FR27 | IF the user presses the "Start Trip" button, THEN THE system SHOULD determine whether the user can reach the selected destination on time. | Yes | Sprint 2 |
| FR28 | IF the user arrives at the destination station, THEN THE system SHOULD record both the trip start time and the exact arrival time in the database | Yes | Sprint 3 |
| FR29 | THE system SHOULD recognize the generated route. | Yes | Sprint 2 |
| FR30 | THE system SHOULD BE ABLE TO visually represent connections and transfers between lines | Yes | Sprint 2 |
| FR31 | IF the subway map is displayed, THEN THE system SHALL present all subway lines in different colors, ensuring that each line is visually distinguishable for easier navigation. | Yes | Sprint 2 |
| FR32 | THE system COULD identify all possible routes between an origin and a destination station, and evaluate them using a weighting algorithm that considers different criteria to determine the best option. | Yes | Sprint 3 |
| FR33 | THE system COULD calculate routes based on place searches, determining the path from the selected location. | Yes | Sprint 3 |
| FR34 | THE system COULD recommend the route with the fewest transfers among the available options to minimize the number of line changes. | Yes | Sprint 3 |
| FR35 | THE system COULD recommend the route with the lowest estimated cost among the alternatives to optimize the user's expenses. | Yes | Sprint 4 |
| FR36 | THE system COULD recommend the route with the shortest estimated travel time to reduce the total duration of the journey. | Yes | Sprint 3 |
| FR37 | THE system COULD calculate the remaining distance to the destination station when the user is moving along the route. | Yes | Sprint 3 |
| FR38 | IF the distance is less than 20 meters, THEN the system COULD send a proximity notification to alert the user of arrival. | Yes | Sprint 3 |
| FR39 | THE system COULD allow the user to set the destination by placing and adjusting a marker on the map | Yes | Sprint 4 |
| FR40 | THE system COULD use the user's current GPS location as the starting point of the trip when no departure station is manually selected, enabling accurate and effortless trip initiation. | Yes | Sprint 4 |
| FR41 | THE system COULD display routes with improved visual details, including stations and transfers clearly. | Yes | Sprint 3 |
| FR42 | IF the user enters the application for the first time OR presses the Help button,THE system SHALL PROVIDE an interactive tutorial TO THE user IF AND ONLY IF the tutorial has not been completed previously, in order to guide them step by step through the main features of the application and allow progression using “Next” buttons until completion. | Yes | Sprint 4 |
| UR01 | THE system SHOULD display a visible option to select the language. | Yes | Sprint 2 |
| UR02 | THE interface SHOULD allow the user to choose BETWEEN at least two options: English AND Spanish to customize the user experience. | Yes | Sprint 2 |
| UR03 | THE system SHOULD store the language selection locally to prevent the user from having to reselect it in future uses. | Yes | Sprint 2 |
| UR04 | THE user interface SHOULD update immediately or after reloading to display the texts in the selected language. | Yes | Sprint 2 |
| UR05 | The system SHOULD provide all visible interface elements (buttons, titles, menus, messages, etc.) WITH THE ABILITY TO be available in both English and Spanish to ensure consistency in language switching. | Yes | Sprint 2 |
| UR06 | IF the user has not selected a language previously,THEN THE system SHOULD display a default language (e.g., Spanish) to ensure a functional default experience. | Yes | Sprint 2 |
| UR07 | The system COULD allow users to authenticate through a login and manage their account to access personalized functionalities. | Yes | Sprint 3 |
| UR08 | THE system COULD allow users to post points of interest near stations within a community blog. | Yes | Sprint 3 |
| UR09 | THE system COULD allow users to share routes and general-interest comments in a community blog. | Yes | Sprint 4 |
| DBR01 | THE system SHOULD BE ABLE TO save each station on the route TOWARDS a database. | Yes | Sprint 2 |
| DBR02 | THE system SHOULD recognize the most frequented stations according to the number of times they are repeated in the different routes created for users. | Yes | Sprint 2 |
| DBR03 | THE system SHOULD BE ABLE TO store all trip records TOWARDS a database. | Yes | Sprint 2 |
| DBR04 | THE system SHOULD group similar trips (same route) to analyze them collectively. | Yes | Sprint 2 |
| DBR05 | THE system COULD BE ABLE TO store the routes entered by the user TOWARDS a database to keep a search history. | Yes | Sprint 2 |
| DBR06 | THE system COULD BE ABLE TO retrieve previously entered routes for a user FROM the database to allow later access. | Yes | Sprint 3 |
| DBR07 | THE system COULD store the date of each route in the database, keeping only routes from the last month, and display the last three routes entered by the user to provide quick access to the most recent routes. | Yes | Sprint 3 |







### 2. System design

#### 2.1. Deployment View

<img width="1273" height="726" alt="image" src="https://github.com/user-attachments/assets/3f8704f7-f710-408f-98e8-492dfb1583d4" />

https://online.visual-paradigm.com/share.jsp?id=343231353837382d31 

#### 2.2. Implementation View

<img width="1829" height="871" alt="image" src="https://github.com/user-attachments/assets/de55f8ae-446a-4eac-a41f-8eb66fb3e5cd" />

https://miro.com/app/board/uXjVJOkFCqI=/?share_link_id=229450170685 

#### 2.3. Data Model

<img width="1789" height="673" alt="Diagrama ER de DBMS (notación UML)" src="https://github.com/user-attachments/assets/9dd36efb-4ee9-4f9d-bb6d-83858a08cd84" />



### 3. Repository and Project management

The Metroverso project was properly managed and version-controlled through a GitHub repository, ensuring organized collaboration and transparency throughout the entire development process.

Within the repository, we maintained a detailed Wiki containing all weekly reports, deliveries, and sprint retrospectives, documenting the progress, challenges, and improvements of each iteration.

Additionally, the repository includes a comprehensive README file that provides all the necessary information to understand and successfully execute the application — including installation steps, dependencies, and usage instructions.

This structured documentation and repository organization reflect our commitment to good software engineering practices, effective teamwork, and project traceability.

### 4. Video

In this video, we’ll show the final version of Metroverso, including its main features and how a real user would experience the application.
Let’s take a quick look at how Metroverso works in action.

https://youtu.be/clZsUklLijM 

### 4.1. Usability analysis
**Context**: 5-minute session with a first-time/low-familiarity user. Goal: assess initial learnability, clarity, and perceived real-world value.

**Participant feedback**:

“La aplicación me parece muy completa… desde que se ponga atención en las indicaciones se vuelve fácil de manejar.
Aparece una aplicación bastante útil… para usuarios que estén comenzando a usar el sistema metro, turistas o gente que apenas llega… excelente porque no tiene pierde: te ubica desde donde estás hasta el lugar donde necesitas ir.”

**Quick analysis**

**Positive first impression & usefulness**: Described as “very complete” and “excellent,” explicitly useful for newcomers and tourists.

**Learnability with guidance**: Becomes easy when following on-screen instructions → onboarding cues are working.

**Wayfinding confidence**: “No getting lost” validates clear routing and step-by-step guidance.

**Conclusion**: Early evidence shows strong problem–solution fit and high perceived value for first-time riders and visitors, with lightweight onboarding reinforcing ease of use.