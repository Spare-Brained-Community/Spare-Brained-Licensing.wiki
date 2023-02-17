The main heart of what you'll want to do in your Extension is implement a convenient method to call that does the following type of call:

```AL
    procedure CheckIfActive(InactiveShowError: Boolean): Boolean
    var
        SPBCheckActive: Codeunit "SPBLIC Check Active";
        AppInfo: ModuleInfo;
    begin
        NavApp.GetCurrentModuleInfo(AppInfo);
        exit(SPBCheckActive.CheckBasic(AppInfo.Id, InactiveShowError));
    end;
```

This gives you the ability to Check if a License is activated.

**InactiveShowError** as a parameter will drive what will happen if the License is not activated.  If `true`, the user will get an Error message.  If `false`, no error will be deployed and you will have to handle the function returning Activation status (true/false).

The Codeunit you will call depending on if you're building against the AppSource Solution or the PTE version here in this repo:
 - AppSource: Codeunit "SPBLIC Check Active"
 - PTE: Codeunit "SPBPL Check Active"


The function you call will depend on which functionality using.  Most scenarios will use the CheckBasic call.

## Where to Check
You can put calls like this throughout your application.  This could include things such as:

- Page - OnOpenPage trigger, you could Error or Close the page based on a *false* check
- Page - OnOpenPage trigger, you can set a Boolean variable, allowing you to control if page parts (fields, subpages, actions) are visible, editable or enabled
- Reports - OnInitReport triggers
- Codeunits

Just about anywhere that makes sense!
