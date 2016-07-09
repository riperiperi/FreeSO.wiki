#Building to join a server
* Clone the correct branch.
* Run Other/Libs/FSOMonogame/Protobuild.exe as an Administrator.
* In TSOClient, open FreeSO.sln and build from the build menu.
* Now, you have to set the server IP. Either edit your hosts file to point to the correct IP, eg

`    127.0.0.1 auth.east.ea.com`

`    127.0.0.1 tsocs.tso.ea.com`

or edit cityselector.ini and gameentry.ini to match your server's IP.