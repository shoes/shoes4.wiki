The Shoes 4 project does not have a strict style guide. An extra parenthesis here or there never hurt anyone. Nor did the lack thereof. Still, there are a few guidelines we try to follow. You can help make the code easier to read by following these guidelines whenever they are convenient.

## Use Ruby notation for methods coming from Java

JRuby allows the use of Java-style notation for methods called on Java objects. We prefer a Ruby-style notation. Please use

- `object.add_paint_listener block` instead of `object.addPaintListener(block)`
- `composite.layout` instead of `composite.getLayout`
- `composite.layout = flow` instead of `composite.setLayout(flow)`
- `button.disposed?` instead of `button.isDisposed`
