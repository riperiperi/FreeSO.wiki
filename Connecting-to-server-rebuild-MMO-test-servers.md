#Building to join a server
* Clone the server-rebuild branch.
* Run Other/Libs/FSOMonogame/Protobuild.exe as an Administrator.
* In TSOClient, open FreeSO.sln and build from the build menu.

#Joining a server
### Install the certificates for a server with Self Signed Certificates:

Install the relevant Root Authority Certificate (eg. CA.cer) into your trusted root certificate authorities:

1. Double click on the certificate.
2. Click Install certificate.
3. Click Next.
4. Choose "Place all certificates in the following store". Browse and select "Trusted Root Certificate Authorities".

### Pointing the game at the correct server
Currently, the game is set to connect to the same servers as the original game would, and the default settings for the server expect connections to these domains. To connect to a generic server, you must "spoof" the original servers by modifying your hosts file so that their domains point to the FreeSO server.

Here are some example entries you might put in your System32/drivers/etc/hosts file, for the target server "1.2.3.4".

`    1.2.3.4 auth.east.ea.com`
`    1.2.3.4 tsocs.tso.ea.com`

However, you can edit cityselector.ini and gameentry.ini to match the server's hostname, if they have correctly configured their server to accept connections from that specific hostname.