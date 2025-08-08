## Activities

1. [Team members](#1-team-members)
2. [Product vision board](#2-product-vision-board)
3. [Information Gathering](#)
4. [Project References](#)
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
<img width="969" height="951" alt="image" src="https://github.com/user-attachments/assets/107750e0-faa7-405b-9cd8-af4ad658619c"/>
<img width="1022" height="843" alt="image" src="https://github.com/user-attachments/assets/1945e797-8005-48a4-b547-2799c19c0007" />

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
      <td>If the user selects origin and destination points, then the system shall provide the user with the capability to visualize the selected points on the map.</td>
    </tr>
    <tr>
      <td>FR02</td>
      <td>If the destination point is not a metro system station, then the system shall add the nearest station to the routing between the origin and destination points.</td>
    </tr>
    <tr>
      <td>FR03</td>
      <td>When the user selects an origin point and a destination point, the system shall connect the corresponding nodes from the origin point to the destination point.</td>
    </tr>
    <tr>
      <td>FR04</td>
      <td>The system shall display to the user whether a transfer is required during the calculation of the route between the selected stations.</td>
    </tr>
    <tr>
      <td>FR05</td>
      <td>The system needs to identify the station where the user must make the transfer.</td>
    </tr>
    <tr>
      <td>FR06</td>
      <td>The system shall provide the user with information on how to make the transfer in a clear and intuitive manner, in order to guide them.</td>
    </tr>
    <tr>
      <td>FR07</td>
      <td>If selecting a route requires more than one transfer, then the system shall display all transfer stations in order.</td>
    </tr>
    <tr>
      <td>FR08</td>
      <td>The system shall track the user's position when a route is active, in order to monitor real-time movement and identify the value of the user's location on the map.</td>
    </tr>
    <tr>
      <td>FR09</td>
      <td>The system shall provide the user with the ability to select one of the three closest stations.</td>
    </tr>
    <tr>
      <td>FR10</td>
      <td>The system shall be able to calculate the three nearest stations from the user's location.</td>
    </tr>
    <tr>
      <td>FR11</td>
      <td>The system shall be able to validate that the added location is within the range defined on the map.</td>
    </tr>
    <tr>
      <td>FR12</td>
      <td>The system shall provide the user with the ability to add the destination location.</td>
    </tr>
    <tr>
      <td>FR13</td>
      <td>The system shall be able to identify a point on the map from an input.</td>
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
      <td>FR14</td>
      <td>The system should be able to visually represent connections and transfers between lines.</td>
    </tr>
    <tr>
      <td>FR15</td>
      <td>When the system displays the subway map, then it should present all subway lines in different colors, so that the user can distinguish them easily.</td>
    </tr>
    <tr>
      <td>FR16</td>
      <td>If the user accesses the search functionality, then the system should provide the user with the ability to input the name of a station, and return matching station names from the internal database within 2 seconds.</td>
    </tr>
    <tr>
      <td>FR17</td>
      <td>The system should collect the times between stations based on information from the nodes.</td>
    </tr>
    <tr>
      <td>FR18</td>
      <td>The system should calculate the total travel time based on the collect of time between stations.</td>
    </tr>
    <tr>
      <td>FR19</td>
      <td>The system should be able to calculate the trip value based on the selected service value.</td>
    </tr>
    <tr>
      <td>FR20</td>
      <td>The system should be able to display the calculated value.</td>
    </tr>
    <tr>
      <td>FR21</td>
      <td>The system should be able to capture the operating hours from the information contained in the nodes.</td>
    </tr>
    <tr>
      <td>FR22</td>
      <td>The system should be able to assess whether the user will be able to reach all stations by comparing the estimated travel time from the current time.</td>
    </tr>
    <tr>
      <td>FR23</td>
      <td>The system should be able to display an alert notification to the user if they are unable to reach their destination due to proximity to closing time.</td>
    </tr>
    <tr>
      <td>FR24</td>
      <td>The system should be able to display the opening and closing times of the metro system stations.</td>
    </tr>
    <tr>
      <td>FR25</td>
      <td>The system should be able to display to the user the services offered by each station.</td>
    </tr>
    <tr>
      <td>FR26</td>
      <td>The system should be able to automatically record the exact time when the trip starts from a station.</td>
    </tr>
    <tr>
      <td>FR27</td>
      <td>When the user arrives at the destination station, the system should be able to record the exact arrival time.</td>
    </tr>
    <tr>
      <td>FR28</td>
      <td>The system should be able to group similar trips (same route) to analyze them collectively.</td>
    </tr>
    <tr>
      <td>FR36</td>
      <td>The system should be able to recognize the generated route.</td>
    </tr>
  </tbody>
</table>


<h2>Could Requirements</h2>

<table border="1" cellspacing="0" cellpadding="6">
  <thead>
    <tr>
      <th>FR ID</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FR29</td>
      <td>The system could identify the available routes between an origin station and a destination station, in order to show all possible options to the user.</td>
    </tr>
    <tr>
      <td>FR30</td>
      <td>The system could evaluate each route using a weighting algorithm, in order to assess its suitability based on different criteria.</td>
    </tr>
    <tr>
      <td>FR31</td>
      <td>The system could recommend the route with the fewest transfers among the available options, in order to reduce the number of line changes.</td>
    </tr>
    <tr>
      <td>FR32</td>
      <td>The system could recommend the route with the lowest estimated cost among the alternatives, in order to optimize the user's expenses.</td>
    </tr>
    <tr>
      <td>FR33</td>
      <td>The system could recommend the route with the shortest estimated travel time, in order to reduce the total duration of the journey.</td>
    </tr>
    <tr>
      <td>FR34</td>
      <td>The system could calculate the remaining distance to the destination station when the user is moving along the route, in order to determine proximity under 20 meters.</td>
    </tr>
    <tr>
      <td>FR35</td>
      <td>The system could send a proximity notification when the distance is less than 20 meters, in order to alert the user of arrival.</td>
    </tr>
  </tbody>
</table>
