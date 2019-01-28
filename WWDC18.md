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
- Naming convention for the product _14-day trial_. 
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
- **Best practices for processing transactions**
  - Adding a transaction observer as early as possible: because; (preferably `application(_:didFinishLaunchingWithOptions:)`)
    - Interrupted buy (leaves app, needs to edit the billing info, crashes)
    - Subscription renewals
    - Promoted in-app purchases
    - In-app purchase promo codes
  - Finishing transactions
    - _.purchasing_: Wait for transaction state to change by observing the payment queue.
    - _.purchased_: Deliver the content to the user, then call `finishTransaction`.
    - _.failed_: Inspect error and handle as needed, then call `finishTransaction`.
    - _.restored_: Deliver the content to the user, then call `finishTransaction`.
    - _.deferred_: Keep observing the payment queue. ('Ask to Buy' feature)
      - Approved -> _.purchased_
      - Declined -> _.failed_
      - Not answered for 24 hours -> Silent Fail
  - Before finishing any transaction, make sure
    - Finish downloading hosted content first. (Downloads will cancel and become unavailable.)
    - Verify the receipt. (Consumables will not appear after finished.)

[Watch full episode](https://developer.apple.com/videos/play/wwdc2018/704/)

### 705 Engineering Subscriptions
- Device and Server Architecture
  - Receive transaction: StoreKit
    - Use SKPaymentTransactionObserver for transaction events.
    - Receipt of user is stored on the device.
  - Verify transaction
    - On Device Receipt Validation
    - Server-to-Server Receipt Validation: Device sends receipt to server. Server verifies from app store.
  - Update subscription status
    - Receipt has expires date to check if it is still valid.
    - Original transaction id can be used to handle renewable subscriptions.
    - Status Polling: Save latest version of receipt on server, unlock new subscriptions without waiting app.
    - Server to Server Notification
- In App Experience
  - Offer in app purchase before account creation
  - Use introductory pricing techniques to attract customers
  - Upgrade/Downgrade subscription options for users. (Handled by StoreKit)
- Reducing Subscriber Churn
- Analytics and Reporting
  - App Store Connect statistics are improved. - user retention, behaviors, comparison options.

[Watch full episode](https://developer.apple.com/videos/play/wwdc2018/705/)

## Developer Tools

### 224 Core Data Best Practices

+ `NSPersistantContainer` is useful to get rid of traditional core data setup boilerplate.

+ If `.xcdatamodeld` is moved into a framework, a new `NSPersistantContainer` subclass that is created in the framework can access to `.xcdatamodeld` file. Also, `defaultDirectoryURL()` method of the subclass can be used to specify the location.

+ `QueryGenerations` is used to isolate `ManagedObjectContext` to avoid unexpected changes.

+ `Persistant History Tracking` is used to filter the changes that effects UI. We can prevent UI from updating if the changes don't affect UI.

+ `NSBatchUpdateRequest`, `NSBatchDeleteRequest` can be useful. They have better performance.
 
[Watch full episode](https://developer.apple.com/videos/play/wwdc2018/224/)

### 417 Testing Tips & Tricks
**Testing Network Requests**
- Pyramid of Test: Unit Tests → Integration Test → End to End System Tests (from bottom to top)

- App: Prepare URL Request - Create URLSession Task - Parse Response - Update View
    - Separate URL Request from controllers as make request - parse response to write unit tests easily.
    - URL Protocol Subclasses. MockProtocol for mock responses.
If test fails, it is hard to find source of the problem for end to end tests. To handle that, Use mock server instead of real server. Provides reliable ui tests.

- Decompose code for testability
- URLProtocol as a mocking tool
- Tiered testing strategy

**Working with Notifications**

- Foundation level notifications - NSNotification
- May have side effects on app to test Notifications:
  - Observe
    - Create separate Notification Center
    - Pass to init and store in a new property
    - Replace all uses of default notification center with the new property.
  - Add 
    - Use a separate Notification Center again
    - Use XCTNSNotificationCenterExpectation to test

**Mocking with Protocols**

Classes are interact and depend on each other. Some classes may not be created directly. It is hard to test through classes. So mocking with subclasses is risky, protocols should be used.

- Define a protocol representing the external interface
- Define extension on the external class confirming to protocol
- Replace usage of external class with the protocol
- Set the external reference via initializer or a property, using the protocol type

Mocking Delegates with Protocols

- Define delegate protocol with interfaces your code implements
- Replace subject type with mock protocol defined earlier
- In mock protocol, rename delegate property
- In extension on original type, implement mock delegate property and convert

**Test Execution Speed**

Important for productivity. Delay is not necessary with sufficient mocking. Majority of test should be direct.

- Identify delay technique (e.g Timer, Dispatch Queue)
- Mock this mechanism during tests
- Invoke delayed action immediately

Use environment vairables or launch arguments.


[Watch full episode](https://developer.apple.com/videos/play/wwdc2018/417/) 

## Frameworks

### 225 A Tour of UICollectionView 
**Collection View Concepts**
  - Layout: Where Content Goes
    - Super power of Collection View. Distinct to collection view.
    - A separate abstraction
    - Layout is immutable. Should use invalidation.
        - UICollectionViewFlowLayout
            - Subclass of UICollectionViewLayout
            - Extends UICollectionViewDelegate
            - Line Based Layout
  - Data Source: What content is, counts
  - Delegate: It is optional. Extends UIScrollViewDelegate. View appearance events. Highlighting, selection.

**Creation Custom Layout**
  - Collection View Content Size → Scrolling content size
  - Layout attributes for elements → Query by geometry
  - Layout attributes for item → Query by index path
  - Prepare: Called for every invalidate layout. Caches collection view layout attributes. Computes collection view content size
  - Should invalidate layout change: Called for every bounds change → Size, origin. Called during scrolling

**Updates and Animationsp**
  - Perform batch updates with animation: Animate updates together
    - While updating data source:
        - Decompose move into delete and insert updates
        - Combine all delete and insert updates
        - Process delete updates first, in descending index path order
        - Process insert updates last, in ascending index path order
  - Reload data
      - No updates required
      - Resync data source to collection view

[Watch full episode](https://developer.apple.com/videos/play/wwdc2018/225/)

### 412 Advanced Debugging with Xcode and LLDB

+ Program states can be modified with LLDB expressions; `expression variable_name = value`
+ Auto-continuing breakpoints can be used to inject code live
+ `breakpoint set --one-shot true` command creates a dependent breakpoint
+ `po $arg1`($arg2)... can be used to print function arguments in assembly code.
+ Specific lines of code can be skipped by dragging instruction point or `thread jump --by 1`.
+ Watchpoints are usable, pause when variables are modified. 
+ LLDB can be extended, can add custom methods using scripts. (a pyhton script is used in demo). 
 
[Watch full episode](https://developer.apple.com/videos/play/wwdc2018/412/)

### 403 What's New in Testing

+ Code coverage can be enabled / disabled for spefic targets from `edit scheme` > `test` > `code coverage` menu
+ xccovreport, xccovarchive useful commands for testing in terminal.
+ Option to include new tests automatically in `edit scheme` > `test` > 'Options...`
+ Option to make sure tests are indipendent `Randomize execution order` in `edit scheme` > `test` > 'Options...`
+ Parallel Distributed testing, executes unit, ui tests in parallel on as single destination, faster.
+ Parallel Distributed testing seperates tests by classes.
+ Original simulator is not used during Parallel Distributed testing.
+ No Parallel Distributed testing support for macOS UI tests
+ Tip; splitting long running classes into two classes can decrease testing time. 
+ Parallel Distributed testing should be disabled for performance tests.
+ Parallelization may not be a good idea for some tests. 
 
[Watch full episode](https://developer.apple.com/videos/play/wwdc2018/403/)

## Graphics and Games
## Media