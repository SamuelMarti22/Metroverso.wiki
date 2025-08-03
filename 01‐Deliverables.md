## Deliverables

1. [Deliverable 1: Project definition and Software Requirements Specification](#)
2. [Deliverable 2: Solution design and Functionality preview](#)
3. [Deliverable 3: MVP](#)
4. [Deliverable 4: MVP + Documentation](#)

---

## Deliverable 1: Project definition and Software Requirements Specification

### 1.1 Product Perspective

MetroVerso is a standalone web application focused on improving the user experience of the Medellín Metro system by providing route planning and station information. Although it currently functions independently, it is conceptually part of a broader transportation information ecosystem. In future iterations, it could integrate with existing transit data platforms or city mobility systems to enhance its features.

At this stage, MetroVerso is not embedded in a larger system, and it does not depend on external components to function. All required functionalities are self-contained within the system. However, the system has been designed with modularity in mind, allowing for future connections through defined system interfaces, should integration with larger systems become necessary.

#### a) System Interfaces
The system is being developed with the potential to interact with external geographic or transit data sources. Interfaces can be added to support such connections if needed, without affecting the core structure of the application.

#### b) User Interfaces
The user interacts with MetroVerso through a graphical web interface. The application presents a map-based view (leveraging tools like Mapbox), with visual markers for metro stations, possible routes, and other related data. Interactions include selecting origin and destination stations, viewing route suggestions, and accessing station details.

#### c) Hardware Interfaces
No specific hardware dependencies exist. The system is designed to run on any device with a modern web browser and internet access.

#### d) Software Interfaces
The system uses third-party libraries and tools for mapping and spatial calculations. For example, libraries like Mapbox and Turf.js may be used to render maps and calculate routes. It is built using Django and follows the MVT (Model-View-Template) architecture.

#### e) Communications Interfaces
The application communicates via standard web protocols (e.g., HTTP/HTTPS). Data exchange between client and server follows typical request-response cycles.

#### f) Memory Constraints
The application is lightweight and does not require significant memory or processing power. It is designed to function efficiently in standard web browsers without extensive resource usage.

#### g) Operations
The software is deployed as a web application and is accessed via browser. Installation is not required on client devices.

#### h) Site Adaptation Requirements
The system does not currently require any specific configuration based on geographic location or hardware setup. All users access the same version of the application regardless of location.