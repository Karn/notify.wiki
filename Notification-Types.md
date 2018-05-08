## Notification Types

#### LIST NOTIFICATION

![List notification]()

Notifications with multiple lines are very common. Notify provides a simple DSL to build these notfications.

```Kotlin
Notify.with(context)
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

For instances where you'd like to show a longer message you can use the `BigText` notification type. These kinds of messages are ideal for things such as email content, and news previews.

```Kotlin
Notify.with(context)
      .asBigText { // this: Payload.Content.TextList
           
      }
      .show()
```