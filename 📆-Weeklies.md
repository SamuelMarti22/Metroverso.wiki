

## Weekly 1: 25 Jul 2025
In this first meeting, we compiled the tools required for software development, with MapBox, Turf, and D3 being the main ones identified. We also assigned the exploration and understanding of each tool among the team members. Additionally, we reviewed the Delivery 1 template and divided the sections to be completed by each member.

| Member  | What have you planned for this week?             |
|---------|--------------------------------------------------|
| **David Gutierrez Leal** | I'm going to research MapBox and Turf, vital tools for the project, and work on the third point of the first delivery.                                                |
| **Johan Samuel Rico Nivia**  | I plan to explore Mapbox and Turf to understand how we can visualize metro routes and perform geospatial calculations. I will also work on Section 1 of Delivery 1.                                                |
| **Laura Andrea Castrillón Fajardo** | Review and understand the MapBox tool to identify how it can support software development. In addition, review Delivery, specifically point 2, and continue progressing on its development.      |
| **Laura Restrepo Berrio** | This week, I plan to explore and understand the capabilities and usage of MapBox. Additionally, I will work on developing Section 1 of Delivery 1, which corresponds to the part I was assigned.   |
| **Samuel Martínez Arteaga** | For this week, I planned to research some tools, such as Mapbox and D3, to create a more user-friendly map visualization. I also began working on item 2 from Delivery 1. |


## Weekly 2: 01 Agu 2025
During the team's weekly meeting, each member presented the progress made during the previous week and their plans to continue with the project's development. Significant progress was evident in the exploration and understanding of key tools such as MapBox, Turf, and D3. This led to the start of functional testing of the tools and the initial division of functionalities to be developed throughout the week.


| Member                             | What work did you complete last week?                                                                                               | Are you facing any problems or issues?                                                                                       | What have you planned for this week?                                                                                                                       |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **David Gutierrez Leal**          | The product requirements have been reviewed.                                                                                         | I need to practice using the MapBox, Turf, and D3 tools.                                                                    | Become familiar with the tools and start developing functional requirements.                                                                               |
| **Johan Samuel Rico Nivia**       | Continued researching how Mapbox and Turf work and how we can use them in our project.                                               | Not yet.                                                                                                                    | Start working on a system requirement related to detecting how close the user is to the metro system.                                                     |
| **Laura Andrea Castrillón Fajardo** | Researched tool, ran proof-of-concept tests, and progressed on delivery part.                                                        | Some proofs of concept were more difficult to understand.                                                                   | Fulfill system requirements and define Django structure.                                                                                                  |
| **Laura Restrepo Berrio**         | Reviewed requirement on multiple transfers, analyzed detection using graph structures, and researched Django and Mapbox integration. | No major issues, but needs to define station and line representation clearly.                                               | Start developing logic to detect transfer stations and learn to integrate Mapbox for visualization.                                                      |
| **Samuel Martínez Arteaga**       | Studied MapBox and D3, implemented functionalities to recognize location through user input, committed on personal branch.           | Initially struggled with tools, but now has better understanding. Still refining details and exploring tech applications.   | Finish mastering MapBox and D3, start learning Turf, and continue developing assigned requirements.                                                       |

## Weekly 3: 05 Agu 2025
During the team's weekly meeting, each member presented and explained the functionalities they have been developing, in order to discuss how to integrate them and address any issues encountered, with the goal of solving them collaboratively.

The team also reviewed the progress on Delivery 1, which is scheduled to be reviewed by the monitor on Wednesday.

