Commands from the API use the [NCAPICommand] attribute and derive from PhentrixGames.NewColonyAPI.Classes.BaseChatCommand.
The two functions required are:
* A constructor that gives the base class a prefix(string), permission(string or string[]) and validuse(params string[]).
* override bool RunCommand(Players.Player id, string args, List<string> splits)

## Constructor
Prefix: how the chat message must start for the command to happen.

Permission: required permission(s) if the user has any of the permission(s) the command will work

Validuse: a list of strings of how to use the command correctly.


## RunCommand