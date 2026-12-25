# Edit Mode For Phone Numbers

Up to here , final UI is shown below:

<img src="images/phone-book-edit-mode2.png" alt="Phone book edit mode" class="img-thumbnail" width="762" height="642" />

When we click the **green edit icon** for a person, its row is expanded
and all phone numbers are shown. Then we can delete any number by
clicking the icon at left. We can add a new phone from the inputs at
last line.

## View

Changes in view are shown below:

```html
<div id="AllPeopleList" class="list-group">
    @foreach (var person in Model.Items)
    {
        <div class="list-group-item" data-person-id="@person.Id">
            <div class="d-flex justify-content-between align-items-center">
                <h4>@person.Name @person.Surname</h4>

                <div class="d-flex gap-2">
                    <button type="button" title="@L("Edit")" class="btn btn-sm btn-icon btn-light-success edit-person">
                        <i class="fa fa-pen" aria-hidden="true"></i>
                    </button>
                    @if (IsGranted(AppPermissions.Pages_Tenant_PhoneBook_DeletePerson))
                    {
                        <button type="button" title="@L("Delete")" class="btn btn-sm btn-icon btn-light-danger delete-person">
                            <i class="fa fa-trash" aria-hidden="true"></i>
                        </button>
                    }
                </div>
            </div>
            <p class="mb-0">@person.EmailAddress</p>
            <div class="table-responsive table-phones">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th style="width:10%"></th>
                            <th style="width:15%">@L("Type")</th>
                            <th style="width:75%">@L("PhoneNumber")</th>
                        </tr>
                    </thead>
                    <tbody>
                        @foreach (var phone in person.Phones)
                        {
                            @Html.Partial("_PhoneRowInPersonList", new PhoneRowInPersonListViewModel(phone))
                        }
                        <tr>
                            <td>
                                <button type="button" title="@L("Save")" class="btn btn-sm btn-icon btn-light-success button-save-phone">
                                    <i class="fa fa-save" aria-hidden="true"></i>
                                </button>
                            </td>
                            <td>
                                <select name="Type" class="form-select" aria-label="@L("Type")">
                                    <option value="0">@L("PhoneType_Mobile")</option>
                                    <option value="1">@L("PhoneType_Home")</option>
                                    <option value="2">@L("PhoneType_Business")</option>
                                </select>
                            </td>
                            <td><input type="text" name="Number" class="form-control" aria-label="@L("PhoneNumber")" /></td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    }
</div>
```

We added an edit button for each person. Then added a table for each
person that shows phones of the related person and allows adding a new
phone. Phones table is only shown if we click the edit button. This is
implemented using a bit CSS and javascript (we will see in next
sections).

One important thing here is we rendered phone rows in a **partial
view**. This is done to make this part re-usable. Because we will use
the same partial view when we create a new phone. The
**\_PhoneRowInPersonList** partial view is here:

```html
@model Acme.PhoneBookDemo.Web.Areas.App.Models.PhoneBook.PhoneRowInPersonListViewModel
<tr data-phone-id="@Model.Phone.Id">
    <td>
        <button type="button" title="@L("Delete")" class="btn btn-sm btn-icon btn-light-danger button-delete-phone">
            <i class="fa fa-trash" aria-hidden="true"></i>
        </button>
    </td>
    <td>@Model.GetPhoneTypeAsString()</td>
    <td>@Model.Phone.Number</td>
</tr>
```

And the **PhoneRowInPersonListViewModel** is here:

```csharp
public class PhoneRowInPersonListViewModel
{
    public PhoneInPersonListDto Phone { get; set; }

    public PhoneRowInPersonListViewModel(PhoneInPersonListDto phone)
    {
        Phone = phone;
    }

    public string GetPhoneTypeAsString()
    {
        return LocalizationHelper.GetString(PhoneBookDemoConsts.LocalizationSourceName, "PhoneType_" + Phone.Type);
    }
}
```

