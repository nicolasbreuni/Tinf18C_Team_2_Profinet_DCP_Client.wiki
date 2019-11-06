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
![Klassendiagramm](https://user-images.githubusercontent.com/44731247/68320234-df1a0780-00bf-11ea-8823-86f396dab009.png)


# Subsystemspecification

## <MOD-ID 1>: <DataHandler>

| Descriptor | Description |
| --- | --- |
| System requirements covered | LF10, LF20 |
| Usage | Gives validated data to the UI and checks for user input and stores retrieved data by the API-Caller as to not use the API everytime a button is clicked, but instead use once retrieved data |
| Access | GUI-Components |
| external data | API-Caller information |

## <MOD-ID 2>: <StorageHandler>

| Descriptor | Description |
| --- | --- |
| System requirements covered | -- |
| Usage | stores data retrieved by the API-Caller |
| Accessed by | DataHandler |
| external data | API-Caller information |

## <MOD-ID 3>: <API-Caller>

| Descriptor | Description |
| --- | --- |
| System requirements covered | LF10, LF20, LF30 |
| Usage | Sends and receives data from and to the frontend and backend |
| Access | DataHandler, API_Handler |
| external data | API_Handler, DataHandler |

## <MOD-ID 4>: <API_Handler>

| Descriptor | Description |
| --- | --- |
| System requirements covered | -- |
| Usage | Receives and answers API-calls from the frontend |
| Access | HTTP-Requests |
| external data | NetworkConnector, API_Caller |

## <MOD-ID 5>: <DataValidator>

| Descriptor | Description |
| --- | --- |
| System requirements covered | LF20 |
| Usage | Validates the data of devices |
| Access | API_Handler |
| external data | API_Handler |

## <MOD-ID 6>: <NetworkConnector>

| Descriptor | Description |
| --- | --- |
| System requirements covered | LF10, LF30 |
| Usage | Finds all devices in the network and communicates with them |
| Access | API_Handler |
| external data | API_Handler information, only when reconfiguring a device |

# Technical Concepts
## User Interface and ergonomy
When creating the UI simplicity was a key value we had in mind. All information should be easily accessable without much trouble. For that reason we thought to make a UI that guides the user through the application step by step.
The application will be used from left to right. Starting at the network, going to a list of devices and ending with details of a selected device. 

## Data Validation
For every entry there will be a type and validity test. The type test will find out what type of data, String or number or boolean, we're dealing with. The validity test looks at the plausability of values. For example an IP-adress must not be "0.0.0.0", as well as every IP-adress found must be in the same subnet.

## Configurability
The backend will be configurable with a config file. The IP-adress of the Profinet-System can be configured.
The frontend will be configurable when compiling. Then a IP or hostname can be set to connect to the backend.

## Parallelisation
## Internationalisation
Angular, the frontend framework, allows for support of internationalisation. With translation tables it is possible to use many different languages. 

## Testability

## Scalability
With containerisation our frontend and backend services can potentially be replicated indefinetly. Thusly the services could scale to near infinity, if the resources are given. So the only bottleneck visible at the moment is the Profinet-Bus.

## Availibility
Our services can be deployed on various servers and with help of load balancers grant a very high availibility.
The only reasons the availibility might get worse are a black out, taking out the Profinet-sytem, or a hardware defect.

# Referenzen 
# Anhang