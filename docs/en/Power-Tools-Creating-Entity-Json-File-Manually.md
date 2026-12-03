# Entity JSON Reference

Power Tools stores each entity definition as a JSON file in the project's `AspNetZeroRadTool` working folder. The web UI creates and edits these files for you, but you can also edit them manually for advanced scenarios or headless generation.

## When to Edit JSON Manually

Manual JSON editing is useful when you want to:

* Generate entities from automation scripts.
* Review or version entity definitions directly.
* Create an entity definition without opening the web UI.
* Adjust an option that is easier to edit as JSON.

After creating or editing the JSON file, you can generate it from the web UI or by running headless mode from the `AspNetZeroRadTool` folder:

```bash
aspnetzero-powertools YourEntity.json --no-wait --format
```

## Creating Input File

Create a JSON file in the `AspNetZeroRadTool` working folder. The file name is usually based on namespace and entity name, for example `Products.Product.json`.

JSON fields are case sensitive.

## Entity Fields

| Name | Description |
| --- | --- |
| IsRegenerate | Set `true` if this entity was generated before. |
| MenuPosition | Menu path for the generated page. Examples: `main`, `admin`, a custom menu position such as `Catalog/Products` (groups under the root menu), or `admin/Reports` (groups under Administration; the entity keeps the permissions and routes of `admin`). |
| MenuPlacement | Optional. Where the menu item goes in its group (the group is set by `MenuPosition`): `{ "After": "Users" }` or `{ "Before": "Users" }`, using the name of another menu item of that group (see the note below the table). When `MenuPosition` creates a new group, the group is placed there instead and the menu item goes inside it. If the item is not found, or the value is `null`, the default position is used. **Choose in menu** in the web UI fills it for you. |
| RelativeNamespace | Namespace of your entity, not including the project's root namespace. |
| EntityName | Singular entity name. |
| EntityNamePlural | Plural entity name. |
| TableName | Database table name. |
| PrimaryKeyType | Primary key type. Can be `int`, `long`, `string`, or `Guid`. |
| BaseClass | Entity base class. Can be `Entity`, `AuditedEntity`, `CreationAuditedEntity`, or `FullAuditedEntity`. |
| EntityHistory | Set `true` to track history of this entity. |
| AutoMigration | Set `true` to add an EF Core migration automatically. |
| UpdateDatabase | Set `true` to update the database automatically after adding a migration. |
| CreateUserInterface | Set `true` to generate or modify UI files. |
| CreateViewOnly | Set `true` to generate a detail/view page. |
| CreateExcelExport | Set `true` to generate Excel export support. |
| CreateExcelImport | Set `true` to generate Excel import support. |
| CreateBulkDelete | Set `true` to generate the **Delete selected** bulk operation. See [Bulk Operations](Power-Tools-Bulk-Operations.md). |
| CreateBulkExcelExport | Set `true` to generate the **Export selected** bulk operation. Requires `CreateExcelExport`. |
| CreateBulkUpdateBoolean | Set `true` to generate the **Boolean update** bulk operation. |
| CreateBulkUpdateEnum | Set `true` to generate the **Enum update** bulk operation. |
| CreateBulkAssignLookup | Set `true` to generate the **Assign lookup** bulk operation. |
| CreateBulkCustomAction | Set `true` to generate the **Custom action stub** bulk operation. |
| IsNonModalCRUDPage | Set `true` when create/edit pages are full-page instead of modal-based. |
| IsMasterDetailPage | Set `true` for master-detail pages. |
| GenerateOverridableEntity | Set `true` to create extension classes that are not overwritten during re-generation. |
| GenerateUnitTest | Set `true` to generate unit tests for the application service. |
| GenerateUiTest | Set `true` to generate Playwright UI tests. |
| GenerateMobile | Set `true` to generate .NET MAUI files. |
| TemplateVariants | UI template selections used by the web UI. |
| PagePermission | Host/tenant availability. Example: `"PagePermission": { "Host": true, "Tenant": true }`. |
| Properties | Entity properties. See **Properties Table**. |
| NavigationProperties | Foreign key navigation properties. See **Navigation Properties Table**. |
| NavigationPropertyOneToManyTables | Child entities for master-detail pages. |
| EnumDefinitions | Enum definitions used by the entity. See **Enum Definitions Table**. |
| DefaultSorting | Default sort order of the entity's records. Optional. See **Default Sorting Table**. |

> In `MenuPlacement`, a menu item is referred to by its name: the `AppMenuItem` name in Angular, the `id` in React, and the last part of the page name in MVC. When two items of the same group have the same name, as the host and tenant dashboards do, write the name and the permission separated by a vertical bar, such as `{ "After": "Dashboard|Pages.Tenant.Dashboard" }`.

## Properties Table

| Name | Description |
| --- | --- |
| Name | Property name. |
| Type | Property type. Can be `string`, `bool`, `byte`, `short`, `DateTime`, `decimal`, `double`, `Guid`, `int`, `long`, or an enum name. |
| MaxLength | Maximum string length. |
| MinLength | Minimum string length. |
| Range | Numeric range configuration. |
| Required | Whether the property is required. |
| Nullable | Whether the property is nullable. |
| Regex | Regular expression validation pattern. |
| UserInterface | UI options for list, advanced filter, and create/update forms. |

## Navigation Properties Table

| Name | Description |
| --- | --- |
| Namespace | Namespace of the foreign entity. |
| ForeignEntityName | Foreign entity name. |
| ForeignEntityNamePlural | Foreign entity plural name. |
| IdType | Foreign key type. |
| IsNullable | Whether the foreign key is nullable. |
| PropertyName | Property name that stores the foreign key. |
| DisplayPropertyName | Foreign entity property displayed in lookup UI. |
| DuplicationNumber | Suffix number used when multiple navigation properties point to the same entity. |
| RelationType | Currently `single`. |
| ViewType | Lookup UI type, such as `LookupTable`, `Dropdown`, or typeahead-supported options depending on project version. |

