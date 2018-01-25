Hotstrings work a bit differently in AHK-Studio.  They need a bit of extra code.

```

#SingleInstance,Force

::Testing::

Send("This will replace the text properly")

return

Send(Text){

	Clip:=Clipboard

	Clipboard:=Text

	while(Clipboard!=Text)

		Sleep,50

	Send,^v

	Sleep,100

	Clipboard:=Clip

}
```