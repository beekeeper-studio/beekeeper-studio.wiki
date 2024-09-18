# Overview
* The utility process acts like a server for Beekeeper, and has all native node modules within it.
* All interaction with the utility process from the frontend is done through the `UtilityConnection`, which is available globally through a Vue plugin. In Vue files you can access it through `this.$util`, in other JavaScript and TypeScript files, it can be accessed by importing vue and access the object on the prototype: `Vue.prototype.$util`.
* All communication with the utility process is done through a `MessageChannel`, with every renderer process getting its own channel that sends to the same utility process.
# Utility Process
* This process is started when the main process starts up, in `apps/studio/src-commercial/entrypoints/main.ts`. The entrypoint for the utility process is `apps/studio/src-commercial/entrypoints/utility.ts`, but this is just general code for hooking up handlers, managing replies (for errors and returns), and for initializing state for any renderer processes that are spawned (one for each window).
	## Handlers
	* All handlers are found in `apps/studio/src/handlers/` and `apps/studio/src-commercial/backend/handlers` (the only difference being the licensing of the file), they include an interface for typechecking, and an object that implements that interface. Both are exported, with the interface being used in `handlers.ts` for the main object type, and the handlers object being used in `utility.ts` to create the final handlers object.
	* This is where most of the utility process code is. Handlers are split into several different files for convention and ease of navigation (hopefully), with each section having a prefix (eg. connection handlers all start with `conn/`, so to create a connection you send a request to the `conn/create` handler)
	* All handlers take a single object as a parameter, which is then destructured (eg. `async function({ id }: { id: string })`). The `sId` (state id) is added to every argument object, so if it is needed in a handler, you can just add it to the destructured arguments.
	* Anything returned from the handler will be sent back to the frontend.
	* Likewise any errors thrown to the top level of the handler will be returned to the frontend and thrown from `UtilityConnection`.
	## State
	* The state object is found `apps/studio/src/handlers/handlerState.ts`. A state object is constructed for every renderer instance and stored in a `Map<string, State>` where the string is the `sId` that is assigned to that renderer instance.
	* If you wish to use state in a handler, import the `state` function from `handlerState.ts`, and call it with the `sId` from the arguments object.
	* Management of the state objects is done automatically in `utility.ts`, so you should not need to touch `newState` or `removeState`.
# Utility Process in the frontend
* All communication with the utility process from the frontend is done through `apps/studio/src/lib/UtilityConnection.ts`, but there is an abstraction over that in `apps/studio/src/lib/ElectronUtilityConnectionClient.ts` which is detailed below. All requests and replies are automatically logged with their id and name (when available)
	## Utility Connection
	* There are two main concepts here: sending requests and adding listeners.
	* The `send` method takes the `handlerName` and the `args` object (the names of properties must match what is destructured in the handler). This function returns a promise that will be resolved/rejected once the handler is run on the backend, and return/throw what was sent from the backend.
	* You can also use `addListener` to add a listener for a message sent from the utility process. It takes the `type` of the listener, which is the type that is passed to `postMessage` in the backend, as well as the `listener` which is a function of the type `(input: any) => void`. The listener will be run whenever a message of the `type` you passed in is received by the frontend. For an example, look at the `export/start` handler, and the listener added in the mounted hook of `apps/studio/src/components/export/ExportNotification.vue`. Also make sure to `removeListener` when you are done with it.
	## Electron Utility Connection Client
	* This is an abstraction over the Utility Connection which implements the same interface that `BasicDatabaseClient` does. This reduces the impact of these changes on the client, while still sending the requests to the utility process.
	* The instance is stored in the root store in place of the `BasicDatabaseClient`, if you need to make a direct call to the database client, do it through this interface.
	* If you intend to add public functionality to *any* database client, ensure you add it to `IBasicDatabaseClient` in `apps/studio/src/lib/db/types.ts` (this will show you other places you need to add that method), and you should add the appropriate handler in `apps/studio/src/handlers/connHandlers.ts` as well.
