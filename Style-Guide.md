The Shoes 4 project does not have a tightly-laced style guide. Some kids like to crisscross their laces. Others like straight lines. Some people prefer double knots or puffy tongues or high heels. Still, there are a few guidelines we try to follow. You can help make the code easier to read by following these guidelines whenever they feel comfortable on your feet.

## Use Ruby notation for methods coming from Java

JRuby allows the use of Java-style notation for methods called on Java objects. We prefer a Ruby-style notation. Please use

- `object.add_paint_listener block` instead of `object.addPaintListener(block)`
- `composite.layout` instead of `composite.getLayout`
- `composite.layout = flow` instead of `composite.setLayout(flow)`
- `button.disposed?` instead of `button.isDisposed`
