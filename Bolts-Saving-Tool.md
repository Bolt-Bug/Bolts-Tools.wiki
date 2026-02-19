Type BoltSave.SaveType(`Name`, `Value`); To Save A Value.

Type BoltSave.GetType(`Name`); To Get A Saved Value.

`Name` = Name Of The Variable (Could Be Anything As Long As It Is A String).
`Value` = The Value Of The Variable You Wanna Save.

***
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="center">
SaveType

SaveFloatValue ======= Saves A Float<br>
SaveIntValue ======= Saves An Int<br>
SaveStringValue ======= Saves A String<br>
SaveBoolValue ======= Saves A Bool<br>
SaveClassVariable ======= Saves A Class<br>
</div><!--EndFragment-->

<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="center">
GetType

GetFloat ======= Returns A Saved Float<br>
GetInt ======= Returns A Saved Int<br>
GetString ======= Returns A Saved String<br>
GetBool ======= Returns A Saved Bool<br>
LoadClass ======= Returns A Saved Class<br>
</div><!--EndFragment-->

***
Type [BoltsSave(`SavedVariableType.Type`) Above A string Variable To Get A Dropdown Of All Saved Variables.

`Type` = Any, Float, Int, String, Bool, Class.

![](url)
Save File Name = The Name Of The Save File.
If You Want It In A Folder, Then Set It To FolderName/FileName.json

Use Persistent Data Path = Use The C:\User\ _UserName_ \AppData\LocalLos\CompanyName\ProjectName Folder Or Not

Use Encryption = Do You Want To Encrypt The Data In The File. (Note, The Encryption Is Not Strong, It's Just There To Make It Harder To Read The File).

Show Saved Data = Shows You All Your Saved Variables Like This:
![](url)