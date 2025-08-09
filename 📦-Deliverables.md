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

#### 3.2 Usability requirements

#### 3.3 Logical database requirements

#### 3.4 Constraints

### 4. Video

### 5. Project management 
