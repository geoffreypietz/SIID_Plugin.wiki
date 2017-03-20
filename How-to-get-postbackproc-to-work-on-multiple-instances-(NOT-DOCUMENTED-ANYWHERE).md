https://forums.homeseer.com/showthread.php?t=166674

>You should add the instance name to all the object you put on the webpage.
>
>For example let say you add a listbox and the variable pagename = Playercontrol
>
>NavigationBox = New clsJQuery.jqListBoxEx("NavigationBox", pagename)
>
>For the individual instances you need to add :instanceName. So if you had an instance called Kitchen the pagename would be >PlayerControl:Kitchen and now your instance Kitchen will be called by the PostBackProc
>
>Dirk 