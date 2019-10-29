# Here I show you how you can use the ReportHtml module from [Bradley Wyatt](https://github.com/bwya77) to generate reports with ScriptRunner

## Step-by-Step Guide

### Install PowerShell module "ReportHtml" 
Install "ReportHtml" on the ScriptRunner server

`Install-module reporthtml`

### Make sure "Remote Access Management Tools" are installed
`Get-WindowsFeature -name rsat-remoteaccess* |Install-WindowsFeature`

### Create a folder for the reports 
`New-Item -Path "C:\programdata\ScriptRunner" -Name "Reports" -ItemType "directory"`

### Create a symbolic link in the ScriptRunner WebApps folder
`New-Item -ItemType SymbolicLink -Path "Reports" -Target "C:\ProgramData\ScriptRunner\reports"`

### Create a new virtual directory in IIS
`New-WebVirtualDirectory -Site "Default Web Site\scriptrunner" -Name Report -PhysicalPath c:\programdata\scriptrunner\reports`

### Copy New-ADReport.ps1 to your ScriptMgr folder
`[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12`

`Invoke-WebRequest -Uri https://raw.githubusercontent.com/HeikoBrenn/ScriptRunner/master/scripts/New-ADReport.ps1 -OutFile C:\programdata\scriptrunner\scriptmgr\test\New-ADReport.ps1`

### Create a ScriptRunner Action
Modify $ReportSavePath and $ReportBaseUri according to your infrastructure
![](https://github.com/HeikoBrenn/ScriptRunner/blob/master/images/ADReport1.png)

### [string]ResultEmail: 
Recipient email addresses (comma separated list). Only the ResultMessage will be sent to this address. 

### [ArrayList]ResultList: 
A scripted query must specify this list of string values. The list is associated with the corresponding action parameter. 

### [ArrayList]ResultList2: 
A scripted query can specify this optional list of display names. The list appears as drop-down list for the associated action parameter. 

### [string]ResultMessage: 
This message will show in the reports, and in the immediate result window of the Delegate and Self-Service App. 

### [string]ResultObjectJSON: 
The script can now provide (simple) structured result data by writing a (small) JSON string to $SRXEnv.ResultObjectJSON. 
ScriptRunner will provide this JSON string in the OutSerializedPSObjects report field, for post-processing by the caller of the Web Service Connector. 

### [DateTime]SRXStarted: 
The timestamp of the start of the script execution. (readonly) 

### [string]SRXStartedBy: 
The user account that requested the execution of the script. (readonly) 

### [string]SRXStartedIP: 
IP address of the client that sent the request to perform the script execution. (readonly) 

### [string]SRXStartedVia: 
Name of the application that started the execution of the script. (readonly) 

### [string]SRXDisplayName: 
Name of the ScriptRunner Actions that started the script. (readonly) 


## Example

Example 1


 