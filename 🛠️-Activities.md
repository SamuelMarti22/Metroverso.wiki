## Activities

1. [Team members](#team-members)
2. [Product vision board](#product-vision-board)
3. [Information Gathering](#information-gathering)
4. [Project References](#project-references)
5. [Functional Requirements](#)
6. [Domain Model](#)
7. [Elevator Pitch](#)
8. [High Level Diagram](#)
9. [UI Kit Activity](#)
---
### Team members
- Laura Andrea Castrillón Fajardo
- Johan Samuel Rico Nivia
- David Alejandro Gutierrez Leal
- Samuel Martínez Arteaga
- Laura Restrepo Berrío
---
###  Product Vision Board
<img width="1022" height="843" alt="image" src="https://github.com/user-attachments/assets/1945e797-8005-48a4-b547-2799c19c0007" />

---
### Information Gathering
---
### Project References
---
###  Functional requeriments

<h2>Must Requirements</h2>

<table border="1" cellspacing="0" cellpadding="6">
  <thead>
    <tr>
      <th></th>
      <th>Must Requirements</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FR01</td>
      <td>IF the user selects origin and destination points, THEN THE system SHALL PROVIDE the user WITH THE ABILITY TO visualize the selected points on THE map.</td>
    </tr>
    <tr>
      <td>FR02</td>
      <td>THE system SHALL PROVIDE the user WITH THE ABILITY TO view an interactive map of Medellín that is visible, navigable, and loads correctly.
</td>
    </tr>
    <tr>
      <td>FR03</td>
      <td>IF the destination point is not a metro system station,THEN THE system SHALL add the nearest station to the routing BETWEEN the origin AND destination points.</td>
    </tr>
    <tr>
      <td>FR04</td>
      <td>IF the user selects an origin point and a destination point, THEN THE system SHALL connect the corresponding nodes starting from the origin point towards the destination point.</td>
    </tr>
    <tr>
      <td>FR05</td>
      <td>IF a transfer is required when calculating the route BETWEEN the selected stations AND the transfer stations, THE system SHALL display it to the user.</td>
    </tr>
    <tr>
      <td>FR06</td>
      <td>THE system SHALL identify the station in which the user must make the transfer.</td>
    </tr>
    <tr>
      <td>FR07</td>
      <td>THE system SHALL PROVIDE the user WITH THE ABILITY TO access information on how to make the transfer in a clear and intuitive manner to guide them.</td>
    </tr>
    <tr>
      <td>FR08</td>
      <td>IF selecting a route involves more than one transfer, THEN THE system SHALL display all transfer stations in order.</td>
    </tr>
    <tr>
      <td>FR09</td>
      <td>THE system SHALL BE ABLE TO identify the user using GPS to monitor real-time movement ON the map.</td>
    </tr>
    <tr>
      <td>FR10</td>
      <td>THE system SHALL PROVIDE the user WITH THE ABILITY TO select one station out of THE three closest stations.</td>
    </tr>
    <tr>
      <td>FR11</td>
      <td>THE system SHALL BE ABLE TO calculate the three nearest stations based on the user's location.</td>
    </tr>
    <tr>
      <td>FR12</td>
      <td>THE system SHALL BE ABLE TO validate that the added location is within the range defined on the map.</td>
    </tr>
    <tr>
      <td>FR13</td>
      <td>THE system SHALL notify the user IF AND ONLY IF the added location fails validation.</td>
    </tr>
    <tr>
      <td>FR14</td>
      <td>THE system SHALL PROVIDE the user WITH THE ABILITY TO add the destination location.</td>
    </tr>
    <tr>
      <td>FR15</td>
      <td>THE system SHALL identify a point on the map by interpreting a user-provided input in the form of coordinates.</td>
    </tr>
    <tr>
      <td>FR16</td>
      <td>THE system SHALL display the stations and routes of the Medellín Metro system organized as interconnected nodes, ensuring their location accuracy is within ±10 meters.</td>
    </tr>
  </tbody>
</table>


<h2>Should Requirements</h2>

<table border="1" cellspacing="0" cellpadding="6">
  <thead>
    <tr>
      <th></th>
      <th>Should Requirements</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FR17</td>
      <td>IF the user accesses the search functionality, THEN THE system SHOULD PROVIDE the user WITH THE ABILITY TO input the name of a station and return matching station names from the internal database within 2 seconds.</td>
    </tr>
    <tr>
      <td>FR18</td>
      <td>THE system SHOULD collect the times between stations using the nodes.</td>
    </tr>
    <tr>
      <td>FR19</td>
      <td>THE system SHOULD calculate the total travel time based on the collection of times BETWEEN the origin station AND the destination station.</td>
    </tr>
    <tr>
      <td>FR20</td>
      <td>THE system SHOULD BE ABLE TO calculate the trip value from the selected service value.</td>
    </tr>
    <tr>
      <td>FR21</td>
      <td>THE system SHOULD BE ABLE TO display the calculated value.</td>
    </tr>
    <tr>
      <td>FR22</td>
      <td>IF the Metro system is operating, THEN THE system SHOULD inform the user by displaying the status as “Operating.”  </td>
    </tr>
    <tr>
      <td>FR23</td>
      <td>THE system SHOULD BE ABLE TO determine whether the user can reach all stations by comparing the estimated travel time with the current time.</td>
    </tr>
    <tr>
      <td>FR24</td>
      <td>IF the user is unable to reach their destination near closing time, THEN the system SHALL display an alert notification to the user.</td>
    </tr>
    <tr>
      <td>FR25</td>
      <td>THE system SHOULD BE ABLE TO display the opening and closing times from the metro system stations.</td>
    </tr>
    <tr>
      <td>FR26</td>
      <td>THE system SHOULD BE ABLE TO display to the user the services offered by each station.</td>
    </tr>
    <tr>
      <td>FR27</td>
      <td>IF the user presses the "Start Trip" button, THEN THE system SHOULD determine whether the user can reach the selected destination on time.</td>
    </tr>
    <tr>
      <td>FR28</td>
      <td>IF the user arrives at the destination station, THEN THE system SHOULD record both the trip start time and the exact arrival time in the database.</td>
    </tr>
    <tr>
    <tr>
      <td>FR29</td>
      <td>THE system SHOULD BE ABLE TO recognize the generated route.</td>
    </tr>
    <tr>
      <td>FR30</td>
      <td>THE system SHOULD BE ABLE TO group similar trips (same route) as a journey set,
so that they can be analyzed collectively and patterns can be identified.</td>
    </tr>
    <tr>
      <td>FR31</td>
      <td>THE system SHOULD BE ABLE TO visually represent connections and transfers between lines,
ensuring that users can clearly identify where transfers are possible within the Medellín Metro network.</td>
    </tr>
      <td>FR32</td>
      <td>IF the subway map is displayed, THEN THE system SHALL present all subway lines in different colors,
ensuring that each line is visually distinguishable for easier navigation.</td>
    </tr>
    <tr>
      <td>UR01</td>
      <td> THE system SHOULD display a visible option TO select the language.</td>
    </tr>
    <tr>
      <td>UR02</td>
      <td>THE interface SHOULD allow the user TO choose BETWEEN at least two options: English AND Spanish TO customize the user experience.</td>
    </tr>
    <tr>
      <td>UR03</td>
      <td>THE system SHOULD store the language selection locally to prevent the user from having to reselect it in future uses.</td>
    </tr>
    <tr>
      <td>UR04</td>
      <td>THE user interface SHOULD update immediately or after reloading to display the texts in the selected language.</td>
    </tr>
    <tr>
      <td>UR05</td>
      <td>The system SHOULD provide all visible interface elements (buttons, titles, menus, messages, etc.) WITH THE ABILITY TO be available in both English and Spanish to ensure consistency in language switching.</td>
    </tr>
    <tr>
      <td>UR06</td>
      <td>IF the user has not selected a language previously,THEN THE system SHOULD display a default language (e.g., Spanish) to ensure a functional default experience.</td>
    </tr>
    <tr>
      <td>DBR01</td>
      <td>THE system SHOULD BE ABLE TO save each station on the route in a database.</td>
    </tr>
    <tr>
      <td>DBR02</td>
      <td>THE system SHOULD BE ABLE TO recognize the most frequented stations according to the number of times they are repeated in the different routes created for users.</td>
    </tr>
    <tr>
      <td>DBR03</td>
      <td>THE system SHOULD BE ABLE TO store all trip records in a database.</td>
    </tr>
    <tr>
      <td>DBR04</td>
      <td>THE system SHOULD BE ABLE TO group similar trips (same route) to analyze them collectively.</td>
    </tr>
  </tbody>
</table>


<h2>Could Requirements</h2>

<table border="1" cellspacing="0" cellpadding="6">
  <thead>
    <tr>
      <th></th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FR31</td>
      <td>THE system COULD identify all possible routes between an origin and a destination station, and evaluate them using a weighting algorithm that considers different criteria to determine the best option</td>
    </tr>
    <tr>
      <td>FR32</td>
      <td>THE system COULD calculate routes based on place searches, determining the path from the selected location.</td>
    </tr>
    <tr>
      <td>FR33</td>
      <td>THE system COULD recommend the route with the fewest transfers among the available options to minimize the number of line changes.</td>
    </tr>
    <tr>
      <td>FR34</td>
      <td>THE system COULD recommend the route with the lowest estimated cost among the alternatives to optimize the user's expenses.
</td>
    </tr>
    <tr>
      <td>FR35</td>
      <td>THE system COULD recommend the route with the shortest estimated travel time to reduce the total duration from the journey.</td>
    </tr>
    <tr>
      <td>FR36</td>
      <td>THE system COULD calculate the remaining distance to the destination station when the user is moving along the route.</td>
    </tr>
    <tr>
      <td>FR37</td>
      <td>IF the distance is less than 20 meters, THEN the system COULD send a proximity notification to alert the user of arrival.</td>
    </tr>
    <tr>
      <td>FR38</td>
      <td>THE system COULD display routes with improved visual details, including stations and transfers clearly.</td>
    </tr>
    <tr>
      <td>UR07</td>
      <td>The system COULD allow users to authenticate through a login and manage their account to access personalized functionalities.</td>
    </tr>
    <tr>
      <td>UR08</td>
      <td>THE system COULD allow users to post points of interest near stations within a community blog.</td>
    </tr>
    <tr>
      <td>UR09</td>
      <td>THE system COULD allow users to share routes and general-interest comments in a community blog.</td>
    </tr>
    <tr>
      <td>DBR05</td>
      <td>THE system COULD store the routes entered by the user in a database to keep a search history.</td>
    </tr>
    <tr>
      <td>DBR06</td>
      <td>THE system COULD retrieve previously entered routes from the database and display the three most recent ones to provide quick access to the user’s search history.</td>
    </tr>
    <tr>
      <td>DBR07</td>
      <td>THE database COULD save the date of the route and only keep routes from the last month.</td>
    </tr>
  </tbody>
</table>

## Deployment, Components, and Data models

Here are the diagrams of deployment and components in case that the photos are ilegibles: https://miro.com/app/board/uXjVJOkFCqI=/?share_link_id=143955969239 

### Deployment

<img width="1783" height="881" alt="image" src="https://github.com/user-attachments/assets/17ae9ee1-2a66-4873-9287-18b0ca1f60ea" />



### Components 

**Complete vision of the diagram**

<img width="1647" height="1063" alt="image" src="https://github.com/user-attachments/assets/0ca2ce7c-a3d8-4cd6-8138-0804b9a527dc" />

**User interface and actions component**

<img width="1738" height="885" alt="image" src="https://github.com/user-attachments/assets/ae635ebd-9d94-47c8-88a5-0654453d353b" />

**Routing component**

<img width="1728" height="898" alt="image" src="https://github.com/user-attachments/assets/2cfa27af-5bb5-4545-8bca-eaace8b368cd" />

**Accessibility**

<img width="1072" height="921" alt="image" src="https://github.com/user-attachments/assets/cdcceed1-754f-404f-a6aa-20683de5427c" />

**Database managment**

<img width="1332" height="930" alt="image" src="https://github.com/user-attachments/assets/9facf2f9-5099-4130-9c69-ecf54918c576" />




### Data 

<img width="881" height="492" alt="image" src="https://github.com/user-attachments/assets/0a7d7953-552c-4e66-a21a-846080a909a1" />
