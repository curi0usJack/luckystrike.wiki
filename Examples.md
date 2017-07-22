## Scenario

We want to embed a PowerShell-based Empire payload into a malicious Word document. In order to follow this walkthrough - have your empire payload handy.

## Process

1. Run luckystrike.ps1.
1. Before a payload can be selected, it must be added to the Catalog. **Select 2** for Catalog Options.
1. **Select 1** to add a new payload to the catalog. Enter a unique title, description, as well as callback IP Address/port if desired.
1. Choose a [Payload type](https://github.com/curi0usJack/luckystrike/wiki/Payload-Types). In this case, we will use a Shell command. **Select 1**
1. Paste in the Empire launcher string, hit Enter. You will be notified that the payload has been added.
1. You can now select the payload to be added to the .doc file. **Select 99** to go back to the main menu.
1. **Select 1** for Payload Options
1. **Select 1** to Select a Payload
1. **Select 2** for a .doc file
1. Choose the payload you just created
1. Choose the [Infection type](https://github.com/curi0usJack/luckystrike/wiki/Infection-Types) you wish to use. Hit Enter. Luckystrike will prepare the payload for adding to the document.
1. **Select 99** to go back to Payload Options.
1. **Select 99** to back to the Main Menu.
1. We can now create the file. **Select 3** for File Options.
1. **Select 1** to Generate a new file.
1. Luckystrike will create the file with the payload embedded.
1. Done!

ProTip: You can add multiple payloads to a single document. :-)
