# Gnome
## Setup
1. Install this plugin - [will/bgwinch.nvim](https://github.com/will/bgwinch.nvim)
2. Make sure that your Neovim theme changes back & forth (light/dark) when you run (in Neovim) ```:set background=light``` (or dark).  I use TokyoNight, and that works.
3. In Gnome Shell, install the [Night Theme Switcher](https://extensions.gnome.org/extension/2236/night-theme-switcher/) extension
4. Verify that NTS works by changing to dark mode with the Night Theme Switcher.  Your gnome-terminal (without Neovim running) should alternate between a dark & light background.  If not, you might need to set your gnome-terminal profile to "use colors from system theme".
5. In NTS settings, set something in Commands for Sunrise & Sunset. I use a script that I call with the parameter "light" for Sunrise, and "dark" for Sunset. Regardless, the important part of what my script does is ```echo $1 > /dev/shm/theme``` to set "light" or "dark" into this /dev/shm/theme file, and finally also calls ```killall -SIGWINCH nvim``` to pass the signal over to Neovim when we flip between light/dark.
6. Now, in your Neovim config, add a lua block like:
```
local bgwinch = require "bgwinch"
local Job = require "plenary.job"
bgwinch.setup({set_bg = function()
  local j = Job:new { command = "cat" , args = { "/dev/shm/theme" } }
  j:sync()
  vim.o.background = j:result()[1]
end
})
```
## Testing
Now, start Neovim.  If Neovim is already dark, flip NTS to light mode, and see if it updates Neovim to use a light background.

## Notes
- you may possibly get by without NTS by using ```gsettings get org.gnome.desktop.interface color-scheme``` to get "default" or "prefer-dark".  I already had my script going for other things, but going this route could eliminate the need for the NTS plugin entirely.
- you can spoof the SIGWINCH by resizing the gnome-terminal window
- if ```set background=light``` doesn't do anything, then neither will this plugin.  You have to make sure your theme is dark/light ready.
- my script is particular about setting "light" and "dark" -- if you use "Light" or "DarkMode" or something, you'll have to tweak the ```vim.o.background``` part of the lua block in #6 above.