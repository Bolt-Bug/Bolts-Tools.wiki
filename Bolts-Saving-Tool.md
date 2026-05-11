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
Type [BoltsSave(`SavedVariableType.Type`, saveIndex)] Above A string Variable To Get A Dropdown Of All Saved Variables. <br>

`Type` = `Any`, `Float`, `Int`, `String`, `Bool`, Class. <br> 
`SaveIndex` = The Index Of The Save File, Can Be Left Empty <br><br>
<img width="492" height="141" alt="image" src="https://github.com/user-attachments/assets/77746979-781b-46ae-badc-bb0c53772800" /> <br>

***

`Save File Name` = The Name Of The Save File. <br>
If You Want It In A Folder, Then Set It To `FolderName`/`FileName.json`. <br>

`Use Persistent Data Path` = Use The C:\User\_UserName_\AppData\LocalLow\CompanyName\ProjectName.<br>

`Use Encryption` = Do You Want To Encrypt The Data In The File. (Note, The Encryption Is Not Strong, It's Just There To Make It Harder To Read The File). <br>
`Save File` = The Save File You Want To Add Default Values To. <br>
If You Want To Add More Save Files, Go To `Assets/Resources/SaveSettings`. <br>

`Reload JSON` = Reloads The Save File. <br><br>
<img width="499" height="306" alt="image" src="https://github.com/user-attachments/assets/d25dd28e-458e-4bde-b32f-1a328a8ca317" /><br>

***

Show Saved Data = Shows You All Your Saved Variables Like This:

<img width="495" height="429" alt="image" src="https://github.com/user-attachments/assets/78fd9312-3e6f-4508-9384-b2d29adf01dd" />

***

`Save Type` = The Type You Want Have A Default Value. <br>
`Value Name` = The Name Of The Saved Variable. <br>
`Saved X` = The Value Of The Variable. <br>

<img width="501" height="174" alt="image" src="https://github.com/user-attachments/assets/2b7177b2-a118-4b98-9573-26da0754e13b" />

***