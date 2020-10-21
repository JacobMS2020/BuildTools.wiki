# --- Software Install ---
Tick the software you want to install and click the install button.

You can add more EXE software installers into the "Software" folder found in the root directory of the script. The program will automatically add these installers on startup.

# --- Chrome Button ---
Sets Google Chrome as the default browser if it is installed. This uses 3rd party software to do so.

# --- Fast Boot Button ---
Turns windows 10 fast boot On or Off

# --- Taskbar Icons Button --
This button disables the, "Cortana" and "Task View" buttons on the taskbar. It also sets the "Search" box to be just a search button next to the start menu.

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
Forces the computer to reboot (will still do updates) and then will reload the Build Tools program.

# --- Server/Client ---
Used to copy information from one computer to the other computers clipboard (Ready to just CTRL+V - Past). This can be things like license keys or login info you have on one computer but not the other.

The server is the computer you want to copy info from;  So on both computers, the server IP and Port number will be the same.

Port: can be anything.

Server IP: The IP address of the server computer on the same LAN network as the client program.

Server Button:
Takes the server IP and Port and starts a server on that computer for other computers to connect to.

Paste Button:
Pastes any information you copied into the input box.

For use on the server computer.

Client Button
Connects to the server via the IP address and port number and then pulls the information from the server programs input box into the client programs input box, ready for you to copy.

Update and Copy
Same as the client button but automatically copy's the information in the input box.

# --- Folder Copy ---
Browse to the folder you want to copy from (This might be an external hard drive)

You do NOT need to have ownership/read permissions of the folder or sub-folders for this command to work.

Copy (All but AppData) Button:
This will copy the contents of the "From folder" to the "To folder" excluding the folder "Appdata" - This is used when setting up a new computer and copy from the old computers hard drive (or SSD).

A confirmation box will show the directory tree.

Copy Chrome Data Button:
This command is used when you have selected a windows user folder that had Google Chrome installed on it.

This will copy the "Default folder" from the old windows user account appdata to the "New user account Google Chrome appdata Default folder"

A confirmation box will show the directory tree.