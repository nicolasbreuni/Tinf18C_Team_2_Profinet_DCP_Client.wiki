# Introduction
## Glossary

# System Overview 
## System environment
The application is not dependent on other applications in the environment as it draws all the information it uses from the hardware connected to the network.

## Hardware environment
Expected is a Profinet-network. That means the application is running on a machine which is in a network with profinet devices.

## Softwareumgebung
The application is platform indipendent, though it will be developed with Windows 10 in mind. NodeJS and Angular are required.

# Architectural Concept
## Quality 
### Efficiency 
- The application responds with a list of devices in the network within 0.2 seconds.

### Portability
- The application can be used on many different machines. The platform indipendent nature of NodeJS and Angular allow for a quick and easy solution on most operating systems.

### Reliability
- Before changing values of a device, the entered parameters will be checked for correctness by the server. Misconfiguration will be reduced to a minimum by this procedure, helping with possible data faults and system reliability.

### Usability
- The minimalistic design makes it easy to navigate the client and quickly understand the application. 
- Without an overloaded interface the application will be easy to understand.

## Architectural Model
![Schichtenmodell](https://user-images.githubusercontent.com/44731247/68297779-183e8180-0098-11ea-82ef-c664f450bd75.png)
The layered model as chosen to display the system architecture because it gives a clear overview over the topology of requests. The client sends requests to the server. The server then either communicates with the network it is in and waits for responding devices before responding itself, or responds to the request directly with already gathered information.

# Systemdesign 
[Klassendiagramm]


# Subsystemspecification
## <MOD-ID 1>: <name of module>
Mit Ablaufdiagramm o.ä.

# Technical Concepts
## Persistence 

## User Interface and ergonomy
When creating the UI simplicity was a key value we had in mind. All information should be easily accessable without much trouble. For that reason we thought to make a UI that guides the user through the application step by step.
The application will be used from left to right. Starting at the network, going to a list of devices and ending with details of a selected device. 

## Transaction Control
## Session Control
## Communication with other IT-Systems
## Deployment
## Data Validation
## Exception Handling
## Logging
## Configurability
## Parallelisation
## Internationalisation
## Migration
## Testability
## Scalability
## Availability
# Referenzen 
# Anhang