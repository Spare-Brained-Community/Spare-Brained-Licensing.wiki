In version 2.0 and up, the Events available for partners to develop against are as such (this is the AppSource `SPBLIC Events` Codeunit - if using the PTE clone, change `SPBLIC` to `SBPPL`):

```AL
    [IntegrationEvent(false, false)]
    internal procedure OnBeforeLaunchProductUrl(var SPBExtensionLicense: Record "SPBLIC Extension License"; var IsHandled: Boolean)
    begin
    end;

    [IntegrationEvent(false, false)]
    internal procedure OnAfterCheckActiveBasic(var SPBExtensionLicense: Record "SPBLIC Extension License"; IsActive: Boolean);
    begin
    end;

    [IntegrationEvent(false, false)]
    internal procedure OnBeforeVersionCheckUpgradeAvailable(var SPBExtensionLicense: Record "SPBLIC Extension License"; var LatestVersion: Version; var IsHandled: Boolean)
    begin
    end;

    [IntegrationEvent(false, false)]
    internal procedure OnAfterVersionCheckFailure(var SPBExtensionLicense: Record "SPBLIC Extension License"; var ApiHttpRespMessage: HttpResponseMessage)
    begin
    end;

    [IntegrationEvent(false, false)]
    internal procedure OnAfterThrowPossibleMisuse(var SPBExtensionLicense: Record "SPBLIC Extension License")
    begin
    end;

    [IntegrationEvent(false, false)]
    internal procedure OnAfterActivationSuccess(var SPBExtensionLicense: Record "SPBLIC Extension License"; var AppInfo: ModuleInfo)
    begin
    end;

    [IntegrationEvent(false, false)]
    internal procedure OnAfterActivationFailure(var SPBExtensionLicense: Record "SPBLIC Extension License"; var AppInfo: ModuleInfo)
    begin
    end;
    
    [IntegrationEvent(false, false)]
    internal procedure OnAfterLicenseDeactivated(var SPBExtensionLicense: Record "SPBLIC Extension License")
    begin
    end;

    [IntegrationEvent(false, false)]
    internal procedure OnAfterLicenseDeactivatedByPlatform(var SPBExtensionLicense: Record "SPBLIC Extension License"; ResponseBody: Text)
    begin
    end;
```

Hopefully most of these are self explanatory, but one of note for you:

**OnAfterThrowPossibleMisuse** is a great event to hook onto.  The way that the licensing app works - all licensing information is made available in the SPBLIC|SPBPL Extension License
