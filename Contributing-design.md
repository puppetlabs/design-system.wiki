# Overview
Setting a standard for design contribution is critical to the success of the design system. By providing an objective mechanism for designing and editing components we both ensure consistency and enable engineering to build things faster.

## What belongs?
Design contributions for PDS are intended to be readily adopted into existing products and pages. They should be agnostic by default, with options for customization well specified for shared use.

## Tools
Sketch is our primary design tool. All design elements should be included as Sketch symbols so they can be shared with all users. 

## Documentation
In writing out the style guide and providing examples we try to focus on what we want and less on bad examples. 

All components should be documented to provide:
* General description
* Use cases
* Examples and options
* Specs for development
* States and interactions
* Extendability / customization

## Creating a component
All components should cover:
* States (for example - active, hover, pressed, disabled, focused, loading)
* Interactivity (for example - dropdown, menu reveal)
* Scale and resizability - consider how another designer might resize, or how it would change size in the browser or based on content. Define widths (min, max, default set/Anima/autosizing)
* Re-usability - how flexible is it to use within other patterns or next to other components
* Limits to customization - In general we try to reduce customization options to just those available within code. Ensure  appropriate overrides are available or off
* Naming should mirror component names in code wherever possible
* Use layer styles. Avoid direct styling of text and shapes.
* Accessibility: Must meet WCAG 2.0 guidelines for AA

## Layers
Organization (layers of symbol are organised visually, left to right and top to bottom)
In the naming of layers can any hints be applied to guide the user such as ‘initital state’ or ‘do not resize’

## Symbols
* Is it accessible
* Is it internationalizable?
* Is it a symbol
* Are the layers named correctly
* Should it be a fixed size?
* Is it using layer styles
* Is it using nested symbols? In the right way?
* Is it consistent with other symbols?
* Does this change impact other symbols already in use (eg updating a base button impacts other buttons)?
* Check patterns that already use this button?
* Are any of the changes breaking to others?
* Does it require a new plugin?
* Are all shapes on the pixel grid (no subpixels)?

## Icons
* 2px thickness
* 90º lines should be on the pixel grid (no subpixel)
* 16x16 grid
* Square or rounded terminals?
* Square or rounded joins
* Flatten
* Export
* SVGOptimized
* Separate svg in repo
* Is the default icon layer style applied?
* Is the export preset for svg applied?

## Spacing
All components should be aligned to our base 4px grid. 
Examples:
* 16px icons
* 4px between related buttons or interactive elements
* 8px between icons and content
* 16px between discrete elements in a row or column (eg. legend items in a chart)
* 16px gutter between content containers or cards
