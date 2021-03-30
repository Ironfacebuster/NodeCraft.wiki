## Basic Setup
NodeCraft is in its early stages. Since this is the case, you'll need to do a little bit of setup before you can immediately use it.

1. Ensure you have installed all the necessary modules by running `npm install` in the server installation directory.
2. In the root of the installation folder, find and open `server.properties`. Make sure the port set in this file is available for use. If the port isn't available, change it to an open port.
3. Open a command prompt, or terminal, and navigate to your installation folder.
4. Run `node server.js` in your command prompt/terminal, and soon the NodeCraft server console window should appear.

Optional step: You can **TRUST** your account by running `/trust [your username]` in the server console. Trusting acts similarly to giving a player operator permissions on a normal Minecraft server.

After performing all of the above steps, you should be ready to run the server.

To join the server, make sure it is running. If you are attempting to join from the same computer you have the server running on, you can use your localhost IP (127.0.0.1) followed by the PORT used in `server.properties`
Ex: `127.0.0.1:12345`

## Extra Information
Most of the properties found in `server.properties` should be self-explanatory. However, if the names aren't enough, you can view the comments throughout the file for extra help.