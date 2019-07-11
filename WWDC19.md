Some key points for sessions in WWDC 2019.

## App Store and Distribution

## Developer Tools

## Frameworks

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