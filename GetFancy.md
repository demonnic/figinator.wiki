# Ooooh, pretty colors

For a quick refresher on the formatting for the fancy stuff

* `figinator.getFancy(options)`
  * This function does it all! Including interleaving color gradients for use with decho!
  * options is a table of options to apply. Valid options are:
    * msg
      * this one is required, and is the text to make the figlet out of
    * kern
      * if true, will apply kerning, reducing the space between the letters
      * defaults to false
    * smush
      * if true, will smush the letters closer, having them share edges where possible
      * defaults to false
    * gradType
      * use either 'h' for horizontal, or 'v' for vertical. 
      * defaults to 'h'
    * gradient
      * the actual gradient to use. Can either be a table of gradient stops to use, or the string name of an included gradient
      * `gradient = {{50,50,50}, {255,0,0}, {50,50,50}}`
        * would shift from grey to red to grey
      * `gradient = "rainbow"`
        * will use the included "rainbow" gradient
    * contrastColor
      * What color to contrast the gradient with. This color is used for the background of the figlet, unless the invert option is true, in which case the contrastColor is the color of the text which makes up the ascii art.
      * defaults to 'black'
      * can use named colors from cecho (such as "black", "white", "magenta"), decho ("<0,0,0>", "<255,255,255>"), or hecho ("#000000", "#FFFFFF")
      * the special color "invert" will cause the contrast color to be the inverse of the gradient color. That is to say, if the gradient for a space has `r,g,b` of `128,255,0` then the contrast will be `127,0,255`. This is done for every space.
    * invert
      * When this is true then the text will be the contrastColor, and the background will be the gradient color. So if you use the rainbow gradient and the default contrastColor of "black" then the background colors will shift through the rainbow, and the text which makes the ascii art will be black.

## Examples

```lua
decho(figinator.getFancy({ msg = "Gradient1", gradient = "rainbow", smush = true }))
```

[[images/gradient1.png]]

```lua
decho(figinator.getFancy({ msg = "Gradient2", gradient = {{255,0,0}, {0,255,0}} }))
```

[[images/gradient2.png]]

```lua
decho(figinator.getFancy({ msg = "Gradient3", gradType = "v", kern = true, gradient = {{75,0,0}, {255,0,0}} }))
```

[[images/gradient3.png]]

```lua
decho(figinator.getFancy({ msg = "Boing!", invert = false, gradient = "rainbow" }))
decho("\n" .. figinator.getFancy({ msg = "Boing!", invert = true, gradient = "rainbow"}))
```

[[images/gradient-inverted-background.png]]

```lua
-- this one shows that there are 'empty' lines beneath some figlet alphabets if you do not have a 'g' or 'y' or similar descender
decho(figinator.getFancy({ msg = "BOING!", invert = true, gradient = "rainbow" }))
```

[[images/gradient-inverted-background-descender.png]]

```lua
-- simple use of contrastColor
decho(figinator.getFancy({ msg = "Boing!", invert = false, gradient = "greenbluegreen" }))
decho("\n" .. figinator.getFancy({ msg = "Boing!", invert = false, gradient = "greenbluegreen", contrastColor = "magenta" }))
```

[[images/gradient-contrast-color.png]]

```lua
-- shows using the special contrastColor "invert", you can blame Eliadon from Aetolia for this existing.
-- then also shows what happens when you use invert = true and contrastColor of "invert" at the same time.
decho(figinator.getFancy({ msg = "Boing!", invert = false, gradient = "greenbluegreen" }))
decho("\n" .. figinator.getFancy({ msg = "Boing!", invert = false, gradient = "greenbluegreen", contrastColor = "invert" }))
decho("\n" .. figinator.getFancy({ msg = "Boing!", invert = false, gradient = "greenbluegreen", contrastColor = "invert", invert = true }))
```

[[images/gradient-contrast-color-invert.png]]

## Gradient sampler

And here are all the included gradients, applied horizontally to a figlet for "Gradient"

[[images/gradients.png]]
