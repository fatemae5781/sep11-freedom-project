# Entry 2
##### 12/24/26

# Entry 2
##### 12/21/26

## Learning Firebase

Over the past few weeks, I have been learning how to use **Firebase** for my Money Helper app. Firebase is a collection of Google tools that can help developers build apps. It has services for saving information, signing users in, and sending notifications. My partner, Yuxin, has also been tinkering with Math.js, which could help with the app’s calculations.

I have found Firebase difficult to learn because it has many different parts. It was also blocked on the school computer, so I had to work on it at home. I had other classwork, write-ups, homework, and tests to study for, which made it hard to find time. I still tried to tinker when I could, sometimes late at nightat 3 am, and learned more each time I worked on it.

## Exploring Firebase

First, I read the [Firebase documentation](https://firebase.google.com/) and watched a [video about Firebase AI, Android, and App Check](https://www.youtube.com/watch?v=ms3vRyTM8w0). I learned that Firebase includes different services for different jobs. For example, **Firebase Authentication** can help users sign in, and **Cloud Firestore** can save app information.

The video also introduced **Firebase AI Logic**, which can help an app send requests to Gemini, and **Firebase App Check**, which can help check that requests come from a real app. Those features may not be needed for the first version of Money Helper, but learning about them helped me understand how many different things Firebase can do.

I also created a Firebase project called `money-helper`. I asked Gemini in Firebase which services might be useful for my app. It suggested that Authentication could help keep each user’s information private, and that Firestore could store transactions and savings limits. It also explained that Firebase Cloud Messaging could send warning notifications. I have not built sign-in or notifications yet, but I now have ideas about what I could learn later.

## Testing a Small Expense Feature

I wanted to try a small feature before attempting to build the whole app. I made a Flutter test with a pretend starting balance of **$100** and a minimum balance of **$80**. The user can enter an expense amount and tap a button. The app subtracts the expense from the balance, tries to save the transaction in Firestore, and shows a warning if the new balance is at or below the minimum.

code I tried:

```dart
final amount = double.tryParse(_amountController.text);

if (amount == null || amount <= 0) {
  setState(() => _message = 'Enter an amount greater than zero.');
  return;
}

final newBalance = _startingBalance - amount;

await FirebaseFirestore.instance.collection('transactions').add({
  'amount': amount,
  'type': 'expense',
  'balanceAfter': newBalance,
  'createdAt': FieldValue.serverTimestamp(),
});
```

The first part checks whether the user entered a number greater than zero. Then the app calculates the new balance. The Firestore code adds a transaction to a collection called `transactions`, including the amount, the balance after the expense, and the time it was saved.

For example, if the user enters **$25**, the new balance is **$75**. Since that is below the $80 minimum, the app should show a warning. This is only a test, the balance starts over at $100 each time, and I have not connected transactions to individual users or set up real notifications.

To connect a Flutter app to Firebase, I also learned about these setup commands:

```bash
flutter pub add firebase_core cloud_firestore
dart pub global activate flutterfire_cli
flutterfire configure
```

I used the [Firebase Flutter setup guide](https://firebase.google.com/docs/flutter/setup) and the [Cloud Firestore quickstart](https://firebase.google.com/docs/firestore/quickstart) to learn about the setup and database. I have not finished building the full app yet, but trying a small feature helped me understand how Flutter code and Firebase can work together.

## What I Learned

I learned that Firebase is not just one tool. It is a group of services that could help bring Money Helper to life. Firestore could store transactions, Authentication could help users sign in, and Cloud Messaging could eventually send warnings. Math.js may help with calculations, and Yuxin is exploring that tool till profects.

I also learned that creating a Firebase project is not the same as finishing an app. My test is a beginning, but I still need to learn how to save and show multiple transactions and keep a balance updated. I also need to find out how to save each person’s information safely.

## Engineering Design Process

Our project is in the **engineering design process** stage of exploring tools and building a small prototype. We have identified the problem we want to address some people find it hard to track their spending and keep enough money in their balance. I explored Firebase and tried a basic expense-saving feature to see how it might work.

My next step is to improve the test so it can save and display more than one transaction and update the balance instead of resetting it to $100. After that, I can explore how users might sign in and how the app could give warnings. I will also keep talking with Yuxin about how Math.js and Firebase could work together.

## Skills

I developed my **time-management skills**. I had other homework, write-ups, and tests to work on, and Firebase was blocked on the school computer. I had to try to find time to work at home. Even when I was busy, I kept trying to tinker whenever I had free time.

I also developed my **research and problem-solving skills**. At first, I was not sure where to start with Firebase, so I looked through its website and documentation. I also asked Gemini which Firebase tools might fit my project. That gave me useful ideas and helped me choose a small feature to try. I learned that searching for information and asking focused questions can make a big topic easier to understand.
## Winter Break Goal

Over winter break, I want to make the expense test more complete. I will try to save more than one test transaction in Firestore, display the saved transactions, and update the balance when a new expense is added. I will test different amounts to check that the balance and warning are correct. I also want to ask Yuxin how the Math.js calculations she is working on could fit with my Firebase work.

[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)