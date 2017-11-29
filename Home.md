# ![Hapi Maily](http://i.imgur.com/Ko5GT7a.png?1) Hapi Maily

This is a plugin for sending out emails by defining a custom handler. When the route is hit, an
email is sent to the user in the email attribute of the payload.

## Install

You can add the module to your Hapi Server using npm or yarn
```sh
npm install hapi-maily --save
# or
yarn add hapi-maily
```

## Quick Start

In your Hapi apps main JavaScript file add the following code to a created Hapi server object.
You will also add the routes for your API as described on the [hapijs documentation](http://hapijs.com).

For an example server see the [example hapi server](https://github.com/joshferrell/hapi-maily/tree/master/server). To see a simple implementation.
