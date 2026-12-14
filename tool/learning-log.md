# Tool Learning Log

## Tool: **Math.js**

## Project: **money tracker**

---

### 10/25/26:

* Today I explored **Math.js**, a JavaScript library for doing math. A library is a set of tools someone has made for programmers to use. Unlike JavaScript’s built-in Math object, Math.js must be added to a project before I can use it.

* The video explained that I need to include the Math.js library with a link, then use math. followed by the method I want. The example page you shared loads it with this script tag:

```html
<script src="https://unpkg.com/mathjs/lib/browser/math.js"></script>
```

* After loading the library, I can use Math.js methods. I tried changing the example numbers:

```js
print(math.round(math.e, 3)); // 2.718
print(math.log(1000, 10));    // 3
print(math.sqrt(64));         // 8
```

* `math.round(math.e, 3)` rounds the value of `e` to three decimal places. `math.log(1000, 10)` finds the base-10 logarithm of 1000, which is 3. `math.sqrt(64)` finds the square root of 64, which is 8.

* I also tried Math.js’s expression parser. It lets me write a math expression as text inside `math.evaluate()`:

```js
console.log(math.evaluate("3 * (10 + 2)")); // 36
console.log(math.evaluate("48 / 6"));       // 8
```

* I changed the numbers to see how the answers changed. In the first expression, Math.js adds 10 and 2 first, then multiplies the result by 3. That gives 36. The second expression divides 48 by 6, giving 8.

* Math.js can also work with more than regular numbers. The examples on its website show it can calculate with units, complex numbers, fractions, arrays, and matrices. For example, it can convert centimeters to inches or find the determinant of a matrix.

* I learned that I need to load the Math.js library before using its methods. If the library is not loaded, the browser will not know what math means. I want to keep trying different numbers and expressions to see what Math.js can calculate.

