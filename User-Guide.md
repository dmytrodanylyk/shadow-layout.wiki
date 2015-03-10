## User Guide

### Integration

The lib is available on Maven Central, you can find it with [Gradle, please]

```gradle
dependencies {
    compile 'com.github.dmytrodanylyk.shadow-layout:library:1.0.1'
}
```

### Usage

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

Samples below are available in [sample project](https://github.com/dmytrodanylyk/shadow-layout/blob/master/app/src/main/res/layout/activity_main.xml)

**Raised button**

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

[Gradle, Please]:http://gradleplease.appspot.com/