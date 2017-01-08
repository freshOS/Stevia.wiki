# Layout

## Sizing

Width
```swift
view.width(100)
```

Height
```swift
view.height(100)
```

Size
```swift
view.size(100)
```

Constraining multiple views
```swift
equalSizes(image1, image2, image2)
equalWidths(field1, field2, field3, field4)
equalHeights(button1, button2)
```

Constraining a view to stay squared
```swift
view.heightEqualsWidth()
```

## Centering

Horizontally
```swift
imageView.centerHorizontally()
imageView.centerHorizontally(20) //offset
```

Vertically
```swift
imageView.centerVertically()
imageView.centerVertically(20) //offset
```

On both axis
```swift
imageView.centerInContainer()
```

## Filling

Horizontally
```swift
view.fillHorizontally()
view.fillHorizontally(m: 20) // padding
```

Vertically
```swift
view.fillVertically()
view.fillVertically(m: 20) // padding
```

All container
```swift
view.fillContainer()
view.fillContainer(20) // Padding
```

## Aligning

Horizontally
```swift
alignHorizontally(avatar,name,followButton)
```

Vertically
```swift
alignVertically(title,subtitle,text)
```

Align the center of one view with another one :
```swift
alignCenter(view1, with: view2)
```


In the example above of a follow Cell, here is how the layout code would look like :
```swift
|-avatar-15-name-20-followButton-|
alignHorizontally(avatar,name,followButton)
```
But `|-avatar-15-name-20-followButton-|` actually **returns the array of views!!!** so we can write it in one **single** statement :

```swift
alignHorizontally(|-avatar-15-name-20-followButton-|)
```
🎉🎉🎉

## Following Another View

The typical example of this is when we want to have a button on top of an image.
```swift
button.followEdges(imageView)
```

## Horizontal layout
This is intended to look like **Apple's visual format**, so you should be very familiar with the syntax.  
Stevia only removes the `[]` and the String.

Stick a label to the left of the screen
```swift
|label
```

With the default margin (8)
```swift
|-label
```

With a custom margin
```swift
|-42-label
```

Just to be very clear we want to **emphasize** that this is **pure syntactic sugar**.  
This equivalent of the following using the chainable api :

```swift
label.left(42)
```
Which in turn will create **Native Autolayout constraints** :
```swift
label.superview?.addConstraint(
  NSLayoutConstraint(
    item: label,
    attribute:.Left,
    relatedBy: .Equal,
    toItem: label.superview!,
    attribute:.Left,
    multiplier: 1,
    constant: 42
  )
)
```

Combine all at once.

```swift
|-avatar-15-name-20-followButton-|
```

## Vertical layout

```swift
avatar.top(50)
```
==
```swift
layout(
    50,
    avatar
  )
```

While using `layout` for a single element might seem a bit overkill, it really **shines** when **combined with horizontal layout.**  
Then we have the full **layout in one place** (hence the name).

```swift
layout(
    50,
    |-15-avatar.size(60)
  )
```
*The avatar is 50px from the top with a left margin of 15px and a size of 60px*

Another great example is the login view, representable in **one** single statement !

```swift
layout(
    100,
    |-email-| ~ 80,
    8,
    |-password-| ~ 80,
    "",
    |login| ~ 80,
    0
)
```

In case you wonder `~` operator == `.height(x)`, it's just more readable in a layout statement that way.

##### Chainable Api

The avatar example above could've been written that way using the chainable api :
```swift
avatar.top(50).left(15).size(50)
```

Using `layout` is just clearer in most of the cases but it's yours to choose which way you prefer :)


## Flexible margins

Flexible margins can be used exactly like regular margins:

### With chainable Api

```swift
view.top(<=5)
view.left(>=20)
view.bottom(<=10)
view.right(<=15)
view.width(>=45)
view.height(<=100)
```

### In layout calls

```swift
layout(
    5,
    |-label-(>=5)-|,
    >=20,
    separator ~ (>=10),
    0
)
```

## Priorities

There is no special Stevia api for priorities.
In order to set them, you need to use the good'ol standard api :)
By default, Stevia constraints are created with a priority of 751.

```swift
let c = NSLayoutConstraint(item: v, attribute: .Top, relatedBy: .Equal, toItem: v, attribute: .Top, multiplier: 1, constant: 0)
c.priority = 1000 // Make a constraint `required`
addConstraint(c)
```
