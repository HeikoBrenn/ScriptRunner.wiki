# Context
With ScriptRunner 2020R2 we introduced the new ScriptRunner Portal. It offers not only a new and modern design, but also comes with additional functionality. Step by step we are going to add new options to the new ScriptRunner Portal.

The ScriptRunner Actions: <br /><br />
![](https://github.com/HeikoBrenn/ScriptRunner/blob/master/images/ScriptRunner_Portal_Actions.png)

The ScriptRunner Efficiency Dashboard:<br /><br />
![](https://github.com/HeikoBrenn/ScriptRunner/blob/master/images/ScriptRunner_Portal_Dashboard.png)


You can starting using the ScriptRunner Portal via _"**yourservername.net/scriptrunner/portal**"_.

# Issue
If you install ScriptRunner 2020R3 or higher the default language is "english".
However, if you update from an older version the default language might still be "deutsch".

# Solution

The language settings for the ScriptRunner Portal are configured in 
**C:\Program Files\ScriptRunner\WebApps\Portal\app.json**.

The first language in the list is used as the default language.

You can simply change the default language in the "languages" section. 

![](https://github.com/HeikoBrenn/ScriptRunner/blob/master/images/appjson_default_english.png)

If you update your ScriptRunner installation, the app.json file will not be modified. 

Please let me know if this helps :-)