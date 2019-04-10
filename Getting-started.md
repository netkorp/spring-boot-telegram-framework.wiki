# Dependencies

Just include the dependecies as explained [here](https://github.com/netkorp/spring-boot-telegram-framework#installation).

# Create your bot

The first thing we have to do is to create the bot. For this, just follow these [steps](https://core.telegram.org/bots#creating-a-new-bot). Once we've got the **username** and **token**, add both of these properties to our `application.properties` file:

- telegram.bots.username=*your_bot_username*
- telegram.bots.token=*your_bot_token*

# Define your commands

The only thing we need to do after adding the dependencies and creating the bot is to implement the commands that our bot will respond to. E.g.:

```java
@TelegramCommand(name = "example")
public class ExampleCommand extends AbstractSimpleCommand {

    @Override
    public void execute(Update update) {
        bot.sendMessage("This is an example", update.getMessage().getChatId());
    }

    @Override
    public String description() {
        return "Shows an example message";
    }
}
```

With the previous code, our bot will respond "This is an example" when the user sends "/example" to the bot.

# Security

Henceforth, our bot will be able to respond to the [[default commands|Default-commands]] and to our `/example` command defined above. But, it is not possible to invoke our command yet, because by default all commands are secure. It means that only authorized users can access our commands. To solve this, we have two options: **unsecure our commands** or **authorize some users to use them**. More information about secure and non-secure commands [[here|Secure-and-non-secure-commands]].

# Conclusions

That's all!!! Our bot is ready to be used. But [Spring Boot Telegram Framework](https://github.com/netkorp/spring-boot-telegram-framework) includes more features that can be used for creating bots. For more information about this features look in the sidebar.