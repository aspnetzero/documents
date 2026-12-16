# ASP.NET Zero Power Tools Web UI

In this document, we will see how to use the ASP.NET Zero Power Tools web UI to create and generate CRUD pages.

## Open Power Tools

Install Power Tools as described in [Getting Started](Power-Tools-Getting-Started.md), then run:

```bash
aspnetzero-powertools
```

The UI opens in your browser. If Power Tools cannot detect a configured project, select your `.sln` or `.slnx` file on the click switch project menu item.

## Setup and Project Selection

On first run, Power Tools asks you to select an ASP.NET Zero solution file. It then uses the solution's `AspNetZeroRadTool` working folder.

If `config.json` already exists, Power Tools loads it and lets you review the settings. If it does not exist yet, the setup wizard asks for project information, file locations, and license code.

You can switch projects later from **Switch Project** in the sidebar.

## Entities Page

The **Entities** page lists entity JSON files in the selected project's `AspNetZeroRadTool` folder.

From this page, you can:

* Create a new entity.
* Edit an existing entity definition.
* Generate code for one entity.
* Select multiple entities and run batch generation.
* Import an entity from a database table.

![ASP.NET Zero Power Tools Entities Page](images/power-tools-entities.png)

## UI Layout Step

The first step of the entity wizard lets you select generated UI layouts.

Available options depend on your project version and project type. Common options include:

* Page template: None, DataTable, Card View, or Master Detail.
* Create/Edit template: Modal, Offcanvas, or Full Page.
* Detail template: None, Modal, or Full Page.

Selecting **None** for the page template generates only server-side files. Selecting **Master Detail** requires at least one child entity in the one-to-many navigation step.

![ASP.NET Zero Power Tools Entity UI Layout](images/power-tools-entity-generation.png)

## Entity Information Step

The Entity Information step defines the entity-level settings:

1. **Namespace:** Groups related entities under a sub-namespace.
2. **Entity Name:** The singular entity class name.
3. **Entity Name (plural):** Used for generated services, pages, and table names.
4. **Database Table Name:** The database table name. It can be auto-derived from the plural name.
5. **Base Class:** The entity base class, such as `Entity`, `AuditedEntity`, `CreationAuditedEntity`, or `FullAuditedEntity`.
6. **Primary Key:** The primary key type.
7. **Generate Overridable Entity:** Creates extension classes so custom code can survive re-generation.
8. **Menu Position:** The application menu path for generated UI pages: `main`, `admin`, a group path under the root menu such as `Catalog/Products`, or a group path under **Administration** such as `admin/Reports`. Click **Choose in menu** to pick the place in your project's menu instead. See [Choosing the Menu Location](#choosing-the-menu-location).
9. **Create Excel Export Button:** Adds Excel export support.
10. **Create Excel Import Button:** Adds Excel import support.
11. **Track Entity History:** Enables entity history/audit support.
12. **Add Migration:** Creates an EF Core migration after generation.
13. **Update Database:** Applies the migration to the configured database.
14. **Host / Tenant:** Controls whether the generated page is available to the host side, tenant side, or both.
15. **Unit Test:** Generates server-side unit tests for the application service.
16. **UI Test:** Generates Playwright UI tests for the generated pages.
17. **Mobile:** Generates .NET MAUI files for the entity.
18. **Bulk Operations:** Generates actions that work on many records at once. See [Bulk Operations](Power-Tools-Bulk-Operations.md).

> If you select both Host and Tenant, the generated entity is available in both sides.

![ASP.NET Zero Power Tools Entity Information](images/power-tools-entity-generation-entity-info-tab.png)

### Choosing the Menu Location

**Choose in menu** opens your project's menu, read from its navigation file: `app-navigation.service.ts` for Angular, `appNavigation.tsx` for React, or the area's `NavigationProvider` for MVC. The entity's menu item is shown where Power Tools will put it.

Hover between two menu items to choose one of these:

* **Move here:** Puts the menu item at that place.
* **New group here:** Creates a group at that place and puts the menu item in it.

The preview is produced by the same code that runs during generation, so the generated menu matches it. Power Tools can add items to the root menu, to **Administration**, and to the groups it can reach with a menu position, such as the groups it created itself, under the root menu or under **Administration**. ASP.NET Zero's own groups (such as **Saas** and **Notifications**) are shown locked.

A group created under **Administration** gives a menu position such as `admin/Reports`. The entity stays an Administration entity: its permissions, routes and pages are the same as with `admin`, only its menu item goes into the group.

**Apply** fills **Menu Position** and stores the place as `MenuPlacement` in the entity JSON file, so the menu item stays there when you generate the entity again. **Use default position** removes the stored place. Typing a different **Menu Position** also removes it, because the place refers to an item of the previous group.

