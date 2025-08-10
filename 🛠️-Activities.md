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
      <td>IF the user selects origin and destination points, THEN THE system SHALL PROVIDE the user WITH THE ABILITY TO visualize the selected points ON THE map.</td>
    </tr>
    <tr>
      <td>FR02</td>
      <td>The system SHALL PROVIDE the user WITH an interactive map of Medellín that is visible, navigable, AND loads correctly.</td>
    </tr>
    <tr>
      <td>FR03</td>
      <td>IF the destination point is not a metro system station,THEN THE system SHALL add the nearest station TO the routing BETWEEN the origin AND destination points.</td>
    </tr>
    <tr>
      <td>FR04</td>
      <td>IF the user selects an origin point AND a destination point, THEN THE system SHALL connect the corresponding nodes FROM the origin point TOWARDS the destination point.</td>
    </tr>
    <tr>
      <td>FR05</td>
      <td>THE system SHALL display to the user IF a transfer is required WHEN calculating the route BETWEEN the selected stations AND the transfer stations.</td>
    </tr>
    <tr>
      <td>FR06</td>
      <td>THE system SHALL identify the station IN WHICH the user must make the transfer.</td>
    </tr>
    <tr>
      <td>FR07</td>
      <td>THE system SHALL PROVIDE the user WITH information ON how to make the transfer in a clear AND intuitive manner TO guide them.</td>
    </tr>
    <tr>
      <td>FR08</td>
      <td>IF selecting a route INVOLVES more than one transfer, THEN THE system SHALL display all transfer stations IN ORDER.</td>
    </tr>
    <tr>
      <td>FR09</td>
      <td>THE system SHALL BE ABLE TO identify the user FROM GPS TO monitor real-time movement ON the map.</td>
    </tr>
    <tr>
      <td>FR10</td>
      <td>THE system SHALL PROVIDE the user WITH THE ABILITY TO select one station FROM the three closest stations.</td>
    </tr>
    <tr>
      <td>FR11</td>
      <td>THE system SHALL BE ABLE TO calculate the three nearest stations FROM the user's location.</td>
    </tr>
    <tr>
      <td>FR12</td>
      <td>THE system SHALL BE ABLE TO validate that the added location IS within the range defined ON the map.</td>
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
      <td>THE system SHALL identify a point ON the map FROM a user input in the form of coordinates.</td>
    </tr>
    <tr>
      <td>FR16</td>
      <td>THE system SHALL display the stations AND routes of the Medellín Metro system organized AS interconnected nodes, ensuring their location accuracy IS within ±10 meters.</td>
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
      <td>THE system SHOULD be able TO visually represent connections AND transfers BETWEEN lines.</td>
    </tr>
    <tr>
      <td>FR18</td>
      <td>WHEN THE system displays the subway map, THEN IT SHOULD present all subway lines IN different colors, SO THAT the user can distinguish them easily.</td>
    </tr>
    <tr>
      <td>FR19</td>
      <td>IF the user accesses the search functionality, THEN THE system SHOULD provide the user WITH THE ABILITY TO input the name OF a station, AND return matching station names FROM the internal database WITHIN 2 seconds.</td>
    </tr>
    <tr>
      <td>FR20</td>
      <td>THE system SHOULD collect the times BETWEEN stations BASED ON information FROM the nodes.</td>
    </tr>
    <tr>
      <td>FR21</td>
      <td>THE system SHOULD calculate the total travel time BASED ON the collection OF time BETWEEN stations.</td>
    </tr>
    <tr>
      <td>FR22</td>
      <td>THE system SHOULD be able TO calculate the trip value BASED ON the selected service value.</td>
    </tr>
    <tr>
      <td>FR23</td>
      <td>THE system SHOULD be able TO display the calculated value.</td>
    </tr>
    <tr>
      <td>FR24</td>
      <td>THE system SHOULD be able TO capture the operating hours FROM the information contained IN the nodes.</td>
    </tr>
    <tr>
      <td>FR25</td>
      <td>THE system SHOULD be able TO assess WHETHER the user will be able TO reach all stations BY comparing the estimated travel time FROM the current time.</td>
    </tr>
    <tr>
      <td>FR26</td>
      <td>THE system SHOULD be able TO display an alert notification TO the user IF they are unable TO reach their destination DUE TO proximity TO closing time.</td>
    </tr>
    <tr>
      <td>FR27</td>
      <td>THE system SHOULD be able TO display the opening AND closing times OF the metro system stations.</td>
    </tr>
    <tr>
      <td>FR28</td>
      <td>THE system SHOULD be able TO display TO the user the services offered BY each station.</td>
    </tr>
    <tr>
      <td>FR29</td>
      <td>THE system SHOULD be able TO automatically record the exact time WHEN the trip starts FROM a station.</td>
    </tr>
    <tr>
      <td>FR30</td>
      <td>WHEN the user arrives AT the destination station, THE system SHOULD be able TO record the exact arrival time.</td>
    </tr>
    <tr>
      <td>FR31</td>
      <td>THE system SHOULD be able TO group similar trips (same route) TO analyze them collectively.</td>
    </tr>
    <tr>
      <td>FR32</td>
      <td>THE system SHOULD be able TO recognize the generated route.</td>
    </tr>
    <tr>
      <td>UR01</td>
      <td>THE system SHOULD display a visible option TO select the language, IN ORDER TO allow the user TO change the application language.</td>
    </tr>
    <tr>
      <td>UR02</td>
      <td>THE interface SHOULD allow the user TO choose BETWEEN at least two options: English AND Spanish, IN ORDER TO customize the user experience.</td>
    </tr>
    <tr>
      <td>UR03</td>
      <td>THE system SHOULD store the language selection locally (e.g., IN user preferences OR local memory), IN ORDER TO prevent the user FROM having TO reselect it IN future uses.</td>
    </tr>
    <tr>
      <td>UR04</td>
      <td>THE user interface SHOULD update immediately OR after reloading, IN ORDER TO display the texts IN the selected language.</td>
    </tr>
    <tr>
      <td>UR05</td>
      <td>ALL visible interface elements (buttons, titles, menus, messages, etc.) SHOULD be available IN both English AND Spanish, IN ORDER TO ensure consistency IN language switching.</td>
    </tr>
    <tr>
      <td>UR06</td>
      <td>IF the user has not selected a language previously, THE system SHOULD display a default language (e.g., Spanish), IN ORDER TO ensure a functional default experience.</td>
    </tr>
    <tr>
      <td>DBR01</td>
      <td>THE system SHOULD be able TO save each OF the stations ON the route IN a database.</td>
    </tr>
    <tr>
      <td>DBR02</td>
      <td>THE system SHOULD be able TO recognize the most frequented stations ACCORDING TO the number OF times they are repeated IN the different routes created FOR users.</td>
    </tr>
    <tr>
      <td>DBR03</td>
      <td>THE system SHOULD be able TO store all trip records IN a database.</td>
    </tr>
    <tr>
      <td>DBR04</td>
      <td>THE system SHOULD be able TO group similar trips (same route) TO analyze them collectively.</td>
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
      <td>FR33</td>
      <td>THE system COULD identify the available routes BETWEEN an origin station AND a destination station, IN ORDER TO show all possible options TO the user.</td>
    </tr>
    <tr>
      <td>FR34</td>
      <td>THE system COULD evaluate each route USING a weighting algorithm, IN ORDER TO assess its suitability BASED ON different criteria.</td>
    </tr>
    <tr>
      <td>FR35</td>
      <td>THE system COULD recommend the route WITH the fewest transfers AMONG the available options, IN ORDER TO reduce the number OF line changes.</td>
    </tr>
    <tr>
      <td>FR36</td>
      <td>THE system COULD recommend the route WITH the lowest estimated cost AMONG the alternatives, IN ORDER TO optimize the user's expenses.</td>
    </tr>
    <tr>
      <td>FR37</td>
      <td>THE system COULD recommend the route WITH the shortest estimated travel time, IN ORDER TO reduce the total duration OF the journey.</td>
    </tr>
    <tr>
      <td>FR38</td>
      <td>THE system COULD calculate the remaining distance TO the destination station WHEN the user is moving ALONG the route, IN ORDER TO determine proximity UNDER 20 meters.</td>
    </tr>
    <tr>
      <td>FR39</td>
      <td>THE system COULD send a proximity notification IF the distance IS LESS THAN 20 meters, IN ORDER TO alert the user OF arrival.</td>
    </tr>
    <tr>
      <td>DBR05</td>
      <td>THE system COULD store the routes entered BY the user IN a database, IN ORDER TO keep a search history.</td>
    </tr>
    <tr>
      <td>DBR06</td>
      <td>THE system COULD retrieve previously entered routes FOR a user FROM the database, IN ORDER TO allow later access.</td>
    </tr>
    <tr>
      <td>DBR07</td>
      <td>THE system COULD display the last three routes entered BY the user, IN ORDER TO provide quick access TO recent history.</td>
    </tr>
  </tbody>
</table>
