Some key points for sessions in WWDC 2018.

## App Store and Distribution

### 704 Best Practices and What's New with In-App Purchases
- iOS 11.2 & macOS 10.13.2
- Introductory Pricing, a one-time use discount for new subscribers in the App Store. The discount period is adjustable.
- 3 different payment modes for the introductory pricing are available.
  - **.payAsYouGo:** A normal subscription where the user pays once per renewal period.
  - **.payUpFront:** Pays just one time and receives the entire introductory duration.
  - **.freeTrial:** Pays nothing and receives the entire introductory duration.
- The introductory pricing eligibility is based on the subscription group not the subscription itself. Subscription groups are meant to offer the same features or content just a different at renewal periods and price points.
- Naming convention for the product **14-day trial**. 
- Clearly inform customers
  - Duration of trial
  - Cost to unlock full functionality
  - Features or content lost when trial ends
- SKStoreReviewController, a quick and easy prompt for the user to select a star rating or type in a review within an application. iOS 10.3. macOS supported.
- Limit the number of times that this prompt can appear per app, per device and per year. But no rate limiting by apple, developers should add their own.
- if users choose never to see these rating prompt they can just go into App Store settings and disable them altogether.


[Watch full episode](https://developer.apple.com/videos/play/wwdc2018/704/) 

## Developer Tools
## Frameworks
## Graphics and Games
## Media