# Step 1: retrieve the default events list & display it
1. Add the Volley library to the `build.gradle` file of the app`folder`
2. Complete the `reset` method of the `MainActivity` class
3. Add Internet permission to the `AndroidManifest.xml` file
4. Replace the root `FrameLayout` with a `ListView` in the `activity_main.xml` layout file
5. In the meanwhile, create a `row_main.xml` layout file & complete it to fit the example below
![](row_main.png)
6. Create a `MainAdapter` class inheriting from `ArrayAdapter` & override its `getView` method
7. Finally, complete the `onCreate` & `reload` methods of the `MainActivity` class

# Step 2: start a new activity to create an event
2. Create a `menu_main.xml` menu file & complete it
3. Override the `onCreateOptionsMenu` & `onOptionsItemSelected` methods of the `MainActivity`
4. Declare the `CreateActivity` in the `AndroidManifest.xml` file
5. Complete the `fragment_detail.xml` layout file to fit the example below
![](fragment_detail.png)
8. Instead of typing in the date `EditText`, set its `editable` attribute to `false` & show a `DatePickerDialog` when clicking on it & when it is focused. Then, set the date `EditText` with the selected date
9. Complete the `onCheckOptionsItemSelected` method of the `CreateActivity` class
10. Finally, override the `onActivityResult` method of the `MainActivity`class