# Architecture

_**Backend **_ of this project contains 6 microservices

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

# Deploy