* **Links I used today:**
  * [Math.js](https://mathjs.org/)
  * [Math.js video](https://www.youtube.com/watch?v=PFiXsJKfP_4)


### 11/9/26
* I experimented with Math.js by making my own small examples instead of only reading its documentation. I tried expression evaluation, variables, functions, units, matrices, and BigNumbers. I also changed the values in the examples to see what would happen. I learned that Math.js can do more than regular JavaScript math it can work with math expressions written as text, keep variables in a parser, and calculate with different kinds of numbers.The parser was useful because I could create variables once and use them in later calculations. I also changed the input to my area function to test that it worked with different dimensions. The unit example showed that Math.js understands measurements, not just plain numbers. The BigNumber test was interesting because normal JavaScript numbers gave a tiny rounding error, while Math.js returned 0.3. So overall, I learned that the library can handle many types of math in a short amount of code, and that changing the examples helped me understand how its features work. 
* I have the code on math.js2.md

### november 23 2026
* So I finally started to tinker with my other tool **Firebase**, and it’s a collection of tools from Google that helps people build and run apps. Instead of creating every feature from scratch, developers can use Firebase for things like signing users in, saving app data, protecting requests, and monitoring app performance.

* I read the Firebase developer documentation and watched a video about using Firebase with Android apps and Google AI Studio. The video showed how Firebase can help an Android app use Gemini AI without putting a private API key directly inside the app.

* The video explained **Firebase AI Logic**. It lets an app send requests to Gemini using Firebase’s tools. This is safer than putting a Gemini API key in the app, because people might be able to find a key stored in an app that they download.

* It also explained **Firebase App Check**. App Check helps check that requests are coming from a real, trusted version of the app not from someone pretending to be the app. During development, Google AI Studio can help set up a debug token automatically. For a published app, the video said the setup can use reCAPTCHA Enterprise to help verify the app.

* The example app in the video used **Firebase Authentication** so a user could sign in with Google. It also used Firebase AI Logic to send a photo and request to Gemini, which then generated an image of the person wearing a Halloween costume.

* Here is a small example of Firebase code that initializes Firebase in an Android app:

```kotlin
val app = Firebase.initializeApp(context)
```

`Firebase.initializeApp(context)` starts Firebase and connects the app to its Firebase project. The `context` tells Android which app is being initialized.

* The video also mentioned **Cloud Firestore**, Firebase’s database for saving and syncing app information, and **Firebase Authentication**, which helps apps manage user sign-ins.

* I learned that Firebase is not just one tool. It is a group of services that can help with different parts of an app, such as data, sign in, security, and AI. I want to keep exploring its documentation and try a Firebase feature in a small app.

* **Links I used today:**
  * [Firebase documentation](https://firebase.google.com/)
  * [Firebase Android AI and App Check video](https://www.youtube.com/watch?v=ms3vRyTM8w0)

  ### November 30, 2026

* This week, I spent more time exploring **Firebase** for my freedome project idea, **Money Helper**. I created a Firebase project called `money-helper` and reached its main page. Last week, I only tried Firebase a little. This week, I started setting up a project and learning what Firebase might help me build.

* **Money Helper** (freedomproject) is an app idea for people who find it hard to manage their money and sometimes spend more than they planned. Users could record transactions and choose a minimum balance they want to keep. The app would warn them when their balance gets close to that amount or falls below it. I shared this idea with Gemini in Firebase to ask which Firebase tools might be useful when I start coding. IT WAS SUPER SUPER HELPFUL.

* Gemini suggested **Firebase Authentication** for signing users in, so each person’s financial information can be kept private. It also mentioned **Cloud Firestore** and **Firebase SQL Connect** for storing information such as transactions and savings limits. These are possible tools to explore later for sure.

* I asked how the app might send warnings right away. Gemini explained that **Firebase Cloud Messaging (FCM)** can send push notifications. The app would need to check a transaction against the user’s chosen limit, then send a warning if the balance was getting too low. Gemini said that automatic backend checks with **Cloud Functions** require the pay-as-you-go Blaze plan. I should check the current Firebase plan details before choosing how to build this.

* Gemini showed this example of a message a backend could send:

```js
const message = {
  notification: {
    title: "Budget Warning!",
    body: "You are approaching or have gone under your savings limit!"
  },
  token: userDeviceToken,
  android: { priority: "high" },
  apns: { headers: { "apns-priority": "10" } }
};

admin.messaging().send(message)
  .then((response) => {
    console.log("Successfully sent warning:", response);
  })
  .catch((error) => {
    console.error("Error sending warning:", error);
  });
```

* In this code, `message` holds the notification’s title and text. `userDeviceToken` tells Firebase which device should receive it. The Android and Apple settings help set the message’s delivery priority. `admin.messaging().send(message)` sends it. `.then()` runs if sending works, and `.catch()` runs if there is an error. I shopuld tryit nextweek.

* Gemini also explained some setup needed for Android and iOS. Android may need permission before showing notifications. For iOS, the developer needs to connect Apple’s push-notification service to Firebase and turn on notification options in Xcode. The app also needs to ask the user for permission and get a device token.

* The example Gemini gave for getting a device token was:

```dart
await Firebase.initializeApp();
String? token = await FirebaseMessaging.instance.getToken();
```

* `Firebase.initializeApp()` starts Firebase in the app. `FirebaseMessaging.instance.getToken()` asks Firebase for a unique token for that device. The app can save the token so the backend knows where to send a warning. This example uses **Dart**, a programming language often used with Flutter.

* I learned that Firebase can help with different parts of an app, but setting up a project is not the same as building the app. I have not coded the transaction tracker, balance limit, or notifications yet. I created the Firebase project to get familiar with the tools before I start coding the full project. SO i will use everything that Gemini gave me later.

* My goal over these first two weeks was to get more comfortable with Firebase. Next week, I want to tinker with it much more and begin fully coding. Before then I want to try a small feature, such as saving a test transaction, and learn how the app could compare a balance with a chosen limit.

* **Links I used today:**
  * [My Firebase project](https://console.firebase.google.com/project/money-helper-6732f/overview)
  * [Firebase documentation](https://firebase.google.com/)


### 12/7/26
### December 7, 2026

* Today, I tried writing some Flutter code for my Money Helper idea. I wanted to see how I could save a test expense and check whether a person’s balance was getting too low.

* First, I added Firebase and Cloud Firestore to my Flutter project. I also set up Firebase so the app could connect to my Firebase project. Firebase’s setup guide says to use FlutterFire to connect a Flutter app to Firebase.

* The code I tried lets me enter an expense amount. It starts with a pretend balance of $100 and a minimum balance of $80. When I tap **Save test expense**, it subtracts the expense from the balance and saves the amount and new balance in Firestore.

* For example, if I enter $25, the new balance is $75. Since that is below the $80 limit, the app shows a warning. If Firestore can’t save the transaction, the app shows an error message instead.

* This is only a small test, not the finished app. The balance resets each time, and the code does not send a real notification or connect transactions to individual users yet. I learned how a button, a balance check, and Firestore can work together. Next, I want to try saving more than one transaction and see how I can keep the balance updated.

* **Links I used:**
  * [Firebase for Flutter setup](https://firebase.google.com/docs/flutter/setup)
  * [Cloud Firestore quickstart](https://firebase.google.com/docs/firestore/quickstart)
  * [firebase](firebase.html)

  ### December 14, 2026

* This week, I have not had as much time to tinker with Firebase as I wanted. I have been working on my writeup, doing other homework, and studying for tests. I still reviewed what I had already tried with Firebase and thought about a useful next step for my **Money Helper** project.

* In my last tinkering session, I tried adding an expense to a pretend balance of `$100`, with a minimum balance of `$80`. If I entered an expense of `$25`, the new balance would be `$75`, so the app would show a warning because the balance is below the limit. That was a small test, and I want to build on it by saving transactions in Firestore.

* This is code I could try next to save a transaction:

```java
import 'package:cloud_firestore/cloud_firestore.dart';

Future<void> saveTestExpense(double amount, double balanceAfter) async {
  await FirebaseFirestore.instance.collection('transactions').add({
    'amount': amount,
    'balanceAfter': balanceAfter,
    'createdAt': FieldValue.serverTimestamp(),
  });
}
```

* `saveTestExpense` takes the expense amount and the balance after the expense. It saves them as a new document in a Firestore collection called `transactions`. `createdAt` stores the time Firestore receives the transaction. This code assumes that Firebase has already been connected and initialized in the Flutter app, so I still need to check that setup when I try it.

* I have not tested this new code yet. I did not have enough time this week because of my other schoolwork, but it gives me a clear feature to work on next. This week, I will for sure spend more time tinkering with Firebase and try saving and displaying more than one test transaction.

* Firebase Authentication could help users sign in, and Firestore could store their transactions. Later, I could explore Firebase Cloud Messaging for sending warning notifications. I have not set up sign-in or real notifications yet, so those are still things I need to learn.

* **Links I used:**
  * [Firebase documentation](https://firebase.google.com/)
  * [Firebase for Flutter setup](https://firebase.google.com/docs/flutter/setup)
  * [Cloud Firestore quickstart](https://firebase.google.com/docs/firestore/quickstart)



<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