## Styles

We're using a **[LESS](https://lesscss.org/)** style here to show the
phones table only for the person that is being edited. Created a file
named **Index.less** and added following lines:

```css
#AllPeopleList {
    .table-phones {
        display: none;
    }

    .person-editing {
        background-color: var(--bs-success-light);

        h4 {
            font-weight: bold;
        }

        .table-phones {
            display: block;
        }
    }
}
```

And add the style to your Index.cshtml page (You can also add minified
versions of styles for other environments like production and staging):

```html
@section Styles
{
    <environment names="Development">
        <link rel="stylesheet" href="~/view-resources/Areas/App/Views/PhoneBook/Index.css" asp-append-version="true" />
    </environment>
}
```

## Scripts

Added following codes into **Index.js**:

```javascript
//Edit person button
$('#AllPeopleList button.edit-person').click(function (e) {
    e.preventDefault();

    var $listItem = $(this).closest('.list-group-item');

    $listItem
        .toggleClass('person-editing')
        .siblings().removeClass('person-editing');
});

//Save phone button
$('#AllPeopleList .button-save-phone').click(function (e) {
    e.preventDefault();

    var $phoneEditorRow = $(this).closest('tr');

    abp.ajax({
        url: abp.appPath + 'App/PhoneBook/AddPhone',
        dataType: 'html',
        data: JSON.stringify({
            personId: $phoneEditorRow.closest('.list-group-item').attr('data-person-id'),
            Type: $phoneEditorRow.find('select[name=Type]').val(),
            Number: $phoneEditorRow.find('input[name=Number]').val()
        })
    }).done(function (result) {
        $(result).insertBefore($phoneEditorRow);
    });
});

//Delete phone button
$('#AllPeopleList').on('click', '.button-delete-phone', function (e) {
    e.preventDefault();

    var $phoneRow = $(this).closest('tr');
    var phoneId = $phoneRow.attr('data-phone-id');

    _personService.deletePhone({
        id: phoneId
    }).done(function () {
        abp.notify.success(app.localize('SuccessfullyDeleted'));
        $phoneRow.remove();
    });
});
```

When click to '**edit person**' button, we simple open/close
(**toggle**) the phones table of related person by using **css**
classes.

In the '**save phone**' button's click, we make an **AJAX** request to
PhoneBookController's **AddPhone** action. Server returns an HTML which
is then inserted to the table. That's why we did this part partial (We
will see PhoneBookController.AddPhone action in the next section).

Lastly, we deleting the phone when clicking to the '**delete phone**'
button and remove the related phone row (tr) from DOM. Notice the event
registration here. We used **on** function of jquery. Thus, the selector
becomes **live**. That means, if we add new elements to the page and any
element matches to the selector, its click event is automatically
binded.

## AddPhone Action

We added AddPhone action to the PhoneController as shown below:

```csharp
[HttpPost]
public async Task<PartialViewResult> AddPhone([FromBody]AddPhoneInput input)
{
    PhoneInPersonListDto phoneInPersonList = await _personAppService.AddPhone(input);
    var model = new PhoneRowInPersonListViewModel(phoneInPersonList);

    return PartialView("_PhoneRowInPersonList", model);
}
```

It simply uses PersonAppService.AddPhone and returns
**\_PhoneRowInPersonList** partial view as response. Thus, we directly
insert returning value to the table. A sample return value is shown
below:

```html
<tr data-phone-id="19">
    <td>
        <button type="button" title="Delete" class="btn btn-sm btn-icon btn-light-danger button-delete-phone">
            <i class="fa fa-trash" aria-hidden="true"></i>
        </button>
    </td>
    <td>Mobile</td>
    <td>129838172</td>
</tr>
```

As you see, this can be directly inserted to the table, as we already do.

## Next

- [Edit Mode For People](Developing-Step-By-Step-Core-Edit-Mode-For-People.md)