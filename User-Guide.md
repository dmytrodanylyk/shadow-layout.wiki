## User Guide

### Integration

The lib is available on Maven Central, you can find it with [Gradle, please]

```gradle
dependencies {
    compile 'com.github.dmytrodanylyk.shadow-layout:library:1.0.1'
}
```

### Usage

Samples below are available in [sample project](https://github.com/dmytrodanylyk/shadow-layout/blob/master/app/src/main/res/layout/activity_main.xml)

**Available attributes**

```xml
<declare-styleable name="ShadowLayout">
    <attr name="sl_cornerRadius" format="dimension"/>
    <attr name="sl_shadowRadius" format="dimension"/>
    <attr name="sl_shadowColor" format="color"/>
    <attr name="sl_fillColor" format="color"/>
    <attr name="sl_dx" format="dimension"/>
    <attr name="sl_dy" format="dimension"/>
</declare-styleable>
```

**Floating Action Button** with centered shadow.

![](https://raw.githubusercontent.com/dmytrodanylyk/shadow-layout/dev/screenshots/fab-1.png)

```xml
<com.dd.ShadowLayout
        android:layout_marginTop="16dp"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:sl_fillColor="#ff2195f2"
        app:sl_shadowRadius="4dp"
        app:sl_shadowColor="#AA000000"
        app:sl_dx="0dp"
        app:sl_dy="0dp"
        app:sl_cornerRadius="56dp">

    <ImageButton
            android:layout_width="56dp"
            android:layout_height="56dp"
            android:src="@drawable/ic_add_white"
            android:background="@drawable/fab_selector"
            tools:ignore="ContentDescription"/>

</com.dd.ShadowLayout>
```

Explanation

- `app:sl_cornerRadius="56dp"` - set corner radius to the same value as child view size to make it circle.
- `app:sl_dx="0dp"` `app:sl_dy="0dp"` - center shadow.
- `app:sl_shadowColor="#AA000000"`- shadow color.
- `app:sl_shadowRadius="4dp"`- shadow radius (shadow distance and bluer - works as `elevation`)
- `app:sl_fillColor="#ff2195f2"` - shadow view inner fill color

**Floating Action Button** with offset shadow.

![](https://raw.githubusercontent.com/dmytrodanylyk/shadow-layout/dev/screenshots/fab-2.png)

```xml
<com.dd.ShadowLayout
        android:layout_marginTop="16dp"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:sl_fillColor="#ff2195f2"
        app:sl_shadowRadius="4dp"
        app:sl_shadowColor="#AA000000"
        app:sl_dx="2dp"
        app:sl_dy="2dp"
        app:sl_cornerRadius="56dp">

    <ImageButton
            android:layout_width="56dp"
            android:layout_height="56dp"
            android:src="@drawable/ic_add_white"
            android:background="@drawable/fab_selector"
            tools:ignore="ContentDescription"/>

</com.dd.ShadowLayout>
```

Explanation

- `app:sl_dx="2dp"` `app:sl_dy="2dp"` - offset shadow to right and bottom for `2dp`.

**Raised Button** with centered shadow.

![](https://raw.githubusercontent.com/dmytrodanylyk/shadow-layout/dev/screenshots/raised-1.png)

```xml
<com.dd.ShadowLayout
        android:layout_marginTop="16dp"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:sl_fillColor="#ff2195f2"
        app:sl_shadowColor="#AA000000"
        app:sl_cornerRadius="2dp">

    <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:minWidth="88dp"
            android:minHeight="36dp"
            android:gravity="center"
            android:textColor="@android:color/white"
            android:background="@drawable/raised_selector"
            android:textAppearance="@style/TextAppearance.AppCompat.Button"
            android:text="@string/Button"/>

</com.dd.ShadowLayout>
```

**Raised Button** with offset shadow.

![](https://raw.githubusercontent.com/dmytrodanylyk/shadow-layout/dev/screenshots/raised-2.png)

```xml
<com.dd.ShadowLayout
        android:layout_marginTop="16dp"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:sl_dx="2dp"
        app:sl_dy="2dp"
        app:sl_fillColor="#ff2195f2"
        app:sl_shadowColor="#AA000000"
        app:sl_cornerRadius="2dp">

    <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:minWidth="88dp"
            android:minHeight="36dp"
            android:gravity="center"
            android:textColor="@android:color/white"
            android:background="@drawable/raised_selector"
            android:textAppearance="@style/TextAppearance.AppCompat.Button"
            android:text="@string/Button"/>

</com.dd.ShadowLayout>
```

[Gradle, Please]:http://gradleplease.appspot.com/