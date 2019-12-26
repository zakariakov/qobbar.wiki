### configured using this name 'Panel'.
~~~dosini

;Monitor  <int>     default 0
 Monitor=0

;Top  <bool> panel top or bottom default=true
 Top=false

;BorderColor  <string>  color Hex or xrdb.color<num>
;border color for this panel if border > O
 BorderColor=#1A1E21

; BarLeft    <list> display any module in this left of bar
 BarLeft=statu1,statu2,stu3

; BarCenter  <list>  display any module in this center of bar
BarCenter= Time,Date

; BarRight  <list>  display any module in right left of bar
BarRight=Pager

      ;To repeat the same statu, add ":" and then a number
      ;Example:
     [Panel]
      BarLeft=Sep:1,Cpu,Sep:2,Mem,Sep:3,Wifi
     [Sep]
      Label="|"
      Color=#fff
  
;BarLeftSpacing    <int>  default=0 
;space between modules on left bar
BarLeftSpacing=0

;BarRightSpacing   <int>  default=0 
;space between modules on right bar
BarRightSpacing=0

;BarCenterSpacing  <int>  default=0 
;space between modules on center bar
BarCenterSpacing=0

- MarginLeft        <int>  default=0
- MarginTop         <int>  default=0
- MarginRight       <int>  default=0
- MarginBottom      <int>  default=0
- Systray           <bool>  default=false
- PaddingBottom     <int>  default=0
- PaddingLeft       <int>  default=0
- PaddingRight      <int>  default=0
- PaddingTop        <int>  default=0
~~~ 

### Common properties

~~~dosini

; Background			<string>  color Hex or xrdb.color<num>
; Foreground			<string>  color Hex or xrdb.color<num>
; Underline			<string>  color Hex or xrdb.color<num>
; Overline			<string>  color Hex or xrdb.color<num>
                                      to get color from Xresource
                                      ex: 'Background=xrdb.background'
                                      ex: 'Overline=xrdb.color5'

; Border        <int>     default=0
; BorderRadius  <int>     default 0
; Alpha         <int>     0-to-255 default=255
; FontName      <string>  default parent fontfamily
; FontSize      <int>     default parent font size
; FontBold      <bool>    default  window fontbold
~~~ 