# Deliverables

1. [Deliverable 1: Project definition and Software Requirements Specification](#)
2. [Deliverable 2: Solution design and Functionality preview](#)
3. [Deliverable 3: MVP](#)
4. [Deliverable 4: MVP + Documentation](#)

---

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
| FR01 | IF the user selects origin and destination points, THEN THE system SHALL PROVIDE the user WITH THE ABILITY TO visualize the selected points ON THE map. | Must |
| FR02 | FR02 THE system SHALL PROVIDE the user WITH THE ABILITY TO view an interactive map of Medellín THAT IS visible, navigable, AND loads correctly.| Must |
| FR03 | IF the destination point is not a metro system station,THEN THE system SHALL add the nearest station TO the routing BETWEEN the origin AND destination points.  | Must |
| FR04 | IF the user selects an origin point and a destination point, THEN THE system SHALL CONNECT the corresponding nodes TOWARDS the destination point. | Must |
| FR05 | IF a transfer is required when calculating the route BETWEEN the selected stations AND the transfer stations, THE system SHALL display it to the user. | Must |
| FR06 | THE system SHALL identify the station in which the user must make the transfer. | Must |
| FR07 | THE system SHALL PROVIDE the user WITH THE ABILITY TO access information on how to make the transfer in a clear and intuitive manner to guide them.
 | Must |
| FR08 | IF selecting a route INVOLVES more than one transfer, THEN THE system SHALL display all transfer stations IN ORDER. | Must |
| FR09 | THE system SHALL BE ABLE TO identify the user FROM GPS TO monitor real-time movement ON the map. | Must |
| FR10 | THE system SHALL PROVIDE the user WITH THE ABILITY TO select one station FROM the three closest stations. | Must |
| FR11 | THE system SHALL BE ABLE TO calculate the three nearest stations FROM the user's location. | Must |
| FR12 | THE system SHALL BE ABLE TO validate that the added location IS within the range defined ON the map. | Must |
| FR13 | THE system SHALL notify the user IF AND ONLY IF the added location fails validation. | Must |
| FR14 | THE system SHALL PROVIDE the user WITH THE ABILITY TO add the destination location. | Must |
| FR15 | THE system SHALL identify a point ON the map FROM a user input in the form of coordinates. | Must |
| FR16 | THE system SHALL display the stations AND routes of the Medellín Metro system organized AS interconnected nodes, ensuring their location accuracy IS within ±10 meters. | Must |
| FR17 | THE system SHOULD BE ABLE TO visually represent connections AND transfers BETWEEN lines. | Should |
| FR18 | WHEN THE system displays the subway map, THEN THE system SHOULD present all subway lines IN different colors. | Should |
| FR19 | IF the user accesses the search functionality, THEN THE system SHOULD PROVIDE the user WITH THE ABILITY TO input the name FROM a station AND return matching station names FROM the internal database WITHIN 2 seconds. | Should |
| FR20 | THE system SHOULD collect the times BETWEEN stations FROM the nodes. | Should |
| FR21 | THE system SHOULD calculate the total travel time FROM the collection of times BETWEEN the origin station AND the destination station. | Should |
| FR22 | THE system SHOULD BE ABLE TO calculate the trip value FROM the selected service value. | Should |
| FR23 | THE system SHOULD BE ABLE TO display the calculated value. | Should |
| FR24 | THE system SHOULD BE ABLE TO capture the operating hours FROM the information contained IN the nodes. | Should |
| FR25 | THE system SHOULD BE ABLE TO assess IF the user will be able TO reach all stations BY comparing the estimated travel time WITH the current time. | Should |
| FR26 | THE system SHOULD BE ABLE TO display an alert notification TO the user IF they are unable TO reach their destination WHEN close TO closing time. | Should |
| FR27 | THE system SHOULD BE ABLE TO display the opening AND closing times FROM the metro system stations. | Should |
| FR28 | THE system SHOULD BE ABLE TO display TO the user the services offered BY each station. | Should |
| FR29 | WHEN the trip starts FROM a station, THE system SHOULD BE ABLE TO AUTOMATICALLY RECORD the exact time. | Should |
| FR30 | WHEN the user arrives AT the destination station, THE system SHOULD BE ABLE TO record the exact arrival time.
 | Should |
| FR31 | THE system SHOULD BE ABLE TO GROUP similar trips (same route) INTO a journey set TO ANALYZE them collectively. | Should |
| FR32 | THE system SHOULD BE ABLE TO recognize the generated route. | Should |
| FR33 | THE system COULD identify the available routes BETWEEN an origin station AND a destination station TO show all possible options TO the user. | Could |
| FR34 | THE system COULD EVALUATE each route BY USING a weighting algorithm TO assess its suitability FROM different criteria. | Could |
| FR35 | THE system COULD RECOMMEND the route WITH the fewest transfers BETWEEN the available options TO reduce the number OF line changes. | Could |
| FR36 | THE system COULD recommend the route WITH the lowest estimated cost AMONG the alternatives TO optimize the user's expenses. | Could |
| FR37 | THE system COULD RECOMMEND the route WITH the shortest estimated travel time TO reduce the total duration OF the journey. | Could |
| FR38 | THE system COULD CALCULATE the remaining distance TO the destination station WHEN the user is moving TOWARDS the route TO determine proximity, WITH validation criteria UNDER 20 meters. | Could |
| FR39 | THE system COULD SEND a proximity notification IF the distance IS LESS THAN 20 meters TO alert the user BEFORE arrival. | Could |


#### 3.2 Usability requirements
| ID   | Requirement (exact wording) | Priority |
|------|-----------------------------|----------|
| UR01 | THE system SHOULD DISPLAY a visible option TO select the language.  | Should |
| UR02 | THE interface SHOULD ALLOW the user TO CHOOSE BETWEEN at least two options: English AND Spanish TO customize the user experience. | Should |
| UR03 | IN future uses, THE system SHOULD STORE the language selection locally TO prevent the user FROM having TO reselect it. | Should |
| UR04 | THE user interface SHOULD UPDATE immediately AFTER reloading TO display the texts IN the selected language. | Should |
| UR05 | THE system SHOULD MAKE all visible interface elements (buttons, titles, menus, messages, etc.) available IN both English AND Spanish TO ensure consistency IN language switching. | Should |
| UR06 | IF the user has not selected a language previously, THE system SHOULD DISPLAY a default language (e.g., Spanish) TO ensure a functional default experience. | Should |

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
      <td>THE system SHOULD BE ABLE TO SAVE each station IN the route IN a database.</td>
    </tr>
    <tr>
      <td>DBR02</td>
      <td>THE system SHOULD BE ABLE TO RECOGNIZE the most frequented stations BASED ON the number OF times they are repeated IN the different routes created FOR users.</td>
    </tr>
    <tr>
      <td>DBR03</td>
      <td>THE system SHOULD BE ABLE TO STORE all trip records IN a database.</td>
    </tr>
    <tr>
      <td>DBR04</td>
      <td>THE system SHOULD BE ABLE TO GROUP similar trips (same route) INTO a set TO analyze them collectively.</td>
    </tr>
    <tr>
      <td>DBR05</td>
      <td>THE system COULD STORE the routes entered BY the user IN a database TO keep a search history.
</td>
    </tr>
    <tr>
      <td>DBR06</td>
      <td>THE system COULD RETRIEVE previously entered routes BY a user FROM the database TO allow later access.</td>
    </tr>
    <tr>
      <td>DBR07</td>
      <td>THE system COULD DISPLAY the last three routes entered BY the user TO provide quick access TO the most recent routes.</td>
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
      <td>THE website SHALL USE Mapbox as the only basemap provider, WITH validation criteria of a maximum of 50,000 map loads per month in the free plan.</td>
      <td>Implement API key security, monitor map load usage via Mapbox dashboard, set usage alerts.</td>
    </tr>
    <tr>
      <td>DC-02</td>
      <td>Turf.js version 3.2.x SHALL BE USED TO provide required functions that are not available in other versions.</td>
      <td>Lock version in package.json; verify compatibility with Mapbox GL JS.</td>
    </tr>
    <tr>
      <td>DC-03</td>
      <td>WHEN the deployment location is defined, THE project SHALL BE DEPLOYED from Colombia to a server, WITH the Django (PostgreSQL) database hosted on the same server TO reduce latency.</td>
      <td>Consider hosting on a local Colombian provider or edge location; ensure server is optimized for PostgreSQL.</td>
    </tr>
    <tr>
      <td>DC-04</td>
      <td>Precise location data SHALL NOT BE STORED except WHEN required for routing; all data SHALL BE anonymized and deleted WITH validation criteria of a maximum of 30 days.</td>
      <td>Implement data retention policies; use anonymization techniques; schedule automatic deletion jobs.</td>
    </tr>
    <tr>
      <td>DC-05</td>
      <td>WHEN connectivity is lost, THE website SHALL OPERATE offline BY storing the last route and station data IN local storage AND syncing WHEN connectivity is restored.</td>
      <td>Use IndexedDB or LocalStorage; implement service workers for offline mode.</td>
    </tr>
    <tr>
      <td>DC-06</td>
      <td>FOR all supported devices, THE website SHALL BE fully usable ON both mobile devices AND desktop computers WITH optimal performance ON both.</td>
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

