```swift
button.addTarget(self, action: "follow", forControlEvents: .TouchUpInside)
```

Becomes:

```swift
button.tap(follow)
```

This is **shorter** and **less error-prone** since `follow` is is not referenced by a string value anymore \o/
