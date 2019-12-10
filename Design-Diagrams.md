# Design Diagram I

![](https://github.com/AJSuchov/CS-Senior-Design/blob/master/Homework/Design%20Diagrams/Design%20Diagram%20I.PNG)

**Description:**

Design Diagram Level One shown above, represents the highest level of abstraction for this project. The components of this diagram are the Dive master/store putting information on app using phone, the information being sent to Unix server, the server generating a QR code, the regular diver scanning the QR code with phone, and all the dive logs that need the signature being updated with the signature. The app that will be used will have a section for dive masters and regular divers. The Unix server will hold the information of the dive master for future use as well as using that information for QR code generation. The diver can scan the QR code with camera on the phone given it is a smart phone. Which finally signs the dive logs. There is an example of a dive log in the documentation for what a dive log is as a lot of dive cards can be generated in one vacation.

# Design Diagram II

![](https://github.com/AJSuchov/CS-Senior-Design/blob/master/Homework/Design%20Diagrams/Design%20Diagram%20II.PNG)

**Description:**

Design Diagram Level Two shown above, shows a more in-depth description of each piece of the process as well as adds more information and steps to the server indicated by dark blue. The components that are included in this are the dive masters initial information entry to the app, information being received and processed by dive master, the database generating information to send back to dive master, the dive master receiving QR code generated on his phone, QR code being given publicly, regular diver scanning, and all the logs being updated. The dive master’s QR code will be generated on the phone and not from the server, the server will be processing what information given by the account information is needed and send it back to dive masters phone. The dive logs will be stored locally on the regular diver’s phone as for they can be accessed locally and do not need to reach a database incase cant get wifi on an island or area diving.

# Design Diagram III

![](https://github.com/AJSuchov/CS-Senior-Design/blob/master/Homework/Design%20Diagrams/Design%20Diagram%20III.PNG)

**Description:**

Design Diagram Level Three, as shown above is the diagram that is the most comprehensive and gives more insight into what will be in each part. The parts that were added from Design Diagram Level II are the representation that the QR Code can be scanned by the regular diver either by phone to phone or a physical copy the dive master has provided, another box in the server representing that files will be added to a database that will have them for record purposes, and more information on each section. The information from dive master will make its way to being store on the database before it will be use for QR code generation on the dive master’s phone. Also, the increase of ease to get the signature is that there can be both a physical copy the dive master can have on them or they can pull out their phone and bring the code up. 