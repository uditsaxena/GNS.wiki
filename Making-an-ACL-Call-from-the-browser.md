### Prerequisites - Set up GNS

Follow the instructions in the [Getting Started](https://github.com/MobilityFirst/GNS/wiki/Getting-Started) to get GNS up and running. 
The **Getting Started** wiki page helps you obtain GNS, and run  single node local, multi-node local, and distributed GNS and also provides an overview of the configuration properties.

### Start GNS : Single node local GNS server
Making sure that there are no other instances of the local server running, start a single node local server.
A mongoDb instance is not required as an in-memory database is used for the purposes of the demo. But for this to work with a mongoDb instance the flag `IN_MEMORY_DB` should be set to `false`.

Start a single node instance using the following configuration file found under the `conf` folder: `gnsserver.1webaclexample.local.properties`

```
$ bin/gpServer.sh -DgigapaxosConfig=conf/gnsserver.1webaclexample.local.properties start all
```

The following command
```
$ bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.gnsclient.examples.ClientWebACLExample
```
 creates a reader GUID - `reader@gns.name` and an account GUID `user@gns.name`. It also creates the following fields for the account:
```
{
    "name" : "John Doe",
    "id" : "ES_JD_123",
    "location" : "Amherst",
    "contact" : 0123456789,
    "type" : "USER",
    "status" : "EMPLOYEE"
}
```

During initialization, a Read ACL for the reader is added on the fields `name` and `id` and the ACL on the fields `location`, `type`, `status`, `contact` is removed. This implies that the reader can now only read the `name` and `id` and cannot read the other fields - `location`, `contact`, `type`, and `status`.

Now under the root folder of the repository, in the path : `examples/acl/`open the `index.html` file in your browser.

In the page that shows up, three fields next to three buttons can be seen. 

* For the `Fetch GUID from Alias` button, enter the alias of the account you want to look up. If the account exists, a pop up shows up with the GUID of the account, else an `Error !` message is shown.
 Here enter `user@gns.name` and press the button : `Fetch GUID from Alias`. A value is shown below as using the label `GUID`. This is the GUID of the alias. If no such alias exists, the message `Error !` is shown.

* For the `Fetch Alias from GUID` button, enter the GUID of the account you want to look up. For this case, use the value of the GUID which can be obtained by entering the alias `user@gns.name` and copying and pasting that value in the input field to the button `Fetch Alias from GUID`. If the GUID exists, a message up shows up with the alias of the account, else an `Error !` message is shown.

* To see the populated fields for the alias `user@gns.name`, use the `Get Record Data` button to fetch the fields. These show at the bottom of the box. These values can be used to see the field names.

* For the 'Read ACL controlled field', enter the field whose value needs to be queried. 
 Here two cases can happen -
  - The reader is in the list of allowed GUIDs of the READ ACL list of the field  - a pop up shows up with the value of the field. 
    - In our case, if the field key `name` (or `id`) is entered, the field value shows up below, with the value of the field (`John Doe` in our case for the field key `name` and `ES_JD_123` for the field key `id`). This is because the reader is in the READ ACL list of the GUIDs for the field `name` and `id`. 

  - The reader is not in the list of allowed GUIDs of the READ ACL list of the field  - a pop up shows up with the message "ACCESS DENIED". 
    - In our case, if the field key `location` (or any one of `contact`, `type` or `status`) is entered, a message is shown `Access Denied`. This is because the reader is not in the READ ACL list of the GUIDs for the field `location`, `contact`, `type` and `status`. 


To add any the `reader@gns.name` GUID to the READ ACL list of a field where it currently is not added, the following command can be used. 

```
$ bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.gnsclient.examples.ClientWebACLExample <field_name> add
```
Where `<field_name>` could be any of the fields which do not have the GUID in their READ ACL list. 

For example, to add the reader GUID to the READ ACL list of the field `location` the following command is used:
```
$ bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.gnsclient.examples.ClientWebACLExample location add
```

Now on the page, on entering `location` for the `Read ACL` text, we see that we are now allowed to read the value of the field.

To remove the reader from the READ ACL list of the field location, run 
```
$ bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.gnsclient.examples.ClientWebACLExample location remove
```
Now on the page, on entering `location` for the `Read ACL` text, we see that we are not allowed to read the value of the field.

Thus, the command : 
```
$ bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.gnsclient.examples.ClientWebACLExample 
```
with the arguments : `<field_name> <add/remove>`
can be used to add/remove the reader GUID from the READ ACL list of the `field_name

At the end, use the following command to delete the user and reader accounts : 

```
$ bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.gnsclient.examples.ClientWebACLExample delete
```


The GNS server can be stopped by : 
```
$ bin/gpServer.sh stop all
```