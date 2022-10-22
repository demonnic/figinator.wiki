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

## Examples

`decho(figinator.getFancy({ msg = "Gradient1", gradient = "rainbow", smush = true }))`
[[images/gradient1.png]]

`decho(figinator.getFancy({ msg = "Gradient2", gradient = {{255,0,0}, {0,255,0}} }))`
[[images/gradient2.png]]

`decho(figinator.getFancy({ msg = "Gradient3", gradType = "v", kern = true, gradient = {{75,0,0}, {255,0,0}} }))`
[[images/gradient3.png]]

## Gradient sampler

And here are all the included gradients, applied horizontally to a figlet for "Gradient"

[[images/gradients.png]]
