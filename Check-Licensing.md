The main heart of what you'll want to do in your Extension is have a convenient method to call that does this:

```AL
    procedure CheckIfActive(InactiveShowError: Boolean): Boolean
    var
        SPBLicenseManagement: Codeunit "SPBLIC Extension Registration";
        AppInfo: ModuleInfo;
    begin
        NavApp.GetCurrentModuleInfo(AppInfo);
        exit(SPBLicenseManagement.CheckIfActive(AppInfo.Id, InactiveShowError));
    end;
```

This gives you the ability to Check if a License is activated.

**InactiveShowError** as a parameter will drive what will happen if the License is not activated.  If `true`, the user will get an Error message.  If `false`, no error will be deployed and you will have to handle the function returning Activation status (true/false).


(more examples to come)