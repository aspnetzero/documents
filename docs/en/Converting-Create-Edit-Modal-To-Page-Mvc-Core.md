# Converting Create/Edit Modal to Page

In this document we will explain how to convert AspNet Zero's tenant create & edit modals to regular mvc pages.

## Create Tenant

### Create Action Result 

Create action result named **Create**. Copy **CreateModal** partial view result into that and change necessary parts as seen below

```csharp
[AbpMvcAuthorize(AppPermissions.Pages_Tenants_Create)]
public async Task<ActionResult> Create()
{
    var editionItems = await _editionAppService.GetEditionComboboxItems();
    var defaultEditionName = _commonLookupAppService.GetDefaultEditionName().Name;
    var defaultEditionItem = editionItems.FirstOrDefault(e => e.DisplayText == defaultEditionName);
    if (defaultEditionItem != null)
    {
        defaultEditionItem.IsSelected = true;
    }

    var viewModel = new CreateTenantViewModel(editionItems)
    {
        PasswordComplexitySetting = await _passwordComplexitySettingStore.GetSettingsAsync()
    };
    return View(viewModel);
}

```

### Create View File

Then create view named **Create** in `Areas/[AppAreaName]/Views/Tenants` folder.

Copy **_CreateModel.cshtml**  into your new **Create.cshtml** .

Remove modal header, footer partialviews and  modal body tag. Add a `card` that surrounds the form tag, and an `<abp-page-subheader>` for the page title.

The result will be like seen below:

