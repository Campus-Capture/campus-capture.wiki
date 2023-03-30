So far what I have understood

- using typescript will give you errors with imports because "it's not a module" whatever that means so js is a better choice for the moment (also you need to compile your code before deployement or smth)
- don't use a linter because it want your death and will prevent you from deploying if there is a single minor problem
- scheduled functions use the pubsub service and event if there is an emulator for it you can install it doesn't work specifically for them
- you need to specify the region for scheduled function else it's not happy and will refuse to work 
`functions.region('europe-west1').pubsub.schedule(...`
- to deploy use the functions use `firebase deploy --only functions`
- if it absolutely wants to run a "linter" and "build" script before deployement you can put
```   
"scripts": {
    "lint": "",
    "build": "",
    ...
``` 
in `package.json`