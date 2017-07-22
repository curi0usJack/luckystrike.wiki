# Infection Types

The infection type is the "vehicle" by which the payload is delivered and executed. In most cases, this is a macro embedded in the document. Infection yypes are directly associated to payload types. That is, the choices of infection types you have are displayed based on the payload type you are working with. For example, If you are working with an .exe, you have the choice of say decoding and running it with certutil. You don't have the option of trying to fire it as a com scriptlet. That wouldn't make any sense. Infection types are where the magic is and are generally obfuscated to avoid detection. 

Most infection types currently have a low detection rate (average, at the time of this writing, 4/36 detections on nodistribute.com. None of the "major players" - Symantec, McAfee, etc)

As such, I'm going to display the infection types here based on the [payload types](https://github.com/Shellntel/luckystrike/wiki/Payload-Types) they relate to.


## Payload Type: Shell Command

#### Infection Type: Shell Command

Uses Wscript.Shell or Shell() to fire a Shell Command payload. Shell commands run via PowerShell or cmd.exe do not pop a command window in the user's view. You are generally responsible for your own command obfuscation, though if luckystrike detects you running a typical powershell.exe -nop -noni -enc command, it will offer to obfuscate for you.

#### Infection Type: Metadata 

Takes the shell command and stores it in the document's metadata. A simple one-liner macro is used to call & fire the command. Low detection rate. Very handy for Empire stagers!  

#### Infection Type: DDE Attack

Macro-less attack that uses Excel's Dynamic Data Exchange (DDE) to fire your shell command. More info here: http://blog.securelayer7.net/how-to-perform-csv-excel-macro-injection/


## Payload Type: PowerShell Script

#### Infection Type: CellEmbed. 

Your "go to" for firing .ps1 scripts. Embeds a base64 encoded ps1 script into cells broken up into chunks. A Legend string is associated with the payload so it can be reconstructed at runtime. The payload can exist anywhere on the workable sheet, but will start, at minimum, Column 150 & Row 100. The base64 payload is saved to disk in C:\users\userid\AppData\Roaming\Microsoft\AddIns as a .txt file. The macro reads in the text file then fires with powershell.

#### Infection Type: CellEmbedNonBase64

Embedding is the same as #1 above, but is not base64 encoded. The script is read directly from the cell and 
fired via powershell. Never touches disk. Recommended!

#### Infection Type: CellEmbed-Encrypted

Personal favorite. When choosing this, you will be prompted for your target's email domain name. Example, if your target is bob@evilcorp.com, then you would use "evilcorp.com" (no quotes) as that string, even if it's different than their main web url! The reason for this is luckystrike will RC4 encrypt the ps1 file (with the email domain as the key) prior to embedding. The macro code will then retrieve the user's email address from Active Directory, split the string, and decrypt the payload prior to running. If an AV vendor gets ahold of the payload, they won't be able to decrypt & run. MUAHAHAHA

#### Infection Type: CellEmbed-Obfuscated

Uses the excellent [Invoke-Obfuscation](https://github.com/danielbohannon/Invoke-Obfuscation) by @danielhbohannon to obfuscate the PS1 prior to inserting into cells. Very handy if your payload is sensitive and prone to getting picked up by AV. Note, you must have the Invoke-Obfuscation module installed in your profile > modules directory prior to being able to using this type.


## Payload Type: EXE

#### Infection Type: Certutil.

Based on the awesome work by @mattifestation's work ([here](https://gist.github.com/mattifestation/47f9e8a431f96a266522)), this attack embeds a base64 encoded binary into cells, then saves it as a .txt file to disk, using certutil to decode the payload & save as an .exe. Exe is then fired.

#### Infection Type: Save To Disk

What you'd think. Exe is saved to disk then fired. Straightforward

#### Infection Type: ReflectivePE

Naughty! Both the .exe and a copy of Invoke-ReflectivePEInjection ([here](https://github.com/PowerShellMafia/PowerSploit/blob/master/CodeExecution/Invoke-ReflectivePEInjection.ps1)) are saved to disk as txt files. Note, Invoke-ReflectivePEInjection is already embedded into luckystrike. Exe is then fired using Invoke-ReflectivePEInjection. Be sure to test this one! Very important to know the architecture of your target vs the payload you're using. Additionally, I recommend testing your .exe with Invoke-ReflectivePEInjection prior to embedding. If your .exe is not ASLR/DEP compliant, the attack will not work (I'm not using -ForceASLR). On the positive side, only .txt files are written to %APPDATA%, so those relying on simply blocking execution from appdata are out of luck! Starter source code for building your own exe that works with this attack is [here](https://github.com/PowerShellMafia/PowerSploit/tree/master/CodeExecution/Invoke-ReflectivePEInjection_Resources).


## Payload Type: COM Scriptlet

#### Infection Type: Pubprn.vbs

Downloads your COM scriptlet from a URL you specify when you add the payload. Fires using pubprn.vbs (Microsoft signed). Discovered by @subtee and @enigma0x3. Example [here](https://github.com/subTee/windows-operating-system-archaeology/blob/master/Evasion/pubprn_injection.txt)

#### Infection Type: Regsrv32

Similar to pubprn.vbs. Download's and executes your naughty c# code. 