```html
@using Abp.Json
@using MyCompanyName.AbpZeroTemplate.MultiTenancy
@using MyCompanyName.AbpZeroTemplate.Web.Areas.AppAreaName.Models.Tenants
@model CreateTenantViewModel
@section Scripts
{
    <script src="~/view-resources/Areas/AppAreaName/Views/Tenants/Create.js"></script>
    <script>
        window.passwordComplexitySetting = @Html.Raw(Model.PasswordComplexitySetting.ToJsonString(indented: true));
    </script>
}

<abp-page-subheader title="@L("CreateNewTenant")"></abp-page-subheader>

<div class="@(await GetContainerClass())">
    <div class="card">
        <div class="card-body">
            <form name="TenantInformationsForm">
                <div class="mb-5">
                    <label for="TenancyName" class="form-label required">@L("TenancyName")</label>
                    <input id="TenancyName" class="form-control" type="text" name="TenancyName" required maxlength="@Tenant.MaxTenancyNameLength" regex="@Tenant.TenancyNameRegex">
                </div>

                <div class="mb-5">
                    <label for="Name" class="form-label required">@L("Name")</label>
                    <input id="Name" type="text" name="Name" class="form-control" required maxlength="@Tenant.MaxNameLength">
                </div>

                <div class="checkbox-list">
                    <label class="form-check form-check-custom form-check-solid mb-2">
                        <input id="CreateTenant_UseHostDb" type="checkbox" name="UseHostDb" class="form-check-input" value="true" checked="checked">
                        <span class="form-check-label">@L("UseHostDatabase")</span>
                    </label>
                </div>

                <div class="form-group mb-5" style="display: none">
                    <label for="ConnectionString" class="form-label required">@L("DatabaseConnectionString")</label>
                    <input id="ConnectionString" type="text" name="ConnectionString" class="form-control" required maxlength="@Tenant.MaxConnectionStringLength">
                </div>

                <div class="mb-5">
                    <label for="AdminEmailAddress" class="form-label required">@L("AdminEmailAddress")</label>
                    <input id="AdminEmailAddress" type="email" name="AdminEmailAddress" class="form-control" required maxlength="@MyCompanyName.AbpZeroTemplate.Authorization.Users.User.MaxEmailAddressLength">
                </div>

                <div class="checkbox-list">
                    <label class="form-check form-check-custom form-check-solid mb-2">
                        <input id="CreateTenant_SetRandomPassword" type="checkbox" name="SetRandomPassword" class="form-check-input" value="true" checked="checked">
                        <span class="form-check-label">@L("SetRandomPassword")</span>
                    </label>
                </div>

                <div class="mb-5 tenant-admin-password" style="display: none">
                    <label for="CreateTenant_AdminPassword" class="form-label">@L("Password")</label>
                    <input id="CreateTenant_AdminPassword" type="password" name="AdminPassword" class="form-control" maxlength="@MyCompanyName.AbpZeroTemplate.Authorization.Users.User.MaxPlainPasswordLength" autocomplete="new-password">
                </div>

                <div class="mb-5 tenant-admin-password" style="display: none">
                    <label for="AdminPasswordRepeat" class="form-label">@L("PasswordRepeat")</label>
                    <input id="AdminPasswordRepeat" type="password" name="AdminPasswordRepeat" class="form-control" maxlength="@MyCompanyName.AbpZeroTemplate.Authorization.Users.User.MaxPlainPasswordLength" equalto="#CreateTenant_AdminPassword" autocomplete="new-password">
                </div>

                <div class="mb-5">
                    <label for="EditionId" class="form-label">@L("Edition")</label>
                    <select class="form-select" id="EditionId" name="EditionId">
                        @foreach (var edition in Model.EditionItems)
                        {
                            <option value="@edition.Value" data-isfree="@edition.IsFree">@edition.DisplayText</option>
                        }
                    </select>
                </div>

                <div class="checkbox-list subscription-component">
                    <label class="form-check form-check-custom form-check-solid mb-2">
                        <input id="CreateTenant_IsUnlimited" type="checkbox" name="IsUnlimited" class="form-check-input" value="true">
                        <span class="form-check-label">@L("UnlimitedTimeSubscription")</span>
                    </label>
                </div>

                <div class="mb-5 subscription-component">
                    <label for="SubscriptionEndDateUtc" class="form-label required">@L("SubscriptionEndDateUtc")</label>
                    <input id="SubscriptionEndDateUtc" type="datetime" name="SubscriptionEndDateUtc" class="form-control date-time-picker" required>
                </div>

                <div class="checkbox-list subscription-component">
                    <label class="form-check form-check-custom form-check-solid mb-2">
                        <input id="CreateTenant_IsInTrialPeriod" type="checkbox" name="IsInTrialPeriod" class="form-check-input" value="true">
                        <span class="form-check-label">@L("IsInTrialPeriod")</span>
                    </label>
                </div>

                <div class="checkbox-list">
                    <label class="form-check form-check-custom form-check-solid mb-2">
                        <input id="CreateTenant_ShouldChangePasswordOnNextLogin" type="checkbox" name="ShouldChangePasswordOnNextLogin" class="form-check-input" value="true" checked="checked">
                        <span class="form-check-label">@L("ShouldChangePasswordOnNextLogin")</span>
                    </label>
                    <label class="form-check form-check-custom form-check-solid mb-2">
                        <input id="CreateTenant_SendActivationEmail" type="checkbox" name="SendActivationEmail" class="form-check-input" value="true" checked="checked">
                        <span class="form-check-label">@L("SendActivationEmail")</span>
                    </label>
                    <label class="form-check form-check-custom form-check-solid">
                        <input id="CreateTenant_IsActive" type="checkbox" name="IsActive" class="form-check-input" value="true" checked="checked">
                        <span class="form-check-label">@L("Active")</span>
                    </label>
                </div>
            </form>
        </div>
        <div class="card-footer d-flex justify-content-end gap-3">
            <a href="/AppAreaName/Tenants" class="btn btn-light-primary fw-bold">@L("Cancel")</a>
            <button id="btnCreateTenant" type="button" class="btn btn-primary fw-bold">
                <i class="fa fa-save" aria-hidden="true"></i>
                <span>@L("Save")</span>
            </button>
        </div>
    </div>
</div>
```

### Create Javascript File

Create javascript file named **Create.js**.

Copy **_CreateModal.js** into **Create.js**. 

Search `modal.find` and replace all with `$` . 

Remove modal function and take their content.

The result will be like seen below:



