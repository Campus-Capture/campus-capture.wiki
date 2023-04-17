So you want to add an API key that no one outside should be able to see. Easy!

1. First, add the key in your local key registry, which is contained in `app/tokens.dat`. This file may not be visible from inside of Android Studio, so you might have to edit it some other way. Inside, you want to add a new line with the label for your key, for example `NUCLEAR_ACCESS_CODES`, then a colon, and finally the key. The whole thing should look like this:

```
...
NUCLEAR_ACCESS_CODES: Welcome to Fallout New Vegas boy
...
```

Note that leading and trailing spaces are trimmed off. Once you've done that, let your colleagues know that you've added an API key to the registry, so that they can update their own local files. Note that if a specific key can't be found, an exception is raised.

2. In the `build.gradle` file for the app module, under `buildTypes`, `debug`, add a `resValue` field similar to the one already present. This will add your key at runtime to the `strings` resource so that you can reference it from there in your `.xml` files and Java classes. Name it the same as your label in the previous step, and make sure you use the label when calling `getAPIKey()`. Like this, your local API key should be correctly configured.

3. To add the API key to Cirrus, you need to open the Cirrus settings page of the repository which can be found [here](https://cirrus-ci.com/settings/repository/6221138678775808). Take your API key and paste it into the text field under 'Secured Variables'. This will encrypt the key so that it is not readable in Cirrus' build config, but Cirrus will be able to decrypt and use it once it builds the app. When you press 'Encrypt', it will output a string of the form 'ENCRYPTED[hexhexhexhex]'. Copy that and open the `.cirrus.yml` file in the root directory of the project. Once again, Android Studio may not display it so open it with your file explorer. Then, in that file, under `end`, add a new field with your label and the encrypted value you copied earlier.

Done! Now you can access your API key by referencing its label in the strings resources, without sharing it with the whole internet.