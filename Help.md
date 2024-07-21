# --- Software Install ---
Tick the software you want to install and click the install button.

You can add more winget packets (v6.0.0.0+) using the installers.txt file found in the "Build Tools" directory. The program will automatically add these installers once rebooted.

# --- Chrome Button ---
Sets Google Chrome as the default browser if it is installed. This uses 3rd party software to do so.

# --- Fast Boot Button ---
Turns windows 10 fast boot On or Off (only on some computers)

# --- Taskbar Icons Button --
This button disables the "Cortana" and "Task View" buttons on the taskbar. It also sets the "Search" box to be just a search button next to the start menu.

Explorer needs to be restarted for these actions to update (there is a button for doing that)

# --- Restart Explorer Button ---
Uses the kill command to kill  windows explorer and then restarts it.

# --- Update Windows Button ---
Shortcut to the windows updates settings page.

# --- Setup AnyDesk Button ---
Copies the AnyDesk.exe program to the desktop for quick and easy remote access to help customers.

This also renames the file on the desktop to AnyDesk - Help.exe.

# --- Computer Name ---
Using the change button the program will change the computer name to whatever is in the input box to the right of the button.

The Default name is the year followed by "-Laptop", but you can change this.

# --- Reboot and Startup Button ---
Forces the computer to reboot (will still do updates).

# --- Server/Client ---
Used to copy information from one computer to the other computers clipboard (Ready to just CTRL+V - Past). This can be things like license keys or login info you have on one computer but not the other.

The server is the computer you want to copy info from; On both computers the server IP and Port number will be the same as the host computer (note: use the + button to cycle through IP addresses).

Port: can be anything that is not being used (5432, 3001 or 3000 are often good options).

Server IP: The IP address of the server computer on the same LAN network as the client program.

Server Button:
Takes the server IP and Port and starts a server on that computer for other computers to connect to.

Paste Button:
Pastes any information you copied into the input box.

For use on the server computer.

Client Button
Connects to the server via the IP address and port number and then pulls the information from the server programs input box into the client programs input box, ready for you to copy.

Update and Copy
Same as the client button but automatically copies the information in the input box.

# --- Folder Copy ---
### Backup Folders / Drive to Drive
This tool will use robocopy to copy the file from a user profile to an external hard drive for transfer to another computer. Use Import Folders after on the new computer.
Or, if you use 'drive to drive' you can copy the file directly from a user profile to a new user profile. 
### Import Folders
This tool is used once you have backed files up to an external hard drive using the aforementioned tool.
### Import Outlook Autocomplete
This tool will automatically import and setup the outlook stream_autocompleate file found under RomaCache in the Local AppData folder.
You will first need to use the aforementioned 'Backup Folders' tool to extract the RomaCache folder into the root of the new user profile directory.
This tool will walk you through steep by steep. 