```javascript
(function () {
    $(function () {
        //Custom validation type for tenancy name
        $.validator.addMethod("tenancyNameRegex", function (value, element, regexpr) {
            return regexpr.test(value);
        }, app.localize('TenancyName_Regex_Description'));

        var _tenantService = abp.services.app.tenant;
        var _$tenantInformationForm = null;
        var _passwordComplexityHelper = new app.PasswordComplexityHelper();

        _$tenantInformationForm = $('form[name=TenantInformationsForm]');
        _$tenantInformationForm.validate({
            rules: {
                TenancyName: {
                    tenancyNameRegex: new RegExp(_$tenantInformationForm.find('input[name=TenancyName]').attr('regex'))
                }
            }
        });

        //Show/Hide password inputs when "random password" checkbox is changed.
        var passwordInputs = $('input[name=AdminPassword],input[name=AdminPasswordRepeat]');
        var passwordInputGroups = passwordInputs.closest('.tenant-admin-password');

        _passwordComplexityHelper.setPasswordComplexityRules(passwordInputs, window.passwordComplexitySetting);

        $('#CreateTenant_SetRandomPassword').change(function () {
            if ($(this).is(':checked')) {
                passwordInputGroups.slideUp('fast');
                passwordInputs.removeAttr('required');
            } else {
                passwordInputGroups.slideDown('fast');
                passwordInputs.attr('required', 'required');
            }
        });

        //Show/Hide connection string input when "use host db" checkbox is changed.

        var connStringInput = $('input[name=ConnectionString]');
        var connStringInputGroup = connStringInput.closest('.form-group');

        $('#CreateTenant_UseHostDb').change(function () {
            if ($(this).is(':checked')) {
                connStringInputGroup.slideUp('fast');
                connStringInput.removeAttr('required');
            } else {
                connStringInputGroup.slideDown('fast');
                connStringInput.attr('required', 'required');
            }
        });

        $('.date-time-picker').daterangepicker({
            singleDatePicker: true,
            timePicker: true,
            startDate: moment().startOf('minute'),
            locale: {
                format: 'L LT'
            }
        });

        var $subscriptionEndDateDiv = $('input[name=SubscriptionEndDateUtc]').parent('div');
        var $isUnlimitedInput = $('#CreateTenant_IsUnlimited');
        var subscriptionEndDateUtcInput = $('input[name=SubscriptionEndDateUtc]');
        function toggleSubscriptionEndDateDiv() {
            if ($isUnlimitedInput.is(':checked')) {
                $subscriptionEndDateDiv.slideUp('fast');
                subscriptionEndDateUtcInput.removeAttr('required');
            } else {
                $subscriptionEndDateDiv.slideDown('fast');
                subscriptionEndDateUtcInput.attr('required', 'required');
            }
        }

        $isUnlimitedInput.change(function () {
            toggleSubscriptionEndDateDiv();
        });

        var $editionCombobox = $('#EditionId');
        $editionCombobox.change(function () {
            var isFree = $('option:selected', this).attr('data-isfree') === "True";
            var selectedValue = $('option:selected', this).val();

            if (selectedValue === "" || isFree) {
                $('.subscription-component').slideUp('fast');
                if (isFree) {
                    $isUnlimitedInput.prop("checked", true);
                } else {
                    $isUnlimitedInput.prop("checked", false);
                }
            } else {
                $('.subscription-component').slideDown('fast');
            }
        });

        toggleSubscriptionEndDateDiv();
        $editionCombobox.trigger('change');

        function save() {
            if (!_$tenantInformationForm.valid()) {
                return;
            }

            var tenant = _$tenantInformationForm.serializeFormToObject();

            //take selected date as UTC
            if ($('#CreateTenant_IsUnlimited').is(':visible') && !$('#CreateTenant_IsUnlimited').is(':checked')) {
                tenant.SubscriptionEndDateUtc = $('.date-time-picker').data('daterangepicker').startDate.format("YYYY-MM-DDTHH:mm:ss") + 'Z';
            } else {
                tenant.SubscriptionEndDateUtc = null;
            }

            if (tenant.SetRandomPassword) {
                tenant.Password = null;
                tenant.AdminPassword = null;
            }

            if (tenant.UseHostDb) {
                tenant.ConnectionString = null;
            }

            abp.ui.setBusy();
            _tenantService.createTenant(
                tenant
            ).done(function () {
                abp.notify.info(app.localize('SavedSuccessfully'));
                window.location.href = "/AppAreaName/Tenants";
            }).always(function () {
                abp.ui.clearBusy();
            });
        };

        $("#btnCreateTenant").click(save);//Now there is no modal button. Thats why you need to call save function with another button
    });
})();
```

