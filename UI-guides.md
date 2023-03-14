# Adding fragments to the navigation drawer

Step by step procedure:
1. Create a new fragment class in the `com.github.Jenjamin3000.bootcamp` package; you can choose New > Fragment to pregenerate the class and XML files

2. Build your fragment according to your needs. The app currently has a test fragment implemented which can be accessed from the navigation drawer, and will display in teal what portion of the screen you have control over. If the margins do not fit your idea, hit me up and I'll try to manage it for you.

3. Add a label for your fragment in the `com.github.Jenjamin3000.bootcamp.Fragments` enum, this will allow the main activity to identify it when switching fragments.

4. Add the icon you want to be shown next to your fragment in the navigation drawer; either add your own in `res.drawable` or choose one of the pre-existing ones under New > Vector asset; try to follow the naming conventions of the other icons, like `gallery_icon.xml` or `settings_logo.xml`. In the icon selection screen, you can choose between different graphics like "Filled" or preferrably "outlined".

5. In the `com.github.Jenjamin3000.bootcamp.ui` package, create a new subdirectory with the name of your fragment.

6. Since an Android update destroyed the pre-fab way of making fragments with a ViewModel, copy over the two files from one of the other packages, like `NavTestFragment` and `NavTestViewModel` from the `com.github.Jenjamin3000.bootcamp.ui.test` package, and refactor them to a name more fitting to your application (for a `SettingsFragment` for example, refactor them to `NavSettingsFragment` and `NavSettingsViewModel`). Leave the code in these classes as-is.

7. In the `res.menu` directory, open the `activity_navigation_drawer_drawer.xml` file, and add a new `<item>` field; you can copy one of the other ones. Create a new ID for the `id` field, like `nav_settings` for example. Under `icon`, choose the icon you added previously to the `drawable` directory. Finally, add a title: it is recommended to add a field in the `res.values/strings.xml` file and then reference it here. This is the text will be shown on the right of the icon in the navigation drawer. The same has been done with the other items so you can inspire yourself there.

8. In the `res.navigation/mobile_navigation.xml` file, add a `fragment` clause like the others already present in the file.

9. In the `MainActivity`, you'll have to add the behavior to the activity to allow it to switch to your fragment. To do this, first add a new entry in the switch in the `openFragment` method; you can copy-paste one of the other switch cases, change the enum condition to the one you added in the `Fragments` enum, and finally change the class created to your own. Then, in the `onNavigationItemSelected` method, create a new case with the ID you defined in the previous step (if you had `nav_settings`, add `R.id.nav_settings` here), and open the right fragment. Do NOT forget to add a break statement in the switch cases you add to prevent unexpected behavior!

10. In the `com.github.Jenjamin3000.bootcamp.NavigationDrawerActivity` class, find where the app bar configuration is built and add the ID of your nav fragment to its arguments (something like `R.id.nav_settings`)

11. Finally, launch the app and check that you can freely switch between the different fragments. If it's not working for you, you can try and mimic the files of the other fragments already implemented to try and spot a bug. If it still doesn't work, hit me up and I'll try to help you since there's a non-zero possibility of me having made a mistake in this guide.