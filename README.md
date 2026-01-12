# SwiftyDropdown

`SwiftyDropdown` is a customizable iOS dropdown component built with **UIKit**, **SnapKit**, and **PanModal**.  
It displays selectable items in a bottom sheet and supports loading states, RTL layouts, icons, and full UI configuration.

---

## ✨ Features

- UIKit-based dropdown view
- PanModal bottom sheet for item selection
- Loading state support (async data source)
- Fully configurable UI (fonts, colors, borders, icons)
- Optional title label
- Optional leading icon
- Delegate & DataSource pattern
- RTL / LTR layout support
- SnapKit-based Auto Layout

---

## 📦 Requirements

- iOS 11.0+
- Swift 5+
- Dependencies:
  - SnapKit
  - PanModal

---

## 📲 Installation

### Swift Package Manager
Add the package containing `SwiftyDropdown` to your project dependencies.

### CocoaPods
```ruby
pod 'SnapKit'
pod 'PanModal'
```

---

## 🚀 Usage

### Import
```swift
import SwiftyDropdown
```

---

### Create a Dropdown

```swift
let dropdown = SwiftyDorpdown(
    title: "Country",
    placeholder: "Select country",
    configuration: DropdownConfiguration.default,
    iconValue: "flag_placeholder"
)
```

---

### Set Delegate & DataSource

```swift
dropdown.delegate = self
dropdown.dataSource = self
```

---

### Implement DataSource

```swift
extension ViewController: DropdownDataSource {
    func items(_ dropdown: SwiftyDorpdown) -> [DropdownItem]? {
        return [
            DropdownItem(title: "USA", icon: "usa"),
            DropdownItem(title: "Germany", icon: "germany")
        ]
    }
}
```

Returning `nil` will trigger the loading state automatically.

---

### Implement Delegate (Optional)

```swift
extension ViewController: DropdownViewDelegate {
    func dropdownDidSelectItem(_ dropdown: SwiftyDorpdown, item: DropdownItem?) {
        print(item?.title ?? "")
    }

    func dropdownViewDidTap(_ dropdown: SwiftyDorpdown) {
        print("Dropdown tapped")
    }
}
```

---

## 🔄 Reload Data (Async)

```swift
dropdown.reloadData()
```

---

## ⚙️ Configuration

Controlled by `DropdownConfiguration`.

- titleFont
- valueFont
- titleColor
- borderColor
- borderWidth
- cornerRadius
- icon
- loadingIndicatorStyle
- isRTL

---

## 🧩 DropdownItem

```swift
DropdownItem(
    title: String,
    icon: String?
)
```

---

## 🌀 Loading State

Triggered when:
```swift
items(_:) -> nil
```

---

## 📄 License

MIT License  
© 2020 MohammadReza Khatibi