> In React projects, a menu item placed this way goes exactly where you put it. Without a stored place, React puts generated items in a group named after their namespace.

## Properties Step

The Properties step defines entity properties such as strings, integers, booleans, decimals, dates, GUIDs, and enums.

For each property, you can configure validation and UI behavior, including:

* Required/nullable settings.
* Minimum and maximum length for strings.
* Numeric range.
* Regular expression validation.
* Listing on the table.
* Advanced filtering.
* Create/edit form visibility.

The same step also lets you define enum types used by the entity and the order in which its records are listed. See [Default Sorting](#default-sorting).

![ASP.NET Zero Power Tools Entity Property](images/power-tools-entity-generation-property-modal.png)

### Default Sorting

**Default Sorting** sets the order in which the entity's records are listed. Click **Add Sort Column**, then choose a column and **Ascending** or **Descending**. The first row (**Sort by**) is the main sort column. A **Then by** row orders the records that are equal in all the rows above it. Records that are equal in every row are ordered by `Id`. Use the arrows to reorder the rows and the delete button to remove one.

You can sort by:

* `Id`.
* The audit columns of the base class: `CreationTime` for `CreationAuditedEntity`, and `CreationTime` and `LastModificationTime` for `AuditedEntity` and `FullAuditedEntity`.
* The entity's properties, including enum properties and properties that are not shown on the list page (marked **not listed**). File, JSON, list, and multilingual properties can't be used. A selected column that can no longer be used, for example because its property became multilingual, is marked in the list and removed when you save the entity.

![ASP.NET Zero Power Tools Default Sorting](images/power-tools-default-sorting.png)

Power Tools uses the default sorting in three places:

* **List page:** Records are listed in this order until a column header is clicked. Sort columns that are not shown on the list page are still used.
* **Excel export:** The exported file lists the records in this order.
* **Lookups of other entities:** When another entity has a navigation property to this entity, its lookup table, dropdown, or typeahead lists this entity's records in the same order.

In the example above, categories are listed by `DisplayOrder` from highest to lowest, and categories with the same `DisplayOrder` are listed by name. The **Pick category** dialog of a product lists them in the same order:

![ASP.NET Zero Power Tools Default Sorting in a Lookup Table](images/power-tools-default-sorting-lookup.png)

The lookup methods are generated in the application service of the entity that has the navigation property. After you change the default sorting of an entity, generate the entities that refer to it again to update their lookups.

Without a default sorting, the list page is ordered by `Id`, and the Excel export and lookups list the records in the order the database returns them.

> If you customized the application service templates on the **Templates** page, add the `{{Default_Sorting_Here}}`, `{{Default_Sorting_Select_Here}}`, `{{Default_Sorting_OrderBy_Here}}`, and `{{NP_Lookup_Sorting_Here}}` placeholders to them to use the default sorting. See [Predefined Placeholders](Power-Tools-Understanding-Power-Tools-Templates.md#predefined-placeholders).

## Navigation Properties Step

The Navigation Properties step defines relationships to other entities. Power Tools uses these relationships to generate foreign key fields, lookup dialogs, dropdowns, typeahead controls, and related DTO/service code.

For more information, see [Master Detail Tables](Power-Tools-Master-Detail-Tables.md).

![ASP.NET Zero Power Tools Entity Property](images/power-tools-entity-generation-navigation-properties-modal.png)

## One-to-Many Step

The One-to-Many step is used for master-detail pages. Select child entity JSON files and define how they are connected to the master entity.

## Generating CRUD Pages

After configuring the entity, click **Generate**. Power Tools saves the entity JSON file, opens the generation log page, and streams the output.

![ASP.NET Zero Power Tools Entity Property](images/power-tools-entity-generation-entity-generate.png)

When generation completes, run the application and check the generated page. If the page is not visible, grant the generated permission to your user or role.

## Batch Generation

On the **Entities** page, select multiple entities and click **Generate Selected**. Power Tools calculates a safe generation order based on navigation properties and master-detail relationships, then generates all selected entities.

Batch generation formats generated files once at the end and then runs configured workflow command steps.

![ASP.NET Zero Power Tools Entity Property](images/power-tools-entity-generation-batch-generation.png)


## Project Settings

The **Project Settings** page lets you edit `config.json` from the web UI. You can update project information, file locations, license code, and generation workflow steps.

Generation workflow commands are useful for tasks such as refreshing service proxies, creating bundles, or running host projects during generation.

![ASP.NET Zero Power Tools Entity Property](images/power-tools-project-settings.png)

## Logs

The **Logs** page shows Power Tools backend logs. Use this page when generation fails or when you need details beyond the browser generation output.
