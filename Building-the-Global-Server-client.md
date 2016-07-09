#Building to join a server
* Clone the correct branch.
* Run Other/Libs/FSOMonogame/Protobuild.exe as an Administrator.
* In TSOClient, open FreeSO.sln and build from the build menu.

#Joining a server
* Install the certificates as per instructions in the FSO.Server folder
* Now, you have to set the server IP. Either edit your hosts file to point to the correct IP. For Jack's server, write

`    92.18.125.64 auth.east.ea.com`

`    92.18.125.64 tsocs.tso.ea.com`

You can also edit cityselector.ini and gameentry.ini to match the server's IP.