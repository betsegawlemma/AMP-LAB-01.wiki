### Create Project
1. Create a new Project on Android Studio 3.3 by selecting `File->New->New Project`
2. Select `Empty Activity` and press `Next` button
3. On the next dialog, give it a `Name` - for example `ListDetailApplication`
4. Specify `Package name` and `Save location`
5. Make sure to select `Kotlin` as `Language`
6. You can accept the default `Minimum API level`
7. Make sure to select `Use Androidx artifacts`
8. Then press `Finish` button
### Add support library to use `RecyclerView`
1. Open the `build.gradle` file for your app module
2. Add the support library shown below to the [dependencies](https://github.com/betsegawlemma/AMP-LAB-01/blob/master/app/build.gradle) section

    `implementation 'com.android.support:recyclerview-v7:28.0.0'`


3. Sync Project with gradle file by pressing `Sync Now` button at the top

### Add RecyclerView to your layout
1. Go to the `activity_main.xml`file already created inside `res/layout` directory
2. Remove the default `TextView` widget and replace it with the RecyclcerView shown below

`<androidx.recyclerview.widget.RecyclerView`
            `android:id="@+id/recycler_view"`
            `android:layout_width="match_parent"`
            `android:layout_height="match_parent"`
            `android:scrollbars="vertical" />`

3. You should have something similar to [this](https://github.com/betsegawlemma/AMP-LAB-01/blob/master/app/src/main/res/layout/activity_main.xml)