| Member                           | What work did you complete last week? | Are you facing any problems or issues? | What have you planned for this week? |
|----------------------------------|----------------------------------------|----------------------------------------|---------------------------------------|
| **David Gutierrez Leal**         |I almost fully completed item 3 of the first delivery and familiarized myself with the tools needed to work on this project, which allowed me to finish two of my three functionalities, now under review.                                        |Writing functionalities in the form of requirements can be confusing, and I am also finding it challenging to define constraints for the project.                                        |I plan to finish my assigned item for the first delivery, complete my remaining functionality, and, if possible, assist my teammates with anything they might need. |
| **Johan Samuel Rico Nivia**      | I made the user’s location appear on the map and started working on the feature that adds the nearest metro station to the route when the destination is not within the metro system. | Yes. The user’s location obtained through the browser can fail sometimes. Also, when trying to create a route from a metro station to the destination point, there’s an issue because our stored metro stations don’t include pedestrian paths. This makes the API snap the route to the nearest available path, which is often incorrect. We need to add pedestrian path points for each metro station. | Finish the current requirement and start working on another one that allows the user to select one of the three closest stations, which could also be used to select metro stations. |
| **Laura Andrea Castrillón Fajardo** |Implemented route creation from a start point to a destination, generating the set of coordinates to traverse and sending it to the map.html interface for visualization.Built the feature to compute and display the 3 nearest stations/points, rendering them on the map.   | Faced challenges passing the route geometry to the view because the routing logic lives in a utils/*.py module. This required sending parameters from the view to the route-calculation function and returning the computed path back to map.html in a consistent way.  | Polish the remaining details of the features.Finish the pending items for Delivery 1 and the demo video. Incrementally merge these features into main (with tests and reviews).                                      |
| **Laura Restrepo Berrio**        | Last week, I implemented the assigned functions and improved the visual design by adjusting the CSS, enhancing both presentation and usability of the interface.                                       |   I am not currently facing any major technical issues; development is progressing as planned.                                     | This week, I plan to perform functional and usability testing to ensure the correct operation of the features and the consistency of the design, as well as refine visual details if necessary. I will also continue learning and practicing Mapbox for future integrations.                                      |
| **Samuel Martínez Arteaga**      |I finished most of my assigned requirements, moving them to the testing phase, and worked quite a bit on the delivery.|This week I didn't have any major difficulties.|This week I plan to definitively implement the functionalities to the main, so that they are 100% in the project. In addition, I plan to start and make significant progress on my last functionality.|


## Weekly 4: 13 Agu 2025
In the meeting, the final points for the presentation of the first delivery were reviewed, the division of the presentation was defined, and the decision on the new Scrum Master was made.



| Member                           | What work did you complete last week? | Are you facing any problems or issues? | What have you planned for this week? |
|----------------------------------|----------------------------------------|----------------------------------------|---------------------------------------|
| **David Gutierrez Leal**         |       I completed the development of the feature that guides users on how to correctly perform a station transfer and updated the style of the route presentation.                                |          I haven’t encountered any difficulties this week.           | This week, I was assigned the role of Scrum Master. I plan to continue following the best practices established by our previous Scrum Master and to further research the responsibilities of this role so I can provide the greatest possible value to the team.  |
| **Johan Samuel Rico Nivia**      | I implemented the walking route from the origin and destination points to the nearest metro stations, so the route can continue through the metro system from there. | No issues this week. | I will finish my last requirement, allowing the user to select one of the three closest points as the origin. Additionally, we will plan the development for the next sprint. |
| **Laura Andrea Castrillón Fajardo** |I finished the features defined for this sprint and we combined the features done by the team, first in test and then in the main branch.  |Because we used a bad practice for the separation of branches/jobs doing the merge we had conflicts. |For this week we plan the development of the next sprint. |
| **Laura Restrepo Berrio**        | I completed the implementation of the functions assigned to me and improved the CSS to enhance the interface’s appearance and consistency. I also supported the integration process with the main branch to ensure everything worked smoothly. | I did not encounter significant problems |  Continue with the development of new functionalities for the next sprint, maintain regular integration with the main branch, and collaborate closely with the team to ensure a smooth workflow |
| **Samuel Martínez Arteaga**      | This week I finished the routing process and the input of the start location and end location via a button. | The most complicated part this week was the transfers, fixing them at low level, but I managed to overcome that difficulty. | For next week we are going, as a team, to define the objectives and requirements to develop during the next sprint.|

## Weekly 5: 22 Agu 2025
In this weekly meeting, we reviewed the requirements we had in order to select those that we are going to develop for Sprint 2. Likewise, the corresponding requirements were assigned to each team member, and we also took a quick look at the content of Deliverable 2.



| Member  | What have you planned for this week?             |
|---------|--------------------------------------------------|
| **David Gutierrez Leal** |                This week, I plan to start reviewing and working on the requirements assigned to me for this sprint, as well as taking an initial look at Deliverable 2.                                |
| **Johan Samuel Rico Nivia**  | I plan to start implementing the language configuration features and work on organizing the code developed so far.                                                |
| **Laura Andrea Castrillón Fajardo** | After defining the requirements for this sprint, I will begin to implement them, prioritizing the one that was left unfinished in the last sprint (Visualization of the connection of source and destination nodes)     |
| **Laura Restrepo Berrio** |   |
| **Samuel Martínez Arteaga** |After defining the requirements that each of us will develop in the sprint, and having done a little reflection on things to change, I will begin to implement my new functionalities, improving the route weights, taking into account time and not distance (because different transports have different speeds).|



