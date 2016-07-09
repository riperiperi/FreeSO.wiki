#Building to join a server
* Clone the correct branch.
* Run Other/Libs/FSOMonogame/Protobuild.exe as an Administrator.
* In TSOClient, open FreeSO.sln and build from the build menu.

#Joining a server
* Install the certificates:

Install the CA.cer into your trusted root certificate authorities. 

1. Double click on CA.cer
2. Click Install certificate
3. Click Next
4. Choose "Place all certificates in the following store". Browse and select "Trusted Root Certificate Authorities".

Install auth.east.ea.com.pfx onto your PC

1. Run mmc.exe
2. Go to File => Add / Remove snap in. Add the Certificates snap in choosing Computer Account.
3. Navigate to Personal / Certificates.
4. Right click on the Certificates folder in the tree and run All Tasks => Import.
5. Follow the wizard to import your pfx file (it may not have a password).

* Now, you have to set the server IP. Either edit your hosts file to point to the correct IP. For Jack's server, write

`    92.18.125.64 auth.east.ea.com`

`    92.18.125.64 tsocs.tso.ea.com`

You can also edit cityselector.ini and gameentry.ini to match the server's IP.