# Change log

| Date  | Author | Comment |
| --- | --- | --- |
| 01.11.2019 | Jannik Schwarz | Created the Wiki-Page |
| 03.11.2019 | Jannik Schwarz | Added use cases and the first issue of the product environment |

# Introducction
## Product Environment

The application consists of two large seperated modules. The frontend, which will display all the information to the user in a web browser. And the backend, which will feed information to the frontend. 
The frontend is created in Angular. It will rely on the API provided by the backend to display information about the individual Profinet-devices in the local network. 
The backend of the application is a NodeJS server. It will provide a JSON-based REST API implementation maturity level 2.
The application will be installed on Windows 10 machines with an installer. The installer guides you through the installation process.
The application has a [manual](https://github.com/nicolasbreuni/Tinf18C_Team_2_Profinet_DCP_Client/wiki/Manual), describing the features and how to use the application. Steps like initialization (if needed) or a simple use case will be shown and explained.

The target environment for the application to run in is Windows 10. 
An optional goal is to make the application work on Linux as well.

## Use Cases

The use cases of the application are the searching of devices in the local network and returning a list of them to the user ( <UC.001> ) and also displaying detailed information about a chosen device out of the list ( <UC.002> ). 

Optional use cases are the configuration of devices from within the client ( <UC.003> ). 

### <UC.001> Search Devices

| Descriptor | Description |
| --- | --- | 
| Use Case Objective | The server handles the frontend request over an API-request. The server will start to listen for all Profinet-devices in the network. Then all found devices will be send back to the frontend in form of a list or array |
| System Boundary | The system is bound to the local network of the server |
| Precondition |The connection to the network is required |
| Involved Users | Angular Frontend, NodeJS Server |
| Triggering Event | A click on the "Search Devices" button |

### <UC.002> Display detailed data of device

| Descriptor | Description |
| --- | --- | 
| Use Case Objective | The frontend displays the information of one of the found devices. Information like the IP-address and name of the device are shown. |
| System Boundary | The frontend is limited to the list of devices it received by the server. |
| Precondition |A list of devices must have been sent back to the frontend |
| Involved Users | Angular Frontend, NodeJS Server |
| Triggering Event | Selecting a device |

### <UC.003> Display Save changes to device configuration

| Descriptor | Description |
| --- | --- | 
| Use Case Objective | The objective is to save the new configuration of a selected device. Changes like a different IP-address or name are to be used by the device from that point on. |
| System Boundary | The operation is limited to the selected device. |
| Precondition | A user must have selected a device, changed the configuration, and a connection to the device is needed. |
| Involved Users | Angular Frontend, NodeJS Server, the selected device |
| Triggering Event | A click on the "Save new configuration" button |

### The Use Case Diagram
![The use case diagram](https://user-images.githubusercontent.com/44731247/68088551-a16b7380-fe60-11e9-90c8-033d8a3d322f.png)

# Product Requirements
## /LF10/

[GUI Ausschnitt mit beschreibung]

| Input field | Value Range |
| --- | --- |
| Searcch Device  | String with 0 to 50 letters |

## /LF20/

[GUI Ausschnitt mit beschreibung]

| Input field | Value Range |
| --- | --- |
| Searcch Device  | String with 0 to 50 letters |


# Product Data

![Data Interfaces](https://user-images.githubusercontent.com/44731247/68089998-1e054e80-fe6f-11e9-9002-f7d1ceea6a5b.png){:height="150%" width="50%"}

## /LD10/
## /LD20/

# Non-functional Requirements
Dinge wie Usability, Effizienz, Maintance, Security, ...

# References

# Glossar
Angular
NodeJS

