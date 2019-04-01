[Spring Boot Telegram Framework](https://github.com/netkorp/spring-boot-telegram-framework) includes some properties for making your bot more configurable. These properties are shown in the table below.

> **_NOTE:_**  Properties with **\*** are mandatory.

| Property | Description | Default |
| --- | --- | --- |
| telegram.bots.username **\*** | Credentials of your bot |  |
| telegram.bots.token **\*** | Credentials of your bot  |  |
| telegram.authorized.idChat | List with authorized users (comma separated) to use the secure commands of your bot |  |
| telegram.commands.free | List with free commands (comma separated) of your bot | whoami |
| telegram.commands.exclude | List with commands (comma separated) that will be excluded from the available commands |  |