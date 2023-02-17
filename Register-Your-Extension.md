The first step to making use of the Extension is to Register your solution.

Using an Install Codeunit, using the OnInstallAppPerDatabase, you'll need to call this function in the `Extension Registration` Codeunit:

```AL
procedure RegisterExtension(
        AppInfo: ModuleInfo;
        newProductCode: Text[100];
        newProductUrl: Text[250];
        newSupportUrl: Text[250];
        newBillingEmail: Text[250];
        newVersionURL: Text[250];
        newUpdateNewsURL: Text[250];
        daysAllowedBeforeActivationProd: Integer;
        daysAllowedBeforeActivationSandbox: Integer;
        minimumLicensingAppVersion: Version;
        licensePlatform: Enum "SPBLIC License Platform";
        forceUpdate: Boolean)
```

**AppInfo**:
This parameter is a ModuleInfo of your Extension.  If you've not initialized a ModuleInfo before, create a var like `AppInfo: ModuleInfo;`, then call 
```AL
NavApp.GetCurrentModuleInfo(AppInfo);
```

**newProductCode**
For the Gumroad platform (and others), there is some sort of unique immutable ID number for a Subscription on their platform.

**newProductURL**
This will be shown to users and clickable in the Extension Licenses list inside the GUI.  This is ideally a straight and simple path for users to go Purchase a License Key.  This is also used in the **Activation Wizard** for the _Get Product Key_ link.

**newSupportURL**
This will be shown to users and clickable in the Extension Licenses list inside the GUI.  This link should take users to a support page for this Extension.

**newBillingEmail**
This will be shown to users and clickable in the Extension Licenses list inside the GUI.  If the users have a billing question, they should be able to reach someone to help them at this address.

**newVersionURL**
This is optional and can be blank.  This should point to _some_ website that returns only a string that is compatible with a Version (such as 1.0.1.4).  This is what will show to the user if an Update is available.

**newUpdateNewsURL**
This will be shown to users and clickable in the Extension Licenses list inside the GUI only IF a new version is found at the _newVersionURL_. 

**daysAllowedBeforeActivationProd**
How many calendar days is your Extension considered fully functional without being Activated?  This allows for Trial Periods and can be 0.  _Note: On Prem is always treated as Production, since there's no good way to differentiate._

**daysAllowedBeforeActivationSandbox** 
How many calendar days is your Extension considered fully functional without being Activated while running in Sandbox?  This allows for Trial Periods and can be 0. In a Sandbox, you can also even set it to -1 to always allow use in Sandboxes.

**minimumLicensingAppVersion**
This is somewhat redundant to the app.json dependency, but I wanted a way to support a 'minimum version' notice in-application just in case.

**licensePlatform**
Out of the box, at the time of writing, this Extensible Enum only has Gumroad as an option.  This Enum implements Interfaces, so it can be extended.

**forceUpdate**
If this is `true`, any existing URLs, emails, etc will all be overwritten.  This is to support updating existing records when new versions are deployed.
 
## Submodule Registration
There is also a variant available if you are using **Submodules**:

```AL
procedure RegisterExtension(
        AppInfo: ModuleInfo;
        SubModuleId: Guid;
        SubModuleName: Text[100];
        newProductCode: Text[100];
        newProductUrl: Text[250];
        newSupportUrl: Text[250];
        newBillingEmail: Text[250];
        newVersionURL: Text[250];
        newUpdateNewsURL: Text[250];
        daysAllowedBeforeActivationProd: Integer;
        daysAllowedBeforeActivationSandbox: Integer;
        minimumLicensingAppVersion: Version;
        licensePlatform: Enum "SPBLIC License Platform";
        forceUpdate: Boolean)
```

**SubModuleId**
Supply a unique ID for your Submodule.

**SubModuleName**
Supply a name for your Submodule.