This document describes how to launch the local instance of the mediator inbox for the Aries agent. Pay your attention to the status of the current mediator inbox. It’s a temporary solution and it is NOT READY FOR PRODUCTION purposes. Also, this document  was written for MacOS users. If you have a different operating system, you will have to search out how to install required applications by yourself.

# Requirements

This section describes what you should have for launching your own mediator inbox instance.

If you are planning to modify the source code of mediator inbox, you will need to install the next dependencies:
* [Node.Js](https://nodejs.org/en/download/) is needed for running code because, the mediator inbox is written in [TypeScript](https://www.typescriptlang.org).
* Yarn is a package manager for Node.Js. Here you will be able to find the instruction how to install [it](https://yarnpkg.com/getting-started/install).

If you are going to only launch the mediator inbox without applying any changes, you will need to install Docker. You can find instruction how to install it [here](https://www.docker.com/get-started).

# Getting started

Current section is splitted into two subsections because you have two ways of working with the mediator inbox.

First of all, you should get source code of the mediator inbox:
```bash
$ git clone https://github.com/rusfearuth/mediator-inbox.git
$ cd ./mediator-inbox
```

## Launch manually

At this moment, you already have the project locally. Now you should install project dependencies. You can do it by means the next command:

```bash
# You should run this command in the mediator-inbox folder
$ yarn
```

If you have white IP address, you will be able to run project by the next command:

```bash
$ yarn run prod
```

As the result, you will see the next logs in a terminal:

```bash
[nodemon] 2.0.15
[nodemon] to restart at any time, enter `rs`
[nodemon] watching path(s): *.*
[nodemon] watching extensions: ts,json
[nodemon] starting `ts-node ./src/server.prod.ts`
Server running on 5050
```

Your instance of inbox server is available at http://{your white ip address}:5050

If you don’t have the white IP address, you will have to use the next command:

```bash
$ yarn run dev
```

As the result, you will see the next logs in a terminal:

```
[nodemon] 2.0.15
[nodemon] to restart at any time, enter `rs`
[nodemon] watching path(s): *.*
[nodemon] watching extensions: ts,json
[nodemon] starting `ts-node ./src/server.dev.ts`
Server is ready to use.
Local URL: http://localhost:5050
Public URL: https://1eaed2ba877b.ngrok.io
```

As you can see, you could get access to the mediator inbox by means http://localhost:5050 from the local computer or by means https://1eaed2ba877b.ngrok.io from any other computers.

## Launch in Docker

If you just need to launch your own instance of the mediator inbox, you will be able to use the next command:

```bash
# You should run this command in the mediator-inbox folder
$ docker compose up inbox-devdocker compose up inbox-dev
```

As the result, you will see long logs with last 3 lines like these:

```bash
inbox-dev_1  | Server is ready to use.
inbox-dev_1  | Local URL: http://localhost:5050
inbox-dev_1  | Public URL: https://99ab-95-188-33-190.ngrok.io
```

As you can see, you could get access to the mediator inbox by means http://localhost:5050 from the local computer or by means https://99ab-95-188-33-190.ngrok.io from any other computers.