### Prerequisites - Set up GNS

Follow the instructions in the [Getting Started](https://github.com/MobilityFirst/GNS/wiki/Getting-Started) to get GNS up and running. 
The **Getting Started** wiki page helps you obtain GNS, and run  single node local, multi-node local, and distributed GNS and also provides an overview of the configuration properties.

### Start GNS : Single node local GNS server
Making sure that there are no other instances of the local server running, start a single node local server.

Start a single node instance
`bin/gpServer.sh -DgigapaxosConfig=conf/gnsserver.1local.properties start all`

The following command
```
bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.gnsclient.examples.ClientWebACLExample
```
 creates a client and an account. It also creates the following fields for the account:
```
{
    "name": "User",
    "location": "work",
    "type": "USER",
    "status": "Employee",
    "contact": "0123456789",
    "ID": "USER_123"
}
```
 
sets a Read ACL on `name` and `ID` for the reader and removes the ACL on the fields `location`, `type`, `status`, `contact`.

Now under the root folder of the repository, in the path : `examples/acl/`open the `index.html` file in your browser.


