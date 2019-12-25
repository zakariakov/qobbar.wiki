configured using this name 'Pager'.

- ActiveBackground    <string>  default  window highlight
- ActiveAlpha         <int>     0-to-255 default=255
- ActiveForeground    <string>  default  window highlightText
- ActiveUnderline     <string>  color Hex or xrdb.color
- ActiveOverline      <string>  color Hex or xrdb.color

- IconsList           <list> 	list of icon 0 to 9 ex: home,office,multimedia,...
- ActiveIcon          <string> 	if DesktopDesplay==icon default=NULL
- DesktopDesplay      <string>  "name", "index", "icon" default=index
                              icon-[0-9]  ex: home,office,multimedia,
                              NOTE: The desktop name needs to match the name configured by the WM
                              You can get a list of the defined desktops using:
                              $ xprop -root _NET_DESKTOP_NAMES
