# Assignement_App_LeadCapture_Form
LeadCapture_Form


# Lead Capture – Config-driven SwiftUI form

A small **design system** (local Swift Package) and a **lead capture form that renders itself from a config array**, built with Swift + SwiftUI, MVVM, and no third-party libraries.

---

## 1. Install & run

**Requirements:** Xcode 26 (or Xcode 16+), iOS 17+ simulator.

1. Open `Assignment_App.xcodeproj` in Xcode.
2. Wait for Xcode to resolve the local package `Packages/DesignSystem` (automatic, no network needed).
3. Select the **Assignment_App** scheme and a simulator:
   - Compact: **iPhone SE (3rd generation)** (or any iPhone)
   - Regular: any **iPad** (or an iPhone Pro Max in landscape)
4. Press **⌘R** to run. Press **⌘U** to run the app's unit tests (validator, ViewModel) and UI tests.
5. For the design-system tests (responsive layout), choose the **DesignSystem** scheme and press **⌘U**.

> No iPhone SE simulator? Xcode → Window → Devices and Simulators → **+** → iPhone SE (3rd generation).
> In the Simulator, use **I/O → Keyboard → Toggle Software Keyboard (⌘K)** to see keyboard avoidance.

Command line:

```bash
# App tests (validator + ViewModel)
xcodebuild -project Assignment_App.xcodeproj -scheme Assignment_App \
  -destination 'platform=iOS Simulator,name=iPhone 17e' test

# Design-system tests (layout), from the package folder
cd Packages/DesignSystem && xcodebuild -scheme DesignSystem \
  -destination 'platform=iOS Simulator,name=iPhone 17e' test
```

---

## 2. Folder layout

```
Assignment_App/
├── Assignment_App.xcodeproj
├── Assignment_App/                        ← App target (depends on DesignSystem)
│   ├── Assignment_AppApp.swift            ← @main, shows LeadFormScreen
│   ├── Assets.xcassets
│   └── Features/
│       └── Lead/                          ← Everything lead-specific lives here (MVVM)
│           ├── Models/
│           │   ├── FormFieldConfig.swift  ← Config model: name, type, label, validations, visibility
│           │   ├── LeadFormConfig.swift   ← THE config array (7 entries)
│           │   ├── FormValidator.swift    ← Validation rules (pure function)
│           │   └── LeadSubmission.swift   ← Submission summary model
│           ├── ViewModels/
│           │   └── LeadFormViewModel.swift ← MVVM ViewModel (@Observable)
│           └── Views/
│               ├── LeadFormScreen.swift   ← Screen (View): wires VM → DSForm
│               └── LeadSubmissionView.swift ← Shows submitted values
├── Assignment_AppTests/                   ← Validator + ViewModel tests (Swift Testing)
├── Assignment_AppUITests/                 ← End-to-end UI tests (XCUITest)
├── docs/Lead_Form_KT.pdf                  ← Knowledge-transfer guide with line references
└── Packages/
    └── DesignSystem/                      ← Local SPM package, no knowledge of "Lead"
        ├── Package.swift
        ├── Sources/DesignSystem/
        │   ├── Tokens/                    ← DSColor, DSSpacing (+DSRadius, DSBorder), DSTypography, DSLayout
        │   ├── Atoms/                     ← DSTextInput, DSTextArea, DSSelect, DSCheckbox, DSButton, DSControlChrome
        │   ├── Field/                     ← DSField (label + control + hint + error)
        │   └── Form/                      ← DSFormField (render model), DSFormLayout (row logic), DSForm
        └── Tests/DesignSystemTests/       ← Responsive layout tests
```

---

## 3. Where things live

| Concern | Location |
|---|---|
| **Design tokens** (color, spacing, typography, 2-column breakpoint) | `Packages/DesignSystem/Sources/DesignSystem/Tokens/` – breakpoint is `DSLayout.twoColumnBreakpoint` (600 pt) |
| **Atoms** (text input, select, checkbox, button, + textarea) | `Packages/DesignSystem/Sources/DesignSystem/Atoms/` |
| **Field component** (label, control, hint, error) | `Packages/DesignSystem/Sources/DesignSystem/Field/DSField.swift` |
| **Form** (takes config → one field per entry) | `Packages/DesignSystem/Sources/DesignSystem/Form/DSForm.swift` |
| **Form config** | `Assignment_App/Features/Lead/Models/LeadFormConfig.swift` |
| **Validation rules** | `Assignment_App/Features/Lead/Models/FormValidator.swift` |

### The config

Each entry has `name`, `type`, `label`, `validations` (plus optional placeholder, hint, options, width, keyboard and `visibleWhen`):

```swift
FormFieldConfig(
    name: "companyName", type: .text, label: "Company name",
    width: .half,
    validations: [.required()],
    visibleWhen: .equals(field: "leadType", value: LeadType.company)
)
```

Supported types: `text`, `email`, `select`, `textarea`, `checkbox`. `DSForm` maps each type to an atom in one `switch`.

**Adding a field = adding a config entry.** For example, append
`FormFieldConfig(name: "city", type: .text, label: "City", width: .half, validations: [.required()])`
to `LeadFormConfig.fields`. It is rendered, laid out, validated and included in the submission without touching the screen, the ViewModel or the validator. A unit test checks this (`addingAConfigEntryIsEnoughToValidateIt`).

### Validation

