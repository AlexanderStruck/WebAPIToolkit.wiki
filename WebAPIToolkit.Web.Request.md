# Method:
### WebAPIToolkit.Web.Request (Method, URI, MSG, callback)

# Description:
Sends a WebAPI-Request

# Parameters:
- Method(string): GET / POST / PATCH / DELETE
- URI (string): URI of the request
- MSG (string): Content of the request
- callback (function): Callback-method if async

# Result: 
Result of the request if sync (Single object)

## Sample:
    var Version = WebAPIToolkit.Web.Request("GET", "RetrieveVersion()", null, null);

    var RetrievedAccount = WebAPIToolkit.Web.Request("GET", "accounts(4c049975-9ba9-e611-80d7-000c29881d41)/?$select=name,creditonhold,description,revenue,accountcategorycode,address1_latitude,_primarycontactid_value,_ownerid_value", null, null);
