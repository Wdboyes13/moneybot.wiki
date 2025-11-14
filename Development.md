This is the standard process I use, and everyone must use to add in a new command  

## Adding a command  
1. Create a file under [src/commands/](/src/commands) named `bot_[commandname].rs`  
2. Put bot logic in the function `bot_[commandname]` and the Poise handler should just be `[commandname]` both in that file  
3. Add a `pub mod bot_[commandname];` and `pub use bot_[commandname]::[commandname];` in [src/commands.rs](/src/commands.rs) 
4. In main.rs add to the `commands: vec![]` your command as `commands::[commandname]`  
5. Make sure everything is working, we will not accept untested code, we will require proof of testing  

## Building  
Make sure to have the `sqlite3` development libraries, cargo, and rust  
1. In the project directory, run `cargo build`  
2. If you want, customize other/moneybot.service for your system, and put it in systemd to have it run automatically  
3. Make sure you have created a bot at [Discord Developer Portal](https://discord.com/developers/applications) and have its token  
4. Put the token in an environment variable called `MONEYBOT_TOKEN`, it is recommended to put this in a separate file from your shellrc  
5. Start the bot with `cargo run` or `sudo systemctl start moneybot`  