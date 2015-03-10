### Why this library was created?

<img src="http://material-design.storage.googleapis.com/publish/v_2/material_ext_publish/0Bx4BSt6jniD7aUEtMG1ielNEaEk/whatismaterial_environment_shadow1.png" width="200" height="200"/>
<img src="http://material-design.storage.googleapis.com/publish/v_2/material_ext_publish/0Bx4BSt6jniD7ZlNXZTJFX245YUE/whatismaterial_environment_shadow2.png" width="200" height="200"/>
<img src="http://material-design.storage.googleapis.com/publish/v_2/material_ext_publish/0Bx4BSt6jniD7Z19QQzFJWXhYT0E/whatismaterial_environment_shadow3.png" width="200" height="200"/>

_"Within the material environment, virtual lights illuminate the scene and allow objects to cast shadows. A key light creates directional shadows, while an ambient light creates consistent, soft shadows from all angles."_ - [Google Material Design Specs](http://www.google.com/design/spec/what-is-material/environment.html#environment-light-shadow)

With introduction of Material Design shadow is now highly usable 'ingredient' for 'cooking' Android Material Components like [Raised Button](http://www.google.com/design/spec/components/buttons.html#buttons-flat-raised-buttons), [Floating Action Button](http://www.google.com/design/spec/components/buttons.html#buttons-floating-action-button) or just background for dialog. 

To display shadow for your components you have 2 approach:
- Use Card View
- Set background image

**Card View approach**

1. Can't draw circle shadow.
2. Not possible to set shadow position.
3. Not possible to set shadow color. (Make shadow darker or lighter)
3. No method to set selector for shadow (Lift on touch)

**Background Image approach**

1. For every component you need shadow image for all `drawable-dpi` folders
2. Ton's of resources increase apk size

Because `CardView` is not enough and making a lot of background images is annoying, I created have **ShadowLayout**.

### How it works?

ShadowLayout - is a custom view group which wrap View and display shadow for pre Lollipop devices. It doesn't analyze view outline, so _ShadowLayout_ can draw square, rounded corner or circle shadow.

To draw shadow, _Paint_ object with shadow layer is used. Generated _Bitmap_ is set as a background to _ShadowLayout_ with padding, to prevent child view overlap shadow.