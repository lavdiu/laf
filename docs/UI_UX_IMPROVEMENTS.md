# LAF Framework — UI/UX & Presentation Layer Roadmap

## 1. Executive Summary & Vision

**LAF (Lulzim Application Framework)** is a PHP 8+ rapid application development (RAD) library using a Database-First Active Record Pattern with Code Generation. While its backend ORM, query builder, schema inspection, and security foundation are modern and robust, its presentation layer retains styling conventions from earlier web eras (e.g. legacy Bootstrap 3/4 artifacts, hardcoded `#EEEEEE` backgrounds, harsh `border-dark` card borders, and faux-input boxes in view mode).

This roadmap outlines a comprehensive plan to modernize LAF's UI components and presentation layer into a **contemporary, cohesive RAD administrative experience** (comparable to modern frameworks like Laravel Filament, Symfony EasyAdmin, or Tailwind/Bootstrap 5.3 SaaS dashboards) while **strictly preserving backwards compatibility** for client applications (`asm`, `routerarena`).

---

## 2. Current Architecture & Identified Shortcomings

| Component Area | Current Implementation | Core Shortcomings & UX Bottlenecks |
|---|---|---|
| **Form View Mode** | [`Text::drawViewMode()`](file:///d:/www/laf/src/Laf/UI/Form/Input/Text.php#L139) wraps fields in `form-control-plaintext border border-secondary border-1 bg-light rounded p-2`. | Fields look like disabled or grayed-out input boxes rather than a readable detail view. Labels have an awkward leading space (`' :'`). No built-in formatters for badges, relative times, or links. |
| **Form Edit Mode** | Standard Bootstrap vertical/row inputs in [`Form`](file:///d:/www/laf/src/Laf/UI/Form/Form.php). | Lacks floating labels, password visibility toggles, clearable inputs, sticky action bars on long forms, dirty state tracking (unsaved changes warnings), and modern drag-and-drop file uploaders. |
| **Static Tables** | [`Laf\UI\Table\Table`](file:///d:/www/laf/src/Laf/UI/Table/Table.php) renders basic HTML tables (`Tr`, `Td`, `Th`). | No empty state handling (empty `<tbody>` on 0 rows). No fluent cell alignment helpers (numeric right-align, status center-align). No sticky table headers. |
| **Data Grids** | [`Laf\UI\Grid\PhpGrid\PhpGrid`](file:///d:/www/laf/src/Laf/UI/Grid/PhpGrid/PhpGrid.php) backed by `grid.js`. | Full-row column filters crowd the header. Action buttons stretch row width. The loading indicator uses a heavy, blocking gray overlay (`background-color:rgba(200,200,200,.5)`). No bulk-action bar. |
| **Page Shells** | [`Html`](file:///d:/www/laf/src/Laf/UI/Page/Html.php) and [`GenericPage`](file:///d:/www/laf/src/Laf/UI/Page/GenericPage.php) / [`AdminPage`](file:///d:/www/laf/src/Laf/UI/Page/AdminPage.php). | Hardcoded `style='background-color:#EEEEEE'` in body defaults. Cards default to harsh `card border-dark shadow`. No built-in breadcrumb component. No KPI/metric stat cards. |
| **Navigation & Menu** | [`Html::setMenu(string $menu)`](file:///d:/www/laf/src/Laf/UI/Page/Html.php#L349) accepts only raw HTML strings. | **No native menu or navbar classes exist in `Laf\UI`**. Apps must write raw HTML strings or legacy templates. No sidebar, breadcrumbs, or active route highlighting. |
| **Containers** | [`Card`](file:///d:/www/laf/src/Laf/UI/Container/Card.php), [`Modal`](file:///d:/www/laf/src/Laf/UI/Container/Modal.php), [`TabContainer`](file:///d:/www/laf/src/Laf/UI/Container/TabContainer.php). | No slide-over panel / drawer (Offcanvas). Tabs lack pill/underline styles and counter badges. No fluent confirmation modal helper (`Modal::confirm()`). |
| **Theming & Dark Mode** | Manual class assignment; legacy meta tags (`X-UA-Compatible`). | No first-class Bootstrap 5.3+ color mode toggle (`data-bs-theme="dark|light|auto"`). No centralized theme configuration. |

---

## 3. Detailed Component Specifications

### 3.1 Forms (View Mode vs. Edit Mode)

#### A. View Mode (Detail Presentation)
* **Definition List / Key-Value Card Layout**:
  - Replace faux-input styling (`bg-light border border-secondary p-2`) with clean `<dl class="row mb-0"><dt class="col-sm-3 text-muted">...</dt><dd class="col-sm-9 fw-medium">...</dd></dl>` presentation.
  - Fix label suffix: remove leading space (change default `static::$labelSuffix` from `' :'` to `':'`).
* **Smart Value Formatters & Badges**:
  - **Booleans (`TypeBool`)**: Render as colored badges (`<span class="badge bg-success-subtle text-success">Active</span>`) instead of plain `"Yes" / "No"`.
  - **Foreign Keys**: Render as clickable links navigating to the related record's view page.
  - **Dates & Times**: Render formatted date with relative time tooltip (e.g., hover over `2026-11-04` shows `"2 days ago"`).
  - **Files / Images**: Render avatar thumbnails or file-type icons with download links.
  - **Emails / Phones / URLs**: Render active `mailto:`, `tel:`, or external links.
* **Copy-to-Clipboard**:
  - Optional one-click copy button next to UUIDs, IDs, emails, API keys, or hashes.
* **Inline Mode Toggle**:
  - Add an "Edit Section" button to switch the card or section into edit mode seamlessly.

#### B. Edit Mode (Input Controls & Interactions)
* **Floating Labels**:
  - Add opt-in `setFloatingLabel(true)` to `Text` using Bootstrap 5’s `.form-floating`.
* **Icon & Action Addons**:
  - Expand `prefixHtml` / `suffixHtml` with dedicated helpers: `setIcon('fa-user')`, `setPrefixIcon(...)`.
  - **Password Visibility Toggle**: Built-in eye icon toggle for `Input\Password`.
  - **Clearable Inputs**: Subtle '×' icon to quickly reset a field.
* **Sticky Action Bar / Form Footer**:
  - For long forms, provide an opt-in sticky footer (`sticky-bottom bg-body p-3 border-top shadow-sm`) for Submit / Cancel buttons so the user never has to scroll through long tab pages to save.
* **Unsaved Changes Guard (Dirty Tracking)**:
  - Lightweight Vanilla JS hook prompting the user if they try to leave with unsaved edits.
* **Rich Inputs**:
  - Modern Markdown / WYSIWYG editor integration for `TextArea`.
  - Drag-and-drop file upload with live client-side image preview for `Input\File`.

---

### 3.2 Tables & Grids

#### A. Static Server Tables (`Laf\UI\Table\Table`)
* **Empty State Component**:
  - When a table has 0 rows, render a clean empty state with an icon, message, and call-to-action button (e.g., *"No records found. [Add new]"*).
* **Column Alignment & Typography Helpers**:
  - Add fluent helpers on `Th` and `Td`:
    - `alignRight()` (for currency and numbers)
    - `alignCenter()` (for badges, dates, statuses)
    - `truncate(int $chars)` with a tooltip for long strings
* **Sticky Table Headers**:
  - Add `Table::setStickyHeader(true)` (`sticky-top`) so headers stay in view when scrolling.

#### B. AJAX Data Grid (`Laf\UI\Grid\PhpGrid\PhpGrid`)
* **Modernized Toolbar & Search**:
  - Move column filters out of the table's `<thead>` into an expandable filter bar or a unified search box with facet pills.
* **Row Actions Dropdown**:
  - Bundle multiple actions into a compact 3-dot dropdown menu (`<div class="dropdown">...</div>`) to save column width.
* **Bulk Selection & Batch Actions**:
  - Add row checkboxes with a floating bulk-action bar (e.g., *"3 selected — [Delete] [Export Selected] [Change Status]"*).
* **Skeleton Shimmer Loader**:
  - Replace the blocking dark overlay spinner (`background-color:rgba(200,200,200,.5)`) with an inline skeleton shimmer or subtle top-progress bar during AJAX operations.

---

### 3.3 Pages & Shell Layouts

#### A. Document Shell (`Laf\UI\Page\Html`)
* **Retire Legacy Defaults**:
  - Replace `style='background-color:#EEEEEE'` with Bootstrap 5 theme tokens (`bg-body-tertiary` or `data-bs-theme="light"`).
  - Remove obsolete `<meta http-equiv='X-UA-Compatible' content='IE=edge'>`.
* **Structured Shell Layouts**:
  - **Admin Sidebar Layout**: Collapsible vertical sidebar on the left, top navbar (user profile, search, dark mode toggle), breadcrumbs, content area, and footer.
  - **Top-Nav Layout**: Horizontal navbar for public or portal views.

#### B. Page Cards (`GenericPage` & `AdminPage`)
* **Soft Card Styling**:
  - Update default card classes from harsh `card border-dark shadow` / `card-header bg-light border-dark` to clean modern borders: `card border-0 shadow-sm rounded-3` and `card-header bg-transparent border-bottom`.
* **Breadcrumb Navigation**:
  - Add built-in support for breadcrumbs (e.g., `Home / Staff / Ada Lovelace / Edit`) at the top of every generated CRUD page.
* **Standard Page Header**:
  - Title & subtitle/caption.
  - Status badge (e.g., "Draft", "Published", "Archived").
  - Primary CTA button group (`[Export] [+ New Record]`).
* **KPI / Stat Cards (`StatCard`)**:
  - Lightweight metric card component for dashboard headers (`Total Records`, `Active Today`, `Revenue` with trend indicators `+12%`).

---

### 3.4 Containers & Micro-Interactions

* **Offcanvas / Slide-Over Panel (`Laf\UI\Container\Offcanvas`)**:
  - Right-side drawer allowing users to inspect or edit records without losing their place on a table or grid.
* **Enhanced `TabContainer`**:
  - Support tab variants: `nav-pills`, `nav-underline` (modern minimalist look).
  - Badge counters on tab labels (e.g., `Projects <span class="badge bg-secondary-subtle">4</span>`).
  - URL hash persistence (e.g., `#tab-details`), so page reloads stay on the active tab.
* **Modal Enhancements**:
  - `Modal::confirm($title, $message, $actionUrl)` for dangerous operations (e.g., deletes), replacing browser-native `window.confirm()`.

---

### 3.5 Native Navigation Suite (`Laf\UI\Navigation`)

Create dedicated navigation classes to replace raw HTML string passing in `Html::setMenu()`:

1. **`Navbar`**:
   - Brand logo and title.
   - Top-level links and dropdown menus.
   - Right-side utilities: Search input, notifications bell, user avatar menu, and dark mode switcher.
2. **`Sidebar`**:
   - Collapsible navigation tree (items, nested sub-items, section dividers).
   - Icon support (`fa`, `bi`, or SVG).
   - Automatic active state detection based on current module/query string.
   - Badge counters on menu items.
3. **`Breadcrumb`**:
   - Fluent builder:
     ```php
     $page->setBreadcrumb(Breadcrumb::make()
         ->add('Dashboard', '?module=home')
         ->add('Employees', '?module=employee')
         ->add('Ada Lovelace'));
     ```
4. **Role/Permission Filtering**:
   - Built-in hooks to conditionally show/hide navigation items based on the active user’s permissions.

---

### 3.6 Design System & Theming

* **Bootstrap 5.3+ Color Modes (Dark Mode)**:
  - First-class support for `data-bs-theme="dark"` / `"light"` / `"auto"`.
  - One-line theme switch toggle component in `Html`.
* **Centralized Theme Configuration (`Laf\UI\Theme`)**:
  - Central config for application-wide UI defaults:
    - Button styles (`btn-primary` vs custom styling)
    - Card elevation (`shadow-sm` vs `shadow-none border`)
    - Label position (stacked vs floating vs 2-column inline)
    - Icon library adapter (FontAwesome, Bootstrap Icons, or Tabler Icons)

---

## 4. Implementation Plan & Phases

```
Phase 1: Navigation & Shell Foundation
  ├── Create Laf\UI\Navigation\ (Navbar, Sidebar, Breadcrumb)
  ├── Modernize Html defaults (retire #EEEEEE, add dark mode tokens)
  └── Soften GenericPage / AdminPage default styling (border-0 shadow-sm)
Phase 2: Forms Overhaul
  ├── Redesign View Mode (Definition lists, badges, smart formatters)
  ├── Fix label suffix whitespace (' :' -> ':')
  ├── Add edit mode features (floating labels, password toggle, sticky action bar)
  └── Add dirty form tracking (unsaved changes guard)
Phase 3: Tables & Grids Enhancement
  ├── Add EmptyState component for Table and Page
  ├── Add cell alignment and badge formatters on Th / Td
  ├── Modernize PhpGrid toolbar & row action dropdowns (3-dot menu)
  └── Replace blocking gray overlay loader with skeleton / shimmer
Phase 4: Containers & Interactive Components
  ├── Add Offcanvas (slide-over drawer)
  ├── Enhance TabContainer (pills, underline, counter badges, URL hash sync)
  └── Add Modal::confirm() helper
Phase 5: Theming & Generator Integration
  ├── Centralize Laf\UI\Theme settings
  └── Update PageGenerator to emit breadcrumbs, soft cards, and modern view modes
```

---

## 5. Backwards Compatibility Guarantees

In accordance with [`AGENTS.md`](file:///d:/www/laf/AGENTS.md):
1. **Public API Integrity**: All existing methods (`Html::setMenu(string)`, `Form::drawViewMode()`, `Table::bootstrap()`, etc.) will continue to function without breaking changes.
2. **Client Applications (`asm`, `routerarena`)**:
   - `rot13` field naming conventions and element ID contracts (`{id}_container`, `{id}_label`, etc.) will remain intact.
   - Any new layouts or view presentations will be configurable or backwards-compatible with legacy styling options.
3. **Dual Database Engine Parity**: All query-backed UI components (`PhpGrid`, relations, autocompletes) will maintain strict parity across MySQL/MariaDB and PostgreSQL.
4. **Test & Static Analysis Rigor**: All additions must pass PHPUnit unit tests warning-free under `E_ALL` on PHP 8.5+ and PHPStan Level 5 analysis with 0 errors.