And finally go **Index.cshtml** and change **Create new tenant** button as seen below

```html
<a href="/[AppAreaName]/Tenants/Create" class="btn btn-primary">
    <i class="fa fa-plus"></i> @L("CreateNewTenant")
</a>
```

### Result

![converting-modal-to-page-tenant-create](images/converting-modal-to-page-tenant-create.png)





## Edit Tenant

Converting edit modal to edit page has same step with converting create modal to create page. The results will be as seen below.

### Create Action Result

*TenantsController.cs*

```csharp
[AbpMvcAuthorize(AppPermissions.Pages_Tenants_Edit)]
public async Task<ActionResult> Edit(int id)
{
    var tenantEditDto = await _tenantAppService.GetTenantForEdit(new EntityDto(id));
    var editionItems = await _editionAppService.GetEditionComboboxItems(tenantEditDto.EditionId);
    var viewModel = new EditTenantViewModel(tenantEditDto, editionItems);

    return View(viewModel);
}
```



### Create View File

*Edit.cshtml*

```html
@using Abp.Extensions
@using MyCompanyName.AbpZeroTemplate.MultiTenancy
@using MyCompanyName.AbpZeroTemplate.Web.Areas.AppAreaName.Models.Tenants
@model EditTenantViewModel

@section Scripts
{
    <script src="~/view-resources/Areas/AppAreaName/Views/Tenants/Edit.js"></script>
}

<abp-page-subheader title="@L("EditTenant")" description="@Model.Tenant.TenancyName"></abp-page-subheader>

<div class="@(await GetContainerClass())">
    <div class="card">
        <div class="card-body">
            <form name="TenantInformationsForm">

                <input type="hidden" name="Id" value="@Model.Tenant.Id" />
                <input type="hidden" name="TenancyName" value="@Model.Tenant.TenancyName" />

                <div class="mb-5">
                    <label for="Name" class="form-label required">@L("Name")</label>
                    <input id="Name" type="text" name="Name" value="@Model.Tenant.Name" class="form-control" required maxlength="@Tenant.MaxNameLength">
                </div>

                @if (!Model.Tenant.ConnectionString.IsNullOrEmpty())
                {
                    <div class="mb-5">
                        <label for="ConnectionString" class="form-label required">@L("DatabaseConnectionString")</label>
                        <input id="ConnectionString" type="text" name="ConnectionString" class="form-control" value="@Model.Tenant.ConnectionString" required maxlength="@Tenant.MaxConnectionStringLength">
                        <div class="form-text text-warning">@L("TenantDatabaseConnectionStringChangeWarningMessage")</div>
                    </div>
                }

                <div class="mb-5">
                    <label for="EditionId" class="form-label">@L("Edition")</label>
                    <select class="form-select" id="EditionId" name="EditionId">
                        @foreach (var edition in Model.EditionItems)
                        {
                            <option value="@edition.Value" data-isfree="@edition.IsFree" selected="@edition.IsSelected">@edition.DisplayText</option>
                        }
                    </select>
                </div>

                <div class="checkbox-list subscription-component">
                    <label class="form-check form-check-custom form-check-solid mb-2">
                        <input id="CreateTenant_IsUnlimited" type="checkbox" name="IsUnlimited" class="form-check-input" value="true" @(!Model.Tenant.SubscriptionEndDateUtc.HasValue ? "checked=\"checked\"" : "")>
                        <span class="form-check-label">@L("UnlimitedTimeSubscription")</span>
                    </label>
                </div>

                <div class="mb-5 position-relative">
                    <label for="SubscriptionEndDateUtc" class="form-label required">@L("SubscriptionEndDateUtc")</label>
                    <input id="SubscriptionEndDateUtc" type="datetime" name="SubscriptionEndDateUtc" value="@(Model.Tenant.SubscriptionEndDateUtc)" class="form-control date-time-picker" @(!Model.Tenant.SubscriptionEndDateUtc.HasValue ? "required" : "")>
                </div>

                <div class="checkbox-list subscription-component">
                    <label class="form-check form-check-custom form-check-solid mb-2">
                        <input id="EditTenant_IsInTrialPeriod" type="checkbox" name="IsInTrialPeriod" class="form-check-input" value="true" @(Model.Tenant.IsInTrialPeriod ? "checked=\"checked\"" : "")>
                        <span class="form-check-label">@L("IsInTrialPeriod")</span>
                    </label>
                </div>

                <div class="checkbox-list">
                    <label class="form-check form-check-custom form-check-solid">
                        <input id="EditTenant_IsActive" type="checkbox" name="IsActive" class="form-check-input" value="true" @Html.Raw(Model.Tenant.IsActive ? "checked=\"checked\"" : "")>
                        <span class="form-check-label">@L("Active")</span>
                    </label>
                </div>

            </form>
        </div>
        <div class="card-footer d-flex justify-content-end gap-3">
            <a href="/AppAreaName/Tenants" class="btn btn-light-primary fw-bold">@L("Cancel")</a>
            <button id="btnEditTenant" type="button" class="btn btn-primary fw-bold">
                <i class="fa fa-save" aria-hidden="true"></i>
                <span>@L("Save")</span>
            </button>
        </div>
    </div>
</div>
```

