<p>Retro Graphics Toolkit strives to offer flexibility and choices. Dithering is no exception.<br />
You have some choices for dithering and I plan to add even more at some point.</p>
##  Floyd Steinberg
Very common error diffusion algorithm. It is the default option.
## Riemersma
Claims to combine the advantages of ordered dithering with the advantages of error diffusion.
## Nearest color
Does not do dithering of any sort, it just picks the nearest color.
## Vertical dithering
Kind of like ordered dithering but only with vertical lines.
## Yliluoma 1
Not very good try Yliluoma 2 or Yliluoma 3. This could be an implentation issue rather than the fault of the algorithm described here http://bisqwit.iki.fi/story/howto/dither/jy/#PatternDitheringThePatentedAlgorithmUsedInAdobePhotoshop
## Yliluoma 2
Better but not as good as Yliluoma 3 also slower than Yliluoma 3
## Yliluoma 3
Good ordered dithering algorithm.