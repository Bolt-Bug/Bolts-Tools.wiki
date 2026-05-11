Type StartCoroutine(BoltsTimer.FreezeFrame(`sec`)); To Add Freeze Frames. <br>
`sec` = The Number Of Seconds The Frame Is Frozen. <br><br>

Type StartCoroutine(BoltsTimer.WaitFor(`T`, `F`)); To Do An Action When Condition Is True. <br>
`T` = The Condition(s). <br>
`F` = The Action To Run. <br><br>

Type StartCoroutine(BoltsTimer.WaitForSeconds(`sec`, `F`)); To Do An Action After An Amount Of Seconds. <br>
`sec` = The Seconds To Wait. <br>
`F` = The Action To Run. <br><br>

Type StartCoroutine(BoltsTimer.WaitForAnimation(`animator`, `clipName`, `F`)); To Run An Action After An Animation Is Done Playing. <br>
`animator` = The Animator That Is Playing The Animation. <br>
`clipName` = The Name Of The Animation Clip. <br>
`F` = The Action To Run. <br><br>

Type BoltsTimer.FreezeGame(); To Freeze The Game.<br><br>

Type StartCoroutine(BoltsTimer.FrameStep(`frames`)); To Step Frames.<br>
`frames` = The Number Of Frames To Step.