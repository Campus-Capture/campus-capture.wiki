So far what I have understood

- using typescript will give you errors with imports because "it's not a module" whatever that means so js is a better choice for the moment (also with ts you need to compile your code before deployement or smth)
- don't use a linter because it wants your death and will prevent you from deploying if there is a single minor problem (like a string using ' instead of ")
- scheduled functions use the pubsub service and even if there is a pubsub emulator that you can install, it doesn't work specifically for scheduled functions, you can use the firebase shell to manually simulate call to your functions
(cf this SO post [https://stackoverflow.com/questions/62759093/how-to-invoke-firebase-schedule-functions-locally-using-pubsub-emulator](https://stackoverflow.com/questions/62759093/how-to-invoke-firebase-schedule-functions-locally-using-pubsub-emulator))
- you need to specify the region for scheduled functions else it's not happy and will refuse to work 
`exports.scheduledFunction = functions.region('europe-west1').pubsub.schedule(...`
- to deploy the functions use `firebase deploy --only functions`
- if it absolutely wants to run a "lint" and "build" script before deployement you can put
```   
"scripts": {
    "lint": "",
    "build": "",
    ...
``` 
in `package.json`