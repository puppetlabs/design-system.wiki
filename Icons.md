## Icons checklist

Iconography is a crucial part of our visual language. When properly designed and implemented they fulfill multiple roles. They help users navigate an interface, emphasize content, provide additional context, and reflect our brand's theme.

Icon design sits squarely within a venn diagram between illustration and product design. Icons provide us a great creative opportunity while they must also clearly communicate their concept. They also have many technical constraints given their small size and the need to be consistent across dozens of icons.

![Credit: designsystems.com](https://images.ctfassets.net/7jw9uvgmirvi/74BVyk6RfIQGAJuqlhaOGU/7723f354d17f580cd967150dea6ba0e6/1-Venn-Diagram.png)

_Image credit: designsystems.com_

## Icon construction

### Scale
First and foremost our icons align to our 4px grid. The default canvas size for all icons is 16 x 16. We allow icons to be scaled up to 24x24. We do not scale down when we need an 8x8 icon.

#### When to create new icons
When we reduce to 8x8, we always create a new icon. It is important that we remove non-critical detail as we scale down. 
When scaling up to 24x24 we should carefully consider creating a new icon, taking advantage of the larger space to add interesting and useful detail. 

Icons should not be scaled up over 24x24. If we need something larger we should use an illustration instead. This can be informed by icon design, and icons may be used as development placeholders, but should always be made into a more detailed illustration before being made public-facing.

## Pixel grid
Whole pixels are the smallest, most fundamental, aspect of our canvas for icon creation. All lines and shapes should align to the pixel grid as perfectly as possible. When creating icons it is *very important to utilize pixel preview* so we can see a precise rendering of our icons.

* Orthogonal (90º) lines should always be on the pixel grid (no subpixels)
* All strokes should be 2px thick.
* Provide at least 2px of space between lines whenever possible.
* Rounded corners, joins, and terminals (unless it reduces legibility of the icon).
* Icons do not need to take up the entire canvas. Focus instead on legibility and a proper silhouette to communicate individual purpose.
* The dominant object should be aligned to the middle of the canvas - horizontal and vertical.

![](https://images.ctfassets.net/7jw9uvgmirvi/5SesdMsVfSff3MILXkxNHy/d6d66278754502fb5be0743849cec4a0/09-Optical-Grid-05.png)

_Image credit: designsystems.com_

The lock's body is dominant and aligned to the center. This also places the keyhole in the center, reinforcing the alignment. The bolt at top is tangential so its perfectly ok for it to not be included in the overall shape's alignment. 

## Visual
First and foremost all icons should clearly communicate their associated content. They must also reflect the tone and style of Puppet's brand. 

* Always use a common visual metaphor when one is available
* Use strokes and outlines, not filled shapes - this communicates approachability and reduces visual density
* Err towards clarity rather than accuracy - sacrifice detail or precision when its in the way of legibility
* Avoid being clever unless it clearly increases legibility or delight in a meaningful way (subjective but important)
* Use a flat, 2-dimensional perspective unless it breaks the visual metaphor
* Do not use text unless absolutely necessary. If required draw them by hand. eg. currency symbols, text formatting, kpi charts

### Silhouettes
Because of the technical nature of Puppet's products, most icons will not have a clear meaning by themselves. Instead the icon primarily provides a distinguishing characteristic to help the user navigate between similar topics or actions. 

To accomplish this we must always review how icons will be used in-situ. This is exceptionally important in navigation, where a user relies more on a passing familiarity and position on screen to return to a specific screen.

`Insert navigation example`

## Using icons in isolation
The vast majority of icons do not provide enough information by themselves for a user to understand their purpose. It is very important that when using icons that we provide enough context for the user. **That does not mean icons always need text next to them**. It means we need to be considerate when providing context in other ways to aid user understanding.

> Insert WSYWIG toolbar image

**Example**: The toolbar for a text editor needs to conserve space so all actions are visible. Context here is provided by:
* Clear association with the text editor - presented as buttons, grouped into a toolbar
* Leaning on broad familiarity with text editors in general
* Using common icon metaphors

**Consider**

* Is this an icon with broad use - eg. House for homepage, gears for settings, kebabs for menus...
* Space is at a premium - in a toolbar, actions within a table row
* Its used repetitively - a series of arrows in an accordion menu, the same actions repeat in every table row
* The user has intentionally isolated the icons - eg. collapsing navigation to just icons to conserve space
* Are aria labels and tooltips in place to provide an explanation in an accessible manner?

## Naming conventions


## Exporting

* Flatten
* Export
* SVGOptimized
* Separate svg in repo
* Is the default icon layer style applied?
* Is the export preset for svg applied?
