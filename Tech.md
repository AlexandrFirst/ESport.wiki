# Architecture

_**Backend**_ of this project contains 6 services

- [Identity](https://github.com/AlexandrFirst/ESport/tree/master/IdentityV2)
  - Technologies: C#, ASP.NET Core 6, EF Core, MSSQL Server
- [Gateway](https://github.com/AlexandrFirst/ESport/tree/master/GateWay)
  - Technologies: C#, ASP.NET Core 6, [Ocelot](https://github.com/ThreeMammals/Ocelot)
- [Competition](https://github.com/AlexandrFirst/ESport/tree/master/esport.competitions)
  - Technologies: NestJS, Mongo
- [Userworkflow](https://github.com/AlexandrFirst/ESport/tree/master/UserWorkflow.Api)
  - Technologies: C#, ASP.NET Core 6, EF Core, MSSQL Server, Google Storage
- [Streaming service](https://github.com/AlexandrFirst/ESport/tree/master/StreamingService)
  - Technologies: C#, ASP.NET Core 6, EF Core, MSSQL Server, [Kurento Media Server](https://doc-kurento.readthedocs.io/en/latest/user/intro.html), SignalR
- [Message service](https://github.com/AlexandrFirst/ESport/tree/master/MessageService)
  - Technologies: C#, ASP.NET Core 6, SendGrid

_**Frontend**_ contains of two parts:

- [Web frontend (main part)](https://github.com/AlexandrFirst/ESport/tree/master/esport.ui2)
  - Technologies: NestJs, GoogleCaptchaV3
- [Frontend for streaming (integrates in main part)](https://github.com/AlexandrFirst/ESport/tree/master/esport.stream.ui)
  - Technologies: Angular 15

## Details

_Identity_ is responsible for authorization and authentication

_Gateway_ - for authenticating/authorising requests and redirecting them to other services

_Competition_ contains logic for conducting sport events

_Userworkflow_ contains main api for managing staff, its timetable and other related entities (like exercises for trainees, gyms information and so on)



# Deploy