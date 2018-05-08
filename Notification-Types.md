## Notification Types

#### STANDARD NOTIFICATION

![Standard notification]()

Simple notifications are very easy!

```Kotlin
Notify
    .with(context)
    .content { // this: Payload.Content.Default
        // The title of the notification (first line).
        title = "New dessert menu"
        // The second line of the notification.
        text = "The Cheesecake Factory has a new dessert for you to try!"
    }
    .show()
```

#### LIST NOTIFICATION

![List notification]()

Notifications with multiple lines are very common. Notify provides a simple DSL to build these notfications.

```Kotlin
Notify
    .with(context)
    .asTextList { // this: Payload.Content.TextList
        // The lines that are shown when the notification is expanded.
        lines = Arrays.asList("New! Fresh Strawberry Cheesecake.",
                              "New! Salted Caramel Cheesecake.",
                              "New! OREO Dream Dessert.")
        // The title of the collapsed notification.
        title = "New menu items!"
        // The second line of the collapsed notification.
        text = lines.size.toString() + " new dessert menu items found."
    }
    .show()
```

#### BIG TEXT

![Big text notification]()

For instances where you'd like to show a longer message you can use the `BigText` notification type. These kinds of messages are ideal for things such as email content, and news previews.

```Kotlin
Notify
    .with(context)
    .asBigText { // this: Payload.Content.TextList
        // The title of the notification.
        title = "Chocolate brownie sundae"
        // The second line of the (collapsed) notification.
        text = "Try our newest dessert option!"
        // The second line of the expanded notification.
        expandedText = "Try our newest dessert option!"
        // Large string that is displayed under the line above.
        bigText = "Our own Fabulous Godiva Chocolate Brownie, Vanilla Ice Cream, "+ 
                  "Hot Fudge, Whipped Cream and Toasted Almonds.\n\n" +
                  "Come try this delicious new dessert and get two for the price of one!"
    }
    .show()
```