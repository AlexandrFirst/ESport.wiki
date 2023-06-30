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
  - Technologies: C#, ASP.NET Core 6, [SendGrid](https://sendgrid.com/)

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

_Streaming service_ is responsible for setting up streams and their recordings. Implemented with [Kurento Media Server](https://doc-kurento.readthedocs.io/en/latest/user/intro.html) and SignalR. For storing recorder videos _Google Cloud Storage_ is used

_Message Service_ is used for sending emails to users. [SendGrid](https://sendgrid.com/) is chosen as an email service provider

---

_Frontend_ is written with **NestJs** as the main view and **Angular 15** as the _event streaming_ part. For protecting frontend from bots and spam _Google captcha V3_ is used

---

**Component diagram**

The general component diagram 

![image](https://github.com/AlexandrFirst/ESport/assets/50964369/e07206bb-5082-4065-8526-aff7f0f5c242)

# Deploy

For building and assembling the application we use docker-compose. Add images can be found in [deploy](https://github.com/AlexandrFirst/ESport/tree/master/deploy) folder. Docker compose file for production - [docker-compose.yaml](https://github.com/AlexandrFirst/ESport/blob/master/docker-compose.yml) and for [local](https://github.com/AlexandrFirst/ESport/blob/master/docker-compose-local.yml) environment
> To run locally you have to generate local certificates and place them near the usual ones (they can be found in .cerf folders in each of the projects)