The Submodule concept is implemented to let you license *parts* of your solution and check for parts.  When you **Check** if a license is active, you can supply a Submodule Name to *specifically* check if that part is licensed. 

For example, you might have submodules named **Basic** and **Premium**.  

You could then have an object that is available for **Basic** users that would call like:

```AL
    procedure CheckIfBasicActive(InactiveShowError: Boolean): Boolean
    var
        SPBCheckActive: Codeunit "SPBLIC Check Active";
        AppInfo: ModuleInfo;
    begin
        NavApp.GetCurrentModuleInfo(AppInfo);
        exit(SPBCheckActive.CheckBasicSubmodule(AppInfo.Id, 'BASIC', InactiveShowError));
    end;
```

You could separately have a **Premium** version:
```AL
    procedure CheckIfPremiumActive(InactiveShowError: Boolean): Boolean
    var
        SPBCheckActive: Codeunit "SPBLIC Check Active";
        AppInfo: ModuleInfo;
    begin
        NavApp.GetCurrentModuleInfo(AppInfo);
        exit(SPBCheckActive.CheckBasicSubmodule(AppInfo.Id, 'PREMIUM', InactiveShowError));
    end;
```

This would allow you to control the Page experience much like ApplicationArea.  Example Page - OnOpenPage logic could look like:

```AL
    // global variables on the page
    var
        BasicExperience: Boolean;
        PremiumExperience: Boolean;

    trigger OnOpenPage()
    begin
        BasicExperience: CheckIfBasicActive(false);
        PremiumExperience: CheckIfPremiumActive(false);
    end;
```

This would then allow you to control fields, parts, or actions like:

```AL
    field(StandardSetupValue; Rec."Standard Setup Value")
    {
        Enabled = BasicExperience;
    }
    field(SuperCustomerValue; Rec."Super Customer Value")
    {
        Enabled = PremiumExperience;
    }
```

The potential variations can be extensive using this Submodule system.  You can even internally track Usage or Numbers of users, and have Submodules setup as "Tiers" - such as "SILVER" being tied to "1-50 Active users", or "1000USEPACK" being tied to tracking up to 1000 uses per month.