### Create Javascript File

*Edit.js*

```javascript
(function () {
    $(function () {
        var _tenantService = abp.services.app.tenant;
        var _$tenantInformationForm = null;


        _$tenantInformationForm = $('form[name=TenantInformationsForm]');
        _$tenantInformationForm.validate();

        var $datePicker = $('.date-time-picker');
        $datePicker.daterangepicker({
            singleDatePicker: true,
            timePicker: true,
            startDate: $datePicker.val() ? $datePicker.val() : moment().startOf('minute'),
            locale: {
                format: 'L LT'
            }
        });

        var $subscriptionEndDateDiv = $('input[name=SubscriptionEndDateUtc]').parent('div');
        var isUnlimitedInput = $('#CreateTenant_IsUnlimited');
        function toggleSubscriptionEndDateDiv() {
            if (isUnlimitedInput.is(':checked')) {
                $subscriptionEndDateDiv.slideUp('fast');
            } else {
                $subscriptionEndDateDiv.slideDown('fast');
            }
        }

        isUnlimitedInput.change(function () {
            toggleSubscriptionEndDateDiv();
        });

        var $editionCombobox = $('#EditionId');
        var $isInTrialCheckbox = $('#EditTenant_IsInTrialPeriod');
        $editionCombobox.change(function () {
            var isFree = $('option:selected', this).attr('data-isfree') === "True";
            var selectedValue = $('option:selected', this).val();
            if (isFree) {
                $isInTrialCheckbox.closest('div').slideUp('fast');
            } else {
                $isInTrialCheckbox.closest('div').slideDown('fast');
            }

            if (selectedValue <= 0) {
                $('.subscription-component').slideUp('fast');
                if (!isUnlimitedInput.is(':checked')) {
                    $subscriptionEndDateDiv.slideDown('fast');
                }
            } else {
                $('.subscription-component').slideDown('fast');
            }
        });

        $editionCombobox.trigger('change');
        toggleSubscriptionEndDateDiv();


        function edit() {
            if (!_$tenantInformationForm.valid()) {
                return;
            }

            var tenant = _$tenantInformationForm.serializeFormToObject();

            //take selected date as UTC
            if ($('#CreateTenant_IsUnlimited').is(':visible') && !$('#CreateTenant_IsUnlimited').is(':checked')) {
                tenant.SubscriptionEndDateUtc = $('.date-time-picker').data('daterangepicker').startDate.format("YYYY-MM-DDTHH:mm:ss") + 'Z';
            } else {
                tenant.SubscriptionEndDateUtc = null;
            }

            abp.ui.setBusy();
            _tenantService.updateTenant(
                tenant
            ).done(function () {
                abp.notify.info(app.localize('SavedSuccessfully'));
                location.href="/AppAreaName/Tenants";
            }).always(function () {
               abp.ui.clearBusy();
            });
        };

        $("#btnEditTenant").click(edit);
    });
})();
```

Then go index.js and change edit button on data table.

```javascript
{
    text: app.localize('Edit'),
    visible: function () {
        return _permissions.edit;
    },
    action: function (data) {
        location.href = "/AppAreaName/Tenants/Edit?id=" + data.record.id;//change that
    }
},
```

### Result

![converting-modal-to-page-tenant-edit](images/converting-modal-to-page-tenant-edit.png)