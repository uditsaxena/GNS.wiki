### Prerequisites - Set up GNS

Follow the instructions in the [Getting Started](https://github.com/MobilityFirst/GNS/wiki/Getting-Started) to get GNS up and running. 
The **Getting Started** wiki page helps you obtain GNS, and run  single node local, multi-node local, and distributed GNS and also provides an overview of the configuration properties.

### Start GNS : Single node local GNS server
Making sure that there are no other instances of the local server running, start a single node local server.
A mongoDb instance is not required as an in-memory database is used for the purposes of the demo. But for this to work with a mongoDb instance the flag `IN_MEMORY_DB` should be set to `false`.

Start a single node instance using the following configuration file found under the `conf` folder: `gnsserver.1webaclexample.local.properties`

```
bin/gpServer.sh -DgigapaxosConfig=conf/gnsserver.1webaclexample.local.properties start all
```

The following command
```
bin/gpClient.sh -DgigapaxosConfig=conf/gnsclient.1local.properties edu.umass.cs.gnsclient.examples.ClientWebACLExample
```
 creates a reader GUID with the alias - `reader@gns.name` and an account GUID with the alias - `user@gns.name`. It also creates the following fields for the account:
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

In the page that shows up, five buttons can be seen. 

* After you press the `Fetch GUID for Alias: "user@gns.name"` button, a value is shown below as using the label `GUID`. This is the GUID of the alias: "user@gns.name". 

* To see the populated fields for the alias `user@gns.name`, use the `Get record data for Alias: "user@gns.name"` button to fetch the fields. These show at the bottom of the box. These values can be used to see the field names.

* For the 'Read ACL controlled field', enter the field whose value needs to be queried. 
 Here two cases can happen -
  - The alias "reader@gns.name" is in the list of allowed GUIDs of the READ ACL list of the field  - the value of the field is displayed at the bottom of the box. 
    - In the present case, if the field key `name` (or `id`) is entered, the field value shows up below, with the value of the field (`John Doe` in our case for the field key `name` and `ES_JD_123` for the field key `id`). This is because the alias "reader@gns.name" is in the READ ACL list of the GUIDs for the field `name` and `id`. 

  - The alias "reader@gns.name" is not in the list of allowed GUIDs of the READ ACL list of the field  - a pop up shows up with the message "ACCESS DENIED". 
    - In this case, if the field key `location` (or any one of `contact`, `type` or `status`) is entered, a message is shown `Access Denied`. This is because the reader is not in the READ ACL list of the GUIDs for the field `location`, `contact`, `type` and `status`. 

The section `Toggle ACL for the fields` can be used to toggle whether the reader's alias is present in the READ ACL of a particular field.

To toggle the presence of the alias "reader@gns.name" in the READ ACL of any field the next two input - buttons can be used. 

For the button "Add reader to field's ACL", enter any of the fields `location`, `status`, `type` or `contact` in the input area to add the reader alias "reader@gns.name" to the READ ACL of that particular field. If the field's ACL already contains the reader's alias, no change will be made and no error is thrown.

Now on the page, on entering `location` for the `Read ACL` text, we see that the reader is now allowed to read the value of the field. Similarly on entering any field key (`name`,`id`,`location`,`type`, `status` or `contact`), the reader is allowed to read that particular field as it is added to the READ ACL of that particular field.

For the button "Remove reader to field's ACL", enter any of the fields `name` or `id` in the input area to remove the reader alias "reader@gns.name" from the READ ACL of that particular field. If the field's ACL already does not contain the reader's alias, no change will be made and no error is thrown.

Now on the page, on entering `name` for the `Read ACL` text, we see that the reader now cannot read the value of the field. Similarly on entering any field key (`name`,`id`,`location`,`type`, `status` or `contact`), the reader cannot read that particular field anymore as it is removed from the READ ACL of that particular field. 
If we enter `location` here again, the reader is removed from the READ ACL of the field `location` again and the reader is not allowed to read the field.

The GNS server can be stopped by : 
```
bin/gpServer.sh stop all
```