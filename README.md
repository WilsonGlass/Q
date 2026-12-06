Software Development (CS4500) project at Northeastern University. The requirements are listed on the course <a href="https://felleisen.org/matthias/4500-f23/index.html">website</a> under 'Project Milestones'.

<b>Install dependencies</b>: pip install -r requirements.txt

<b>To host a server</b>: ./xserver port# < Tests/n-server-config

<b>To connect multiple clients</b>: ./xclients port# < Tests/n-client-config

<b>All UML Diagrams:</b>


Common
![Common](Q/Common/common_class_diagram.png)

Player
![PlayerMap](uml.png)

Server
![Remote Class Diagram](Q/Server/server_interaction_diagram.png)

Client
![Client Class Diagram](Q/Client/client_class_diagram.png)

Client Interaction
![Client Interaction Diagram](Q/Client/client_interaction_diagram.png)

<br>
<b>Remote Interaction Diagrams:</b>
<br>

Remote Signup Interaction
![Remote Signup Interaction Diagram](Q/Server/remote_signup.png)

Remote Turns Interaction
![Remote Turns Interaction Diagram](Q/Server/remote_turns.png)

Remote Request New Tiles Interaction
![Remote Request New Tiles Interaction Diagram](Q/Server/remote_new_tiles.png)

Remote Setup Interaction
![Remote Setup Interaction Diagram](Q/Server/remote_setup.png)

Remote Win Interaction
![Remote Win Interaction Diagram](Q/Server/remote_win.png)

