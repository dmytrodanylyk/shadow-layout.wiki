### Why this library was created?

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