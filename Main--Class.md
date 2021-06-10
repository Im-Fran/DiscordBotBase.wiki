# How to use the DiscordBotBase

> We assume that you're using kotlin for the development of the bot.

Create a new class and then extend it to `xyz.theprogramsrc.discordbotbase.DiscordBot`. In the constructor you must specify the Activity of the bot, in this example we'll use `Activity.playing("With my code")` and finally you need to override the field `botVersion ` and specify your own version for the bot. Finally on the init method make sure to run the method `this.init()` or the bot won't initialize. (Don't forget to specify the main method and initialize your bot class)

After all that your main class should be something like this:

```kt
package xyz.theprogramsrc.discordbot

import net.dv8tion.jda.api.entities.Activity
import xyz.theprogramsrc.discordbotbase.DiscordBot

fun main(args: Array<String>){
    Main()
}

class Main: DiscordBot(Activity.playing("With my code")){

    override val botVersion: String = "0.1.0"
    override var debug: Boolean = true // Here we enabled the debug just for testing. You don't need to enable it.

    init {
        this.init()
    }
}
```