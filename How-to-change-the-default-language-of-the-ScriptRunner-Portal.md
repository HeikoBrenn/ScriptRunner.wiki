# Context
If you install ScriptRunner 2020R3 or higher the default language is "english".
However, if you update from an older version the default language might still be "deutsch".

# Solution

The language settings for the ScriptRunner Portal are configured in 
**C:\Program Files\ScriptRunner\WebApps\Portal\app.json**.

The first language in the list is used as the default language.

You can simply change the default language in the "languages" section. 

![](https://github.com/HeikoBrenn/ScriptRunner/blob/master/images/appjson_default_english.png)

Please let me know if this helps :-)