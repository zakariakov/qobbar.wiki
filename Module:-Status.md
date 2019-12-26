### configured using any  name ex: 'Cpu' 'Mem' 'Text'.

~~~dosini

;Command <string> Command to desplay in label
 Command=

;Interval <int> second default 1
Interval=1

;MaxSize <int> maximum width
MaxSize=100
    
;Label <string> default $Command ex:"Cpu: $Command "
Label=$Command

;ClickLeft <string> exec Command  
ClickLeft=$Command

;ClickRight <string> exec Command  
ClickRight=$Home/myscript.sh

;MouseWheelUp <string> exec Command
MouseWheelUp=

;MouseWheelDown <string> exec Command 
MouseWheelDown=
~~~