## One-to-Many Navigation Table

| Name | Description |
| --- | --- |
| EntityJson | Child entity JSON file name. |
| ForeignPropertyName | Property name on the child entity that stores the foreign key. |
| IsNullable | Whether the child foreign key is nullable. |
| DisplayPropertyName | Master entity property displayed on child pages. |
| ViewType | `LookupTable` or `Dropdown`. |

## Enum Definitions Table

| Name | Description |
| --- | --- |
| Name | Enum name. |
| Namespace | Enum namespace. |
| EnumProperties | Enum members. Example: `"EnumProperties": [{ "Name": "Liquid", "Value": 1 }]`. |

## Default Sorting Table

`DefaultSorting` is an optional list of sort columns. The columns are applied in the order they are written.

| Name | Description |
| --- | --- |
| PropertyName | Column to sort by. Can be `Id`, an audit column of the base class, or a property whose type is `string`, `bool`, `byte`, `short`, `int`, `long`, `decimal`, `double`, `float`, `DateTime`, `Guid`, or an enum. |
| Direction | `asc` or `desc`. Defaults to `asc`. |

The audit columns depend on `BaseClass`: `CreationTime` for `CreationAuditedEntity`, and `CreationTime` and `LastModificationTime` for `AuditedEntity` and `FullAuditedEntity`. File, JSON object, list, and multilingual properties cannot be sort columns. A column that cannot be sorted is ignored, and Power Tools prints a warning while generating the entity.

The default sorting is used in these places:

* The list page shows the records in this order until the user sorts by a column.
* The Excel export writes the records in this order.
* Lookup tables and dropdowns of the entities that reference this entity list its records in the same order.

Keep these points in mind:

* `Id` is added as the last sort column when it is not in the list, so records with equal values keep the same order on every page.
* A referencing entity reads this entity's JSON file when it is generated. After you change the default sorting, regenerate the entities that reference this one so that their lookup tables and dropdowns follow the new order.
* If you customized the application service templates, the generated code keeps the previous order until you add the `{{Default_Sorting_Here}}`, `{{Default_Sorting_Select_Here}}`, `{{Default_Sorting_OrderBy_Here}}`, and `{{NP_Lookup_Sorting_Here}}` placeholders to your templates.
* Without a default sorting, the list page is sorted by `Id`, and lookup tables and dropdowns are not sorted.

Example: `"DefaultSorting": [{ "PropertyName": "DisplayOrder", "Direction": "desc" }, { "PropertyName": "Name" }]`.

## Example JSON Input

```json
{
  "IsRegenerate": false,
  "MenuPosition": "main",
  "MenuPlacement": null,
  "RelativeNamespace": "Products",
  "EntityName": "Product",
  "EntityNamePlural": "Products",
  "TableName": "Products",
  "PrimaryKeyType": "int",
  "BaseClass": "Entity",
  "EntityHistory": false,
  "AutoMigration": true,
  "UpdateDatabase": true,
  "CreateUserInterface": true,
  "CreateViewOnly": true,
  "CreateExcelExport": true,
  "CreateExcelImport": false,
  "IsNonModalCRUDPage": false,
  "IsMasterDetailPage": false,
  "GenerateOverridableEntity": true,
  "GenerateUnitTest": true,
  "GenerateUiTest": false,
  "GenerateMobile": false,
  "TemplateVariants": {
    "PageTemplate": "",
    "CreateEditTemplate": "",
    "DetailTemplate": ""
  },
  "PagePermission": {
    "Host": true,
    "Tenant": true
  },
  "Properties": [
    {
      "Name": "Name",
      "Type": "string",
      "MaxLength": 25,
      "MinLength": 2,
      "Range": {
        "IsRangeSet": false,
        "MinimumValue": 0,
        "MaximumValue": 0
      },
      "Required": true,
      "Nullable": false,
      "Regex": "",
      "UserInterface": {
        "List": true,
        "AdvancedFilter": true,
        "CreateOrUpdate": true
      }
    },
    {
      "Name": "Type",
      "Type": "ProductType",
      "MaxLength": 0,
      "MinLength": 0,
      "Range": {
        "IsRangeSet": false,
        "MinimumValue": 0,
        "MaximumValue": 0
      },
      "Required": false,
      "Nullable": false,
      "Regex": "",
      "UserInterface": {
        "List": true,
        "AdvancedFilter": true,
        "CreateOrUpdate": true
      }
    }
  ],
  "NavigationProperties": [
    {
      "Namespace": "MyCompanyName.AbpZeroTemplate.Authorization.Users",
      "ForeignEntityName": "User",
      "ForeignEntityNamePlural": "Users",
      "IdType": "long",
      "IsNullable": true,
      "PropertyName": "UserId",
      "DisplayPropertyName": "Name",
      "DuplicationNumber": 0,
      "RelationType": "single",
      "ViewType": "LookupTable"
    }
  ],
  "NavigationPropertyOneToManyTables": [],
  "EnumDefinitions": [
    {
      "Name": "ProductType",
      "Namespace": "MyCompanyName.AbpZeroTemplate.Products",
      "EnumProperties": [
        {
          "Name": "Liquid",
          "Value": 1
        },
        {
          "Name": "Solid",
          "Value": 2
        }
      ]
    }
  ],
  "DefaultSorting": [
    {
      "PropertyName": "Name",
      "Direction": "asc"
    }
  ]
}
```

> JSON file names and JSON field names are case sensitive.
