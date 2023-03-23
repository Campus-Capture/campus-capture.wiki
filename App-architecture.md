The app architecture has been modeled using LucidChart and can be found here: https://lucid.app/documents/embedded/171e2247-2793-4412-a71d-edc7d01bd5b2

## Accessing the FirebaseDatabase instance

To access the database instance get it from the application context (a class instanciated before any Activities allowing to maintain a shared application wide state) using :

```
AppContext context = (AppContext)ApplicationProvider.getApplicationContext();
context.getFirebaseDB()
```

To access the context and set the instance of the database to use the emulator during unit tests you can use :
```
AppContext context = (AppContext)ApplicationProvider.getApplicationContext();
context.getFirebaseDB().useEmulator("127.0.0.1", 9000);
```

## Remark

The application context class need to be specified in the manifest using
`android:name=".AppContext"`
in the application section
