Welcome to the TeleBotCSharp wiki!

# Quick start

### Template

Importing necessary 
```c#
using TeleBotCSharp;
using CsTeleBot;
```

Creating bot object in head of class
```c#
public static TeleBotCs bot;
```

Initializing bot object
```c#
string token = "YOUR TOKEN HERE";
bot = new TeleBotCs(token);
```

For handling messages adding this
```c#
var botService = new TeleBotService(bot);
botService.StartBotAsync();
```

Adding handler for /start
```c#
[CommandHandler("start")]
public async void Start(Result result)
{
    await bot.SendMessage(result.message.chat.id, "Hello World!");
}
```

### Summary

```c#
namespace TelegramTestBot
{
    class Program
    {
        public static TeleBotCs bot;
        
        static void Main(string[] args)
        {
            string token = "YOUR TOKEN HERE";
            bot = new TeleBotCs(token);
            var botService = new TeleBotService(bot);
            botService.StartBotAsync();
            
        }
        
        [CommandHandler("start")]
        public async void Start(Result result)
        {
            await bot.SendMessage(result.message.chat.id, "Hello World!";
        }
    }
}
```


