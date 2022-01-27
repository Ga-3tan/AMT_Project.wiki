## Architecture Diagram

![](images/architecture/ArchitectureDiagram.jpg)

> Project structure containing the network infrastructure and the internal structure of the AWS machine (Application Server).
>
> The details of the authentication service seen in the diagram can be found here : https://github.com/Alessandro-AP/JWTAuthentication

The application  has been designed following the principles of architectural patter **Model-View-Controller (MVC)**. Currently, the project is served on an AWS server within a private network managed by the Scrum Master, to connect to the machine you need to connect via SSH to the public address of the DMZ and forwarding of port **8080** of the server **10.0.1.11**, then the site will be accessible at the address `localhost:YOUR_PORT`. 

> To perform these manipulations you need to know the SSH private keys, you can request them by contacting the [team](https://github.com/Ga-3tan/AMT_Project/wiki/Team).



## Non-functional Requirements

Non-functional requirement for the project are:

| Quality Attribute | Description                                                  | Target                                                       |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| [Performance]     | [Transaction Response Time]                                  | [2 seconds]                                                  |
| [Availability]    | [System Uptime]                                              | [99.9]                                                       |
| [Throughput]      | [Number of requests/transactions per second at peak time]    | [1000 RPS]                                                   |
| [Auditability]    | [Ability of the application to show what has happened to it, who did it and when] | [A log file that captures the event with the timestamp]      |
| [Reliability]     | [Mean time to recovery]                                      | [System should be able to recover from failure under 5 mins] |
| [Usability]       | [Usability can be described as the capacity of a system to provide a condition for its users to perform the tasks safely, effectively, and efficiently while enjoying the experience] | [Browsers: Chrome, IE, Firefox] <br />[Screen Size]          |

