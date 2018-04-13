The method AddToAllToolbars() has several definitions.  All parameters are the same, the only difference is that
the shorter ones don't pass in unneeded parameters

(Callback onTrue, Callback onFalse, Callback onHover, Callback onHoverOut, Callback onEnable, Callback onDisable, AppScenes visibleInScenes, Texture texture):


## Definitions

The onTrue parameter is unique in that it applies both to the stock toolbar and the Blizzy toolbar.  
* onTrue                Corresponds to the onTrue parameter in the AddModApplication() function.  This also corresponds to the blizzyButton.OnClick setting 

The following corresponds to the same parameter in the AddModApplication() method  
* onFalse    
* onHover  
* onHoverOut  
* onenable  
* onDisable  

* visibleInScenes - The values are the same as stock ApplicationLauncher.AppScenes.  The mod will use this to build the appropriate values for the Blizzy toolbar

Icons  
* largeToolbarIcon    used for the stock toolbar  
* smallToolbarIcon    Used for the Blizzy toolbar  

If used, the following will be used to change the icon depending on whether it is active or not  
* largeToolbarIconActive        large is used for the stock toolbar  
* largeToolbarIconInactive  

* smallToolbarIconActive        small is used for Blizzy toolbar  
* smallToolbarIconInactive  

The following are used by the Blizzy toolbar only  
* NameSpace                    Namespace of the mod  
* toolbarId                    unique id for the toolbar  
* tooltip                        tooltip which is shown when hovering the mouse over the button  


    public void AddToAllToolbars(TC_ClickHandler onTrue, TC_ClickHandler onFalse,
        ApplicationLauncher.AppScenes visibleInScenes, 
        string nameSpace, string toolbarId, 
        string largeToolbarIcon, string smallToolbarIcon, 
        string toolTip = "")

`public void AddToAllToolbars(TC_ClickHandler onTrue, TC_ClickHandler onFalse,`
            `ApplicationLauncher.AppScenes visibleInScenes, `
			`string nameSpace, string toolbarId, `
			`string largeToolbarIconActive,`
            `string largeToolbarIconInactive,`
            `string smallToolbarIconActive,`
            `string smallToolbarIconInactive, `
			`string toolTip = "")`

`public void AddToAllToolbars(TC_ClickHandler onTrue, TC_ClickHandler onFalse, TC_ClickHandler onHover, TC_ClickHandler onHoverOut, TC_ClickHandler onEnable, TC_ClickHandler onDisable,`
            `ApplicationLauncher.AppScenes visibleInScenes, `
			`string nameSpace, string toolbarId, `
			`string largeToolbarIcon, string smallToolbarIcon, `
			`string toolTip = "")`

`public void AddToAllToolbars(TC_ClickHandler onTrue, TC_ClickHandler onFalse, TC_ClickHandler onHover, TC_ClickHandler onHoverOut, TC_ClickHandler onEnable, TC_ClickHandler onDisable,`
            `ApplicationLauncher.AppScenes visibleInScenes, `
			`string nameSpace, string toolbarId, `
			`string largeToolbarIconActive, string largeToolbarIconInactive, string smallToolbarIconActive, string smallToolbarIconInactive, `
			`string toolTip = "")`
