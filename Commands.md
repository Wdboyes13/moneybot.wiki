# Welcome to the Commands guide for MoneyBot  

## Bot command syntax guide  
Bot commands always have the "command" part, it starts with `/` or `!` and the command name follows without space  
In this guide, parameters are denoted like this  
- Optional parameters: `[name]`  
- Required parameters: `<name>`  
- Required user ping parameters: `<@name>`  
- Optional user ping parameters: `[@name]`  

## Work Command  
This command does some work  
Cooldown is 3 seconds  
Gives user random amount of money, $1 - $1000  
To use, do `!work` OR `/work`  

## Gamble command  
This command gambles some money  
Cooldown is 20 seconds  
Generates random number between 1-100, if over 55 win  
Win chance is 45%  
To use, do `!gamble <amount>` OR `/gamble <amount>`  
Example: `!gamble 500`  

## Check command  
This command returns the users current balance  
To use, `!check` OR `/check`  

## Top Command  
This command shows the top richest people in the server  
To use, do `!top [amount]` OR `/top [amount]`  
Example 1: `!top`  
Example 2: `!top 5`  

## GitHub Command  
This command returns the bots GitHub info  
To use, `!github` OR `/github`  

## Transfer command
This command transfers money from you, to another user  
To use, `!transfer <@to> <amount>` OR `/transfer <@to> <amount>`  
Example: `!transfer @Friend 1000`  