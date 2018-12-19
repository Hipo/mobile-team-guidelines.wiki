Some key points for sessions in WWDC 2018.

## App Store and Distribution

### 704 Best Practices and What's New with In-App Purchases
- iOS 11.2 & macOS 10.13.2
- **Introductory Pricing**, a one-time use discount for new subscribers in the App Store. The discount period is adjustable.
- 3 different payment modes for the introductory pricing are available.
  - _.payAsYouGo_: A normal subscription where the user pays once per renewal period.
  - _.payUpFront_: Pays just one time and receives the entire introductory duration.
  - _.freeTrial_: Pays nothing and receives the entire introductory duration.
- The introductory pricing eligibility is based on the subscription group not the subscription itself. Subscription groups are meant to offer the same features or content just a different at renewal periods and price points.
- Naming convention for the product **14-day trial**. 
- Clearly inform customers
  - Duration of trial
  - Cost to unlock full functionality
  - Features or content lost when trial ends
- **SKStoreReviewController**, a quick and easy prompt for the user to select a star rating or type in a review within an application. iOS 10.3. macOS supported.
- Limit the number of times that this prompt can appear per app, per device and per year. But no rate limiting by apple, developers should add their own.
- if users choose never to see these rating prompt they can just go into App Store settings and disable them altogether.
- **Sandbox testing** for purchases during development.
- Subscription Timing in sandbox environment:
  - 1 week -> 3 mins
  - 1 months -> 5 mins
  - 2 months -> 10 mins
  - 3 months -> 15 mins
  - 6 months -> 30 mins
  - 1 year -> 1 hour
- Sandbox account in settings app.
- Best practices for processing transactions

[Watch full episode](https://developer.apple.com/videos/play/wwdc2018/704/)

### 224 Core Data Best Practices

+ `NSPersistantContainer` is useful to get rid of traditional core data setup boilerplate.

+ If `.xcdatamodeld` is moved into a framework, a new `NSPersistantContainer` subclass that is created in the framework can access to `.xcdatamodeld` file. Also, `defaultDirectoryURL()` method of the subclass can be used to specify the location.

+ `QueryGenerations` is used to isolate `ManagedObjectContext` to avoid unexpected changes.

+ `Persistant History Tracking` is used to filter the changes that effects UI. We can prevent UI from updating if the changes don't affect UI.

+ `NSBatchUpdateRequest`, `NSBatchDeleteRequest` can be useful. They have better performance.
 
[Watch full episode](https://developer.apple.com/videos/play/wwdc2018/224/)

## Developer Tools
## Frameworks
## Graphics and Games
## Media