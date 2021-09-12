Welcome to the pcolors wiki!
# fg
Contains all the foreground colors
# bg
Contains all the background colors
# styles
Contains the styles, for example: underline, italic
# colorize
`colorize(text, fg=None, bg=None, styles=None, color_end=True)`

Returns a string formatted with the color, background and style(s) specified. If color_end is set to False any text printed after it will have the same color, background and style(s).
# cprint
`cprint(text, fg=None, bg=None, styles=None, color_end=True, end='\n', flush=False)`

Same as colorize except instead of returning a value the value will be printed.