`FormValidator.validate(_ config:, values:) -> [String: String]` is a **pure function** of config and current values that returns errors keyed by field name.

- Rules are data (`ValidationRule`: `.required`, `.email`, `.exactDigits(n)`, `.maxLength(n)`) declared on each config entry. The validator is the only code that interprets them.
- Hidden fields are skipped, so *Company name is required only when visible* comes from its `visibleWhen` rule, with no special case.
- SwiftUI views contain no validation logic. `DSForm` just displays whatever `errors` it receives.

**When** validation runs (decided by the ViewModel):

| Event | Behavior |
|---|---|
| Field loses focus (blur) | Validate that field, show/clear its error under it |
| Select changed / checkbox toggled | Treated as a commit, so it validates like a blur |
| Typing in a field that already shows an error | Re-validates, so the error disappears as soon as it is fixed |
| Submit | Validate everything, show **every** current error and a summary banner, scroll to and focus the first invalid field, and **block** submission. If valid, show the submitted values |
| Lead type → Individual | Company name hides and its error is dropped |

---

## 4. MVVM

| Layer | File | Responsibility |
|---|---|---|
| **Model** | `Models/FormFieldConfig.swift`, `Models/LeadFormConfig.swift`, `Models/FormValidator.swift`, `Models/LeadSubmission.swift` | Field definitions, rules, pure validation, submission summary |
| **ViewModel** | `ViewModels/LeadFormViewModel.swift` | `@Observable` class holding `values`, displayed `errors`, `scrollTarget` and `submission`. Intents: `updateValue(_:for:)`, `fieldDidBlur(_:)`, `submit()`, `reset()`. Derives `visibleFields` from config + values |
| **View** | `Views/LeadFormScreen.swift`, `Views/LeadSubmissionView.swift` | Owns the VM with `@State`, passes state into `DSForm` and forwards callbacks. No business logic |

Data flow is one-way: `DSForm` → `onValueChange` / `onBlur` → ViewModel → `FormValidator` → new `values` / `errors` → `DSForm` re-renders.

The design system is stateless about business rules. `DSForm` only owns UI state (`@FocusState` for the focused field and the measured width).

---

## 5. Local Swift Package integration

- The package lives at `Packages/DesignSystem` with its own `Package.swift` (iOS 17+, library product `DesignSystem`).
- It is added to the Xcode project as a **local package reference** (`XCLocalSwiftPackageReference`, relative path `Packages/DesignSystem`). The `DesignSystem` product is linked to the app target. To check: Project → Package Dependencies, or the target's *Frameworks, Libraries, and Embedded Content*.
- App files `import DesignSystem`. Dependencies go **one way only**: the package never imports app code, so it can't reference the lead feature.
- The package has its own test target (`DesignSystemTests`), run from the **DesignSystem** scheme (⌘U).
- Everything public is prefixed `DS` (`DSForm`, `DSField`, `DSColor`, …).

---

## 6. Responsiveness: which files own which layout

| Layout | Owner |
|---|---|
| Breakpoint value | `Tokens/DSLayout.swift` → `twoColumnBreakpoint = 600`, `maxContentWidth = 840` |
| 1 vs 2 columns, row grouping | `Form/DSFormLayout.swift` (pure, unit-tested) |
| Measuring width and rendering rows | `Form/DSForm.swift` (`onGeometryChange` → `DSFormLayout.columns`) |
| Field width per entry (`.half` / `.full`) | `Features/Lead/Models/LeadFormConfig.swift` |
| Pinned submit button | `Features/Lead/Views/LeadFormScreen.swift` (`safeAreaInset(edge: .bottom)`) |

**Compact (iPhone, including iPhone SE):** content width is below 600 pt, so the form uses one column and every input is full width. The form sits in a `ScrollView` inside the safe area. When a field gains focus, `DSForm` scrolls it to the center (`ScrollViewReader`), and scrolls again on `keyboardDidShowNotification` once the keyboard has finished opening, so it stays above the keyboard and the Submit bar on a short screen like the iPhone SE. Return / **Next** moves to the next text field, **Done** dismisses the keyboard, and a drag dismisses it interactively. The submit bar is a bottom safe-area inset, so it sits above the home indicator, rides above the keyboard, and stays reachable.

**Regular (iPad, wide window, or landscape Pro Max):** two columns. Full name and Email are both `.half`, so they share a row. Lead type pairs with Company name (or with Phone when Company name is hidden). Notes and Consent are `.full`, so they span the row. Content is capped at 840 pt and centered. Labels, hints and errors use `fixedSize(horizontal: false, vertical: true)` so they wrap instead of clipping. All fonts are Dynamic Type styles.

---

## 7. Tests

- `Assignment_AppTests/FormValidatorTests.swift`: required, email, 10-digit phone, 200-char notes, conditional Company name, and "adding a config entry is enough".
- `Assignment_AppTests/LeadFormViewModelTests.swift`: blur vs. typing, blocked submit with all errors, show/hide of Company name, the submission summary, reset.
- `Assignment_AppUITests/LeadFormUITests.swift`: drives the real app. An empty submit is blocked with every error, Company name follows Lead type, and a valid submit shows the values.
- `Packages/DesignSystem/Tests/DesignSystemTests/DSFormLayoutTests.swift`: breakpoint and row grouping.

## Out of scope

Backend/API, auth, persistence, third-party UI or form libraries.
