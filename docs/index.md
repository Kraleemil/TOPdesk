
# Quick Start
These quick start guides are designed to get you up and running with TOPdesk.
- Connecting to TOPdesk for the first time
- Look at current incidents
- Get a list of all operators
- Use TOPdesk to automate the closure of incidents

## Documentation
- [Command Reference](https://kraleemil.github.io/TOPdesk/commands/TOPdesk.html)



### Assign Proper API Permissions

If you haven't used the TOPdesk API before you will need to get an account with permissions to access the API.

Create a separate permission group that only allows the use of the API. Enable permissions for "Use Application passwords" and "REST API"

Link the newly created permission group to users that should be able to use the API. The permissions/rights for the other modules can come from other permission groups.

### Installing TOPdesk

TOPdesk is hosted on the PowerShell Gallery and can be installed by running Install-Module.

```powershell
Install-Module TOPdesk -Repository PSGallery -Scope CurrentUser
```

### Contributing to TOPdesk

