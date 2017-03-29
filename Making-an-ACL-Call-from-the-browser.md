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
    "ID": "USER_123"
    "location": "work",
    "type": "USER",
    "status": "Employee",
    "contact": "0123456789",
    
}
```
 
sets a Read ACL on `name` and `ID` for the reader and removes the ACL on the fields `location`, `type`, `status`, `contact`.

Now under the root folder of the repository, in the path : `examples/acl/`open the `index.html` file in your browser.

<TODO: Insert CORS workaround>
// Proceeding right now assuming CORS is working.


In the page that shows up, three fields next to three buttons can be seen. 

* For the 'Look up Alias' button, enter the alias of the account you want to look up. If the account exists, a pop up shows up with the GUID of the account, else an error message is shown.

* For the 'Look up GUID' button, enter the GUID of the account you want to look up. If the GUID exists, a pop up shows up with the alias of the account, else an error message is shown.

* For the 'Read ACL controlled field', enter the field whose value needs to be queried. 
 Here two cases can happen -
  - The reader is in the list of allowed GUIDs of the READ ACL list of the field  - a pop up shows up with the value of the field.
  - The reader is not in the list of allowed GUIDs of the READ ACL list of the field  - a pop up shows up with the message "ACCESS DENIED".

Now to test the ACL controlled fields, we see that the name field for the "user@name.gns" account is already white-listed for the reader account "reader@name.gns"
If on the web-page, we enter `name` for the `Read ACL` text, we see that we are allowed to read the value of the field (a popup appears with the value of the field - here "User")

Now use the following command to disable the read white-list for the field name for the reader : 

```
bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.gnsclient.examples.ClientWebACLExample disable
```

Now on the web-page, we enter `name` for the `Read ACL` text, we see that we are not allowed to read the value of the field (a popup appears with the message "Access Denied")

To enable the read white-list for the reader use the following command : 

```
bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.gnsclient.examples.ClientWebACLExample enable
```

Now on the web-page, we enter `name` for the `Read ACL` text, we see that we are allowed to read the value of the field (a popup appears with the value of the field - here "User")

We can use the following command to delete the user and reader accounts : 

```
bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.gnsclient.examples.ClientWebACLExample delete
```


