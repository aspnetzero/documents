# Theming

This document explains how to adapt the look of the MVC UI to your corporate design: colors, corner radius, and the size of inputs and buttons. You do not need to edit the generated CSS files of Metronic.

> This document is written for v16.1 and later. If you want to add a separate theme next to the existing ones, see [Adding a New Metronic Theme](Adding-New-Metronic-Theme-Mvc-Core.md).

## Which Way to Use

| What you want to change | How |
|---|---|
| Primary color, corner radius, input and button size, font | [Build the theme with your own Sass variables](#building-the-theme-with-sass-variables) |
| Colors of a theme that has no Sass source (themes 3, 5, 7 and 8) | [Override the CSS variables](#overriding-css-variables) |
| Colors of the header and the sidebar | [Override the CSS of the layout](#header-and-sidebar-colors) |

Building the theme is the better way for the primary color and for sizes. Metronic writes some of these values directly into its rules, and a CSS variable cannot change them.

## Building the Theme with Sass Variables

### 1. Get the Metronic Package

The Sass source of Metronic is not a part of the ASP.NET Zero project. Download the Metronic **8.3.3** HTML package from the **Download Metronic Theme** section of the [download page](https://aspnetzero.com/Download) and extract it. The package contains a separate zip file for each demo. Extract the demos you need into one folder, so that it contains the `demo1`, `demo2`... folders. The default theme uses `demo1`, and the other themes use the demo with the same number.

### 2. Write Your Variables

Open `metronic-variables.scss` in the root of the `*.Web.Mvc` project. It is empty by default. Write only the variables that you want to change:

```scss
$primary: #0b6e4f;
$primary-active: #095a41;
$primary-light: #e3f4ee;
$primary-clarity: rgba(#0b6e4f, 0.2);

$primary-dark: #2fa37c;
$primary-active-dark: #3db88e;
$primary-light-dark: #12261f;
$primary-clarity-dark: rgba(#2fa37c, 0.2);

$border-radius: 0.25rem;
$input-btn-padding-y: 0.55rem;
```

* The variables that end with `-dark` belong to the dark mode. The dark mode has its own primary color, so set both groups.
* `$input-btn-padding-y` changes inputs and buttons together, so they keep the same height. Use `$input-padding-y` or `$btn-padding-y` to change only one of them.
* You can find all variables in `src/sass/components/_variables.scss` and `_variables-dark.scss` of a demo folder.
* Some demos set their own values in `src/sass/components/_variables.custom.scss`. If a value does not change in your theme, look at this file and set the variable that you see there too. For example, theme 9 has its own `$btn-border-radius`, `$input-border-radius` and `$form-select-border-radius`, and theme 13 turns off all rounded corners with `$enable-rounded: false`.
* Write only variables in this file, not CSS rules. The file is imported more than once, so a rule would be repeated in the output.

### 3. Run the Task

Set `METRONIC_SRC` to the folder of the extracted package and run the task in the `*.Web.Mvc` project.

PowerShell:

```powershell
$env:METRONIC_SRC = "C:\metronic_8.3.3"
$env:METRONIC_THEME = "default"
npx gulp metronicTheme
```

Bash:

```bash
METRONIC_SRC=/path/to/metronic_8.3.3 METRONIC_THEME=default npx gulp metronicTheme
```

`METRONIC_THEME` is optional. You can write one theme or a comma-separated list, for example `default,theme2`. The task builds all supported themes when it is not set.

The task writes `style.bundle.css` and `style.bundle.rtl.css` into `wwwroot/metronic/themes/<theme>/css`. Commit these files together with `metronic-variables.scss`. Refresh the page to see the result. You do not need to create the bundles again.

### After Upgrading ASP.NET Zero

A new version of ASP.NET Zero can bring new CSS files for the themes. Keep your `metronic-variables.scss` and run the task again after the upgrade. If the new version uses a newer Metronic version, download that package first.

### Limits

* Themes 3, 5, 7 and 8 have no source in Metronic 8.3.3. The task stops with an error message for them. [Override the CSS variables](#overriding-css-variables) for these themes.
* The task does not build `plugins.bundle.css`, which contains the styles of the third-party plugins. These styles read most of their colors from the CSS variables of the theme, so they follow your colors. A few fixed colors remain.
* The layout values that a demo sets in its own `src/sass/layout` folder (for example the background color of the sidebar) replace the values in `metronic-variables.scss`. [Override the CSS of the layout](#header-and-sidebar-colors) instead.

## Overriding CSS Variables

Write your values into `wwwroot/Common/Styles/Themes/<theme>/metronic-customize.less`. The folder of the default theme is `default`. This file is loaded after the theme, so your values win. Then run `npm run create-bundles` to compile the LESS file.

> The login, tenant registration and error pages do not load this file. They always use the default theme. If you build the default theme with Sass variables, these pages follow it. If you override the CSS variables, add the line below after the Metronic styles in `Views/Account/_Layout.cshtml`, `Views/TenantRegistration/_Layout.cshtml` and `Views/Error/_Layout.cshtml`:
>
> ```html
> <link rel="stylesheet" abp-href="/Common/Styles/Themes/default/metronic-customize.css" asp-append-version="true" />
> ```

The example below changes the primary color of the light mode. Metronic keeps the primary color in more than one variable, so the list is long. It also writes the color directly into the rules of some components, such as checked checkboxes, outline buttons and pills. The rules after the variables are necessary for them.

```css
[data-bs-theme="light"] {
    --bs-primary: #0b6e4f;
    --bs-primary-rgb: 11, 110, 79;
    --bs-primary-active: #095a41;
    --bs-primary-light: #e3f4ee;
    --bs-primary-clarity: rgba(11, 110, 79, 0.2);
    --bs-text-primary: #0b6e4f;
    --bs-link-color: #0b6e4f;
    --bs-link-color-rgb: 11, 110, 79;
    --bs-link-hover-color: #095a41;
    --bs-link-hover-color-rgb: 9, 90, 65;
    --bs-component-active-bg: #0b6e4f;
    --bs-component-checked-bg: #0b6e4f;
    --bs-component-hover-color: #0b6e4f;
    --bs-menu-link-color-hover: #0b6e4f;
    --bs-menu-link-color-show: #0b6e4f;
    --bs-menu-link-color-here: #0b6e4f;
    --bs-menu-link-color-active: #0b6e4f;
}

.form-check-input:checked,
.form-check-input[type="checkbox"]:indeterminate,
.form-check.form-check-solid .form-check-input[type="checkbox"]:indeterminate {
    background-color: var(--bs-primary);
    border-color: var(--bs-primary);
}

.btn-outline-primary {
    --bs-btn-color: var(--bs-primary);
    --bs-btn-border-color: var(--bs-primary);
    --bs-btn-hover-bg: var(--bs-primary);
    --bs-btn-hover-border-color: var(--bs-primary);
    --bs-btn-focus-shadow-rgb: var(--bs-primary-rgb);
    --bs-btn-active-bg: var(--bs-primary);
    --bs-btn-active-border-color: var(--bs-primary);
    --bs-btn-disabled-color: var(--bs-primary);
    --bs-btn-disabled-border-color: var(--bs-primary);
}

.nav-pills {
    --bs-nav-pills-link-active-bg: var(--bs-primary);
}
```

A few less common parts, such as range inputs and some focus shadows, still keep the original color. [Build the theme with Sass variables](#building-the-theme-with-sass-variables) if you need to change all of them.

Add a second block with the `[data-bs-theme="dark"]` selector for the dark mode.

### Header and Sidebar Colors

The header and the sidebar have their own variables. In the default theme, they start with `--bs-app-header-` and `--bs-app-sidebar-`. In the other themes, most of them start with `--bs-header-` and `--bs-aside-`. Search for them in the `style.bundle.css` file of your theme, and override them in the same way.

Some layouts write the background color directly into a rule, so a variable cannot change it. Write a rule of your own into the `metronic-customize` file of the theme for them:

| Layout | Selector |
|---|---|
| Default theme with the dark sidebar | `[data-kt-app-layout="dark-sidebar"] .app-sidebar` |
| Sidebar of theme 8 | `.aside` |
| Sidebar of theme 13 | `.aside` |
| Header of theme 13 | `.header-fixed .header, .header-tablet-and-mobile-fixed .header` |

For example:

```css
[data-kt-app-layout="dark-sidebar"] .app-sidebar {
    background-color: #0b3d2e;
}
```

## How the Other Controls Follow the Theme

The pages use Bootstrap markup (`form-control`, `btn`, `card`, `form-check`), which is styled by the Metronic theme itself. The styles of DataTables, Select2 and the date range picker are in `plugins.bundle.css`. They read their colors from the CSS variables of the theme, so they follow it too.

A Select2 box gets its size from the `form-select` class. `wwwroot/Common/Styles/metronic-customize.less` sets the height and the padding of the boxes that this class does not cover: boxes with multiple selection and the search box of the menu. It takes them from the `--app-control-*` variables below.

| Variable | Default value |
|---|---|
| `--app-control-padding-y` | `0.775rem` |
| `--app-control-padding-x` | `1rem` |
| `--app-control-font-size` | `1.1rem` |
| `--app-control-line-height` | `1.5` |
| `--app-control-border-width` | `1px` |
| `--app-control-border-radius` | `var(--bs-border-radius)` |
| `--app-control-color` | `var(--bs-gray-700)` |
| `--app-control-placeholder-color` | `var(--bs-gray-500)` |
| `--app-control-border-color` | `var(--bs-gray-300)` |
| `--app-control-focus-border-color` | `var(--bs-gray-400)` |

When you build the theme with the task above, these variables are created from the same Sass variables as the Bootstrap inputs. You do not need to set them yourself, and all inputs keep the same height.

If you set them by hand, only the controls described above change. A Bootstrap input (`form-control`) keeps the values of the theme, so change it with a rule of its own.

Bootstrap, the jQuery plugins (DataTables, Select2, date range picker and similar) and the Metronic scripts are used side by side on purpose. The Metronic scripts drive the menu, the drawers and the sidebar.

## Writing Pages That Follow the Theme

A page follows the theme only if its markup uses the classes of the theme. The pages of ASP.NET Zero and the current Power Tools templates use these rules. Use them in your own pages too.

| Part | Markup |
|---|---|
| Main button | `btn btn-primary` |
| Secondary button | `btn btn-light` or `btn btn-light-primary` |
| Content box | `card` with `card-header`, `card-body` and `card-footer` |
| Form field | A `mb-5` element that contains a `form-label` and the input |
| Select | `form-select` |
| Checkbox | `label.form-check.form-check-custom.form-check-solid` |
| Required field | Add the `required` class to the label, do not write `*` into its text |
| Buttons side by side | `d-flex justify-content-end gap-2` |
| Icon in a page | Font Awesome (`fa fa-search`) |
| Button with only an icon | Give it a name: `<button type="button" class="btn btn-icon btn-primary" aria-label="@L("Search")">` |

An example with a required text field and a checkbox:

```html
<div class="mb-5">
    <label for="Name" class="form-label required">@L("Name")</label>
    <input id="Name" type="text" name="Name" class="form-control" required>
</div>

<label class="form-check form-check-custom form-check-solid mb-5">
    <input type="checkbox" name="IsActive" class="form-check-input" value="true">
    <span class="form-check-label">@L("Active")</span>
</label>
```

Avoid fixed colors and sizes in `style` attributes. Use the utility classes (`text-gray-700`, `bg-light-primary`, `w-100`) or the CSS variables of the theme (`var(--bs-primary)`).

### Old Classes

Some classes of earlier Metronic and Bootstrap versions have no effect in the current themes. If your own pages or pages generated by an earlier version of Power Tools use them, replace them as below. Pages that Power Tools generated earlier keep their markup until you regenerate them.

| Old | New |
|---|---|
| `card card-custom gutter-b` | `card` |
| `btn btn-primary blue` | `btn btn-primary` |
| `btn-default` | `btn-light` |
| `btn-block` | `w-100` |
| `form-group` | `mb-5` |
| `text-left`, `text-right` | `text-start`, `text-end` |
| `float-left`, `float-right` | `float-start`, `float-end` |
| `ml-*`, `mr-*`, `pl-*`, `pr-*` | `ms-*`, `me-*`, `ps-*`, `pe-*` |
| `font-weight-bold` | `fw-bold` |
| `input-group-append` | Remove the wrapper and keep the button |
| `data-toggle`, `data-dismiss` | `data-bs-toggle`, `data-bs-dismiss` |

> Your scripts, styles or tests may use an old class as a selector, for example `closest('.form-group')`. Search for the class before you remove it, and update these places too.
