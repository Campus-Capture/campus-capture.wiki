If you want to test you code with the Firebase emulator, you first have to install and setup the Firebase emulator suite:
 - https://firebase.google.com/docs/emulator-suite/install_and_configure

(You can set up for realtime database, authentication and functions (language: typescript))

Then when all is installed, you can launch the emulators in the command line in the root folder of the repository with:
```
firebase emulators:start
```
Once the emulators are launched, you can open a browser and go to this URL:
**http://127.0.0.1:4000/**

You should see now an interface with all the emulators available.

## For the AuthenticationActivity tests

Go to the authentication tab and add the following user:
 - Name : Andy Murray
 - Email : andy.murray@epfl.ch
 - Password : ScotlandBelongsToItself

Note: Do not touch the other fields

Now go on the AuthenticationActivityTest class and launch the tests. Normally all should be ok.

Warning: Run the tests on the **phone emulator**,  not on your real device. Otherwise, the app would not find the Firebase emulator and you would lost several hours trying to find out why the duck this shippy emulator is not working and trust me, it is a little bit upsetting.

Note: If you want to rerun tests, remove Rafael Nadal from the authentication emulator.

## For your tests

Connect to the authentication emulator at the beginning of your test class:
```
@BeforeClass
public static void setup() {
    //Set emulators
    AppContext context = ApplicationProvider.getApplicationContext();
    context.getFirebaseAuth().useEmulator("10.0.2.2", 9099);
}
```

Follow the preceding instruction to add Andy Murray and remove Rafael Nadal if necessary.

You can put 'context.getFirebaseAuth().signOut();' at some places to ensure the user is logged out.