Type BoltsCommands.AddCommand(`commandName`, `methodName`, `target`, `description`); To Add A Command. <br>
Or You Could Type BoltsCommands.AddCommand(`commandName`, `action`, `description`); <br>

`commandName` = What You Type To Call The Command. <br>
`methodName` = The Name Of The Method The Command Should Call. Don't Add Arguments, Add Them When Typing The Command. <br>
<br>
`action` = The Action You Want The Command To Do. <br>
`target` = The `MonoBehaviour` Script That Should Run The Command. <br>
`description` = The Description Of The Command. (Can be Left Empty). <br>

Type BoltsCommands.RemoveCommand(`commandName`); To Remove A Command.<br>
`commandName` = The Name Of The Command You Want To Remove.<br>

<br>
To Run A Command, Press <a href="https://github.com/Bolt-Bug/Boolts-Tools/wiki/Bolts-Debug">keyToOpenCommands</a>, Then Type The Command Name And The Arguments If It Has Arguments.