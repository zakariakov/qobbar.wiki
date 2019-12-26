### configured using this name 'Pager'.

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


### Common properties

~~~dosini

;Background			<string>  color
Background=xrdb.background

;Foreground			<string>  color
Foreground=xrdb.foreground

;Underline			<string>  color
;Underline color if Border > 0
Underline=#B44B4B

;Overline			<string>  color 
;Underline color if Border > 0
Overline=xrdb.color4

; Border        <int>     default=0
Border=2

;BorderRadius  <int>     default 0
;radius corners
BorderRadius=4

;Alpha         <int>     0-to-255 default=255
;O full transparent 255 opac
Alpha=255

;FontName      <string>  default parent fontfamily
FontName=Monospace

;FontSize      <int>     default parent font size
FontSize=9

;FontBold      <bool>    default  window fontbold
FontBold=false
~~~ 