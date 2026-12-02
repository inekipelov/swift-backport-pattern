# Backport

`Backport` provides a Swift namespace for compatibility APIs defined in your app
or library.

The design is inspired by [Dave DeLong’s write-up on backwards
compatibility](https://davedelong.com/blog/2021/10/09/simplifying-backwards-compatibility-in-swift/).

<p align="center">
  <a href="https://swift.org"><img src="https://img.shields.io/badge/Swift-5.0+-F05138?logo=swift&logoColor=white" alt="Swift 5.0+"></a>
  <a href="https://developer.apple.com/ios/"><img src="https://img.shields.io/badge/iOS-9.0+-CAFC63?logo=apple" alt="iOS 9.0+"></a>
  <a href="https://developer.apple.com/macos/"><img src="https://img.shields.io/badge/macOS-10.13+-CAFC63?logo=apple" alt="macOS 10.13+"></a>
  <a href="https://developer.apple.com/tvos/"><img src="https://img.shields.io/badge/tvOS-9.0+-CAFC63?logo=apple" alt="tvOS 9.0+"></a>
  <a href="https://developer.apple.com/watchos/"><img src="https://img.shields.io/badge/watchOS-2.0+-CAFC63?logo=apple" alt="watchOS 2.0+"></a>
  <a href="https://developer.apple.com/visionos/"><img src="https://img.shields.io/badge/visionOS-1.0+-CAFC63?logo=apple" alt="visionOS 1.0+"></a>
</p>

## Usage

Define concrete compatibility APIs in the consumer module. This iOS example
keeps one call site for SwiftUI's [`View.badge(_:)`](https://developer.apple.com/documentation/swiftui/view/badge(_:)-8adyq)
while supporting iOS 13–14. On those versions the tab omits the badge, so use
this fallback only for supplementary information.

```swift
import SwiftUI
import Backport

extension Backport where Content: View {
    @ViewBuilder
    func badge(_ count: Int) -> some View {
        if #available(iOS 15.0, *) {
            content.badge(count)
        } else {
            content
        }
    }
}

struct InboxTabs: View {
    let unreadCount: Int

    var body: some View {
        TabView {
            Text("Inbox")
                .tabItem {
                    Image(systemName: "tray")
                    Text("Inbox")
                }
                .backport.badge(unreadCount)
        }
    }
}
```

## Installation

Add the package to your `Package.swift` dependencies:

```swift
.package(url: "https://github.com/inekipelov/swift-backport-pattern.git", from: "0.3.1")
```

Then add the library to your target dependencies:

```swift
.product(name: "Backport", package: "swift-backport-pattern")
```

In Xcode, use **File → Add Package Dependencies**, enter the repository URL,
choose **Up to Next Major Version** starting at `0.3.1`, and add `Backport` to
the consuming target.

### AI Agent Skill

Ask your agent to install the [SwiftUI backport adoption skill](.agents/skills/swiftui-backport-adoption/SKILL.md)
from the same release tag your project resolves.

## Documentation

- [Backport Adoption Guide](docs/BACKPORT_ADOPTION_GUIDE.md)
- [SwiftUI Category Examples](.agents/skills/swiftui-backport-adoption/references/category-examples.md)
- [AI Agent Adoption](docs/AI_AGENT_ADOPTION.md)
- [Contributing](CONTRIBUTING.md)
- [Documentation Map](docs/README.md)
