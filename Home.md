Welcome to the TeleBotCSharp wiki!

# Quick start

### Template

Importing necessary 
```c#
using TeleBotCSharp;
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
<hr>

# Avalible handlers

* MessageHandler
    ```c#
    [MessageHandler]
        public async void MessageHandler(Result result)
        {
            Console.WriteLine($"{result.message.chat.id}: {result.message.text}");
            await bot.SendMessage(result.message.chat.id, $"Your message: {result.message.text}"
        }
    ```

* PhotoHandler
    ```c#
    [PhotoHandler]
    public async void PhotoHandler(Result result)
    {
        Console.WriteLine($"{result.message.chat.id} has sent photo! Id: {result.message.photo[0].file_id}");
        await bot.SendMessage(result.message.chat.id, "Nice photo bro!");
    }
    ```

* CommandHandler **(Should use with parameter)**
    ```c#
        [CommandHandler("start")]
        public async void Start(Result result)
        {
            await bot.SendMessage(result.message.chat.id, "Hello World!";
        }
    ```

* CallbackDataHandler
    ```c#
        [CallbackDataHandler]
        public async void Callback(Result result)
        {
            await bot.AnswerCallbackQuery(result.callback_query.id, "Callback answer :)", showAlert: true);
        }
    ```

* ContactHandler
    ```c#
        [ContactHandler]
        public async void Contact(Result result)
        {
            await bot.SendMessage(result.message.chat.id, $"Your number is {result.message.contact.phone_number}");
        }
    ```

<hr>
