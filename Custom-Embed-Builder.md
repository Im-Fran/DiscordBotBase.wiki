The custom embed builder is pretty easy to use (We've configured some starter methods for you but you can create your own messages):

> Make sure to import the CustomEmbedBuilder class `xyz.theprogramsrc.discordbotbase.utils.CustomEmbedBuilder`


# Generating a Builder
To show information:
```kt
CustomEmbedBuilder.info("This is my content")
```

To show errors:
```kt
CustomEmbedBuilder.err("You don't have permissions!")
```

To show a warning:
```kt
CustomEmbedBuilder.warn("Please do not break the bot!")
```

To show a success action:
```kt
CustomEmbedBuilder.success("You won the game!")
```

To create a custom embed message just initialize the class `CustomEmbedBuilder(String)`, you must replace `String` with the title of the embed message. 

- To change the body use `CustomEmbedBuilder#setText(String)` to change the body of the message.
- To edit the footer use `CustomEmbedBuilder#setFooter(String)`.
- To change the color use `CustomEmbedBuilder#color(Color)`
> You can also use `CustomEmbedBuilder#error`, `CustomEmbedBuilder#warning`, `CustomEmbedBuilder#success` to use some default colors
- To change the Thumbnail use `CustomEmbedBuilder#setThumbnail(String)` (Replace `String` with the URL of the image)
- To change the image use `CustomEmbedBuilder#setImage(String)` (Replace `String` with the URL of the image)
- To add a field use `CustomEmbedBuilder#addField(String, String, Boolean)` (Replace `String`, `String`, `Boolean` with the Name, Value and If you want it to be inline, respectively)

# Sending the message
After creating the builder you'll need to send the message. To do so you can just use the following methods: `CustomEmbedBuilder#send(TextChannel)`, `CustomEmbedBuilder#send(User)`, or `CustomEmbedBuilder#send(Member)`

If you want to send a temporary message you can use the following methods:`CustomEmbedBuilder#sendTemporary(TextChannel, Integer)`, `CustomEmbedBuilder#send(User, Integer)`, or `CustomEmbedBuilder#send(Member, Integer)`. You must replace `Integer` with the amount of seconds to delete the message.

Wanna send a file? No problem! Just use this method:
`CustomEmbedBuilder#sendWithFile(TextChannel, File, String)`. Replace `String` with the name of the file you wanna send (It can be null)

If you want to send the message after some time use the following method:
`CustomEmbedBuilder#sendAfter(TextChannel, TimeUnit, Delay)`. The `Delay` argument must be Integer.