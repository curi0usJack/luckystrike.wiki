# Payload Types

A payload type is simply type of payload you want the macro to fire. Luckystrike currently supports 4 different payload types: shell commands, PowerShell scripts, executables and COM scriptlets. Payloads that you create are stored in the local ls.db sqlite database for reuse during another attack or for sharing across team members. 

### Shell Command

A shell command is simply an OS command that gets run on the victim machine. Generally speaking, we want to use our macros to get shells or execute some other type of naughtiness, so examples might be stager command output from say [Empire](https://github.com/EmpireProject/Empire) or [Unicorn](https://github.com/trustedsec/unicorn). 

### PowerShell Script

Luckystrike can store .ps1 files in the database. These files can then be broken into pieces, inserted into Excel cells, then reassembled for execution on the target. PS1 files should be inserted in a non-encoded format. Luckystrike will encode the PowerShell as necessary depending on the infection type you choose. 

### Executables

Luckystrike can receive a .exe as a payload. The file is base64 encoded, smuggled into random blocks of spreadsheet cells, then reassembled on the target (or not... <evilgrin>). 

### COM Scriptlets

Useful for an installutil or scrobj.dll attack, luckystrike will receive a URL for your COM scriptlet. Note, you do not add the scriptlet itself, simply the url. At this time, luckystrike only implements infection methods to retrieve the COM scriptlet via HTTP. I plan to eventually build in capability to smuggle the scriptlet in via the document. Note, most COM scriptlet attacks work with .txt files instead of .sct files. :-)