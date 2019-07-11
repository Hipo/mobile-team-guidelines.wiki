Some key points for sessions in WWDC 2019.

## App Store and Distribution

## Developer Tools

## Frameworks

### 214 Implementing Dark Mode on iOS

+ There are system colors that supports dark mode.
    systemBackground,
    secondarySystemBackground, 
    tertiarySystemBackground
    Title
    Subtitle
    Placeholder
    Disabled

+ Four level of text colors; 
    Primary
    Secondary
    Tertiary
    Quaternary

+ Color assets catalog makes things easier for supporting dark mode.
    It is enough to add different colors for different modes dark, light, etc... 
    Then this colors changes automatically when mode is changed.
+ Also we can specify different images for different modes from `Image Assets Catalog` from `Appearances` drop down.

+ Custom dynamic colors are also possible using `UITraitCollection`.

+ Layout is the best time to use traits;
    UIViewController.viewWillLayoutSubviews()
    UIView.layoutSubviews()
    UIViewController.viewDidLayoutSubviews()

+ `overrideUserInterfaceStlye` is suitable to use if we need take control of color changes from system.

+ Added new Status Bar style; .darkContent
+ Added new UIActivityIndicatorView styles; .medium, .large
+ Attributed strings must have a dynamic color set to .foregroundColor attribute to support dark mode.

[Watch full episode](https://developer.apple.com/videos/play/wwdc2019/214/)

### 220 Advances in UI Data Sources

+ Data source and the UI state must always agree.
+ Current approach is error prone. There is no centralized logic.

#### Diffable Data Source
+ No more use of `performBatchUpdates()`. (Crashing, complexity)
+ New method apply() (Simple, automatic diffing)

#### Snapshots
+ Single thruth for UI state
+ Unique ids for sections/items. No more IndexPaths.

#### Tips
+`apply()` is safe to call from a background queue. 
    But always call exclusively from main or background queue. 
    Otherwise frame work will assert.

[Watch full episode](https://developer.apple.com/videos/play/wwdc2019/220/)