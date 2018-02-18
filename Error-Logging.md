Alright so the error logging in this API needs some work but it does the job well.

First, a log will have to be created this can be done OnAssemblyLoaded.

The function to create a log for your mod is Helpers.Utilities.CreateLogs(string ModName)

Anytime after this point, you can use 
Helpers.Utilities.WriteLog(string ModName, string Message, LogType lt, bool output = false)

LogType is an enum inside Utilities.

output = true is if you wish to output your message to your mod specific log.

If your LogType is LogType.Error it will output to your log no matter what output is equal to.


Note:  Logs are currently inside mods\JackPS9\NewColonyAPI\gamedata\ErrorLogs
This will change in the future.