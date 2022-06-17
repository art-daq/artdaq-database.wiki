# ArtdaqDatabaseConnectionURI

Artdaq database users can choose one of the three supported database
providers for storing configuration data: FilesystemDB, MongoDB, or
UconDB. The provider must be selected thru the ARTDAQ_DATABASE_URI
environment variable before making any of the artdaq database calls.
Switching providers between calls is allowed where it makes sense, e.g.,
reading a configuration from one database and writing it into another.
For scaled down deployments, such as local development environments and
test stands, users can rely on the FilesystemDB provider, which does not
require any additional configuration or services. The default value for
ARTDAQ_DATABASE_URI is automatically set to
/home/user/databases/filesystem/test_db by UPS. Users can update it at
any time after the artdaq_databse product was setup thru UPS. Users
should use the MongoDB provider if a central configuration repository is
needed. This requires running an instance of the Mongo database server
on one of the servers and opening a port for incoming user connections.
For security reasons, it may be better to run the Mongo server on the
localhost and *port-forward* connections over ssh.

An example of the port forwarding over ssh:

    ssh user@server -N -f -C -L 44010:127.0.0.1:27017

Note: Users can either share the same *port-forwarded* connection or
setup a different one for each user, which necessitates having an
agreement between users for local port assignments and the exported
ARTDAQ_DATABASE_URI environment variable should have the user’s local
port number.

    export ARTDAQ_DATABASE_URI="mongodb://127.0.0.1:44010/test_db"

Examples:

    export ARTDAQ_DATABASE_URI="filesystemdb:///home/user/databases/filesystemdb/test_db"
    export ARTDAQ_DATABASE_URI="mongodb://127.0.0.1:27017/test_db"

Additional info on port forwarding:  
https://help.ubuntu.com/community/SSH/OpenSSH/PortForwarding  
https://security.web.cern.ch/security/recommendations/en/ssh.shtml  
https://security.web.cern.ch/security/recommendations/en/ssh_tunneling_vnc.shtml  
https://www.ssh.com/ssh/tunneling/example
