Type BoltSave.SaveType(`Name`, `Value`); To Save A Value.

Type BoltSave.GetType(`Name`); To Get A Saved Value.

`Name` = Name Of The Variable (Could Be Anything As Long As It Is A String). <br>
`Value` = The Value Of The Variable You Wanna Save. <br>

***
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="center">
SaveType

`SaveFloatValue` ======= Saves A Float<br>
`SaveIntValue` ======= Saves An Int<br>
`SaveStringValue` ======= Saves A String<br>
`SaveBoolValue` ======= Saves A Bool<br>
`SaveClassVariable` ======= Saves A Class<br>
</div><!--EndFragment-->

<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="center">
GetType

`GetFloat` ======= Returns A Saved Float<br>
`GetInt` ======= Returns A Saved Int<br>
`GetString` ======= Returns A Saved String<br>
`GetBool` ======= Returns A Saved Bool<br>
`LoadClass` ======= Returns A Saved Class<br>
</div><!--EndFragment-->

***
Type [BoltsSave(`SavedVariableType.Type`) Above A string Variable To Get A Dropdown Of All Saved Variables. <br>

`Type` = `Any`, `Float`, `Int`, `String`, `Bool`, Class. <br> <br>
<img width="492" height="141" alt="image" src="https://github.com/user-attachments/assets/77746979-781b-46ae-badc-bb0c53772800" /> <br>

***

`Save File Name` = The Name Of The Save File. <br>
If You Want It In A Folder, Then Set It To `FolderName`/`FileName.json`. <br>

`Use Persistent Data Path` = Use The C:\User\_UserName_\AppData\LocalLow\CompanyName\ProjectName.<br>

`Use Encryption` = Do You Want To Encrypt The Data In The File. (Note, The Encryption Is Not Strong, It's Just There To Make It Harder To Read The File). <br>

<img width="400" height="468" alt="screenshot" src="https://github.com/user-attachments/assets/0bc61b06-da83-4201-b2e2-4b88d36d5351" /> <br>

***

Show Saved Data = Shows You All Your Saved Variables Like This:

<img width="400" height="468" alt="screenshot" src="https://github.com/user-attachments/assets/caf7cde0-be70-485e-86f6-48b59082ca99" />

***
