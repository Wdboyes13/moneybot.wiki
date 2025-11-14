## List
1. Store, will be able to purchase stuff like roles, multipliers, and workers 
2. Workers, will give X every 10 minutes, starting at $1000  
3. Bank, will give loans but charge interest and require you to pay back  
4. Multipliers, for gambling will add X% higher chance for Y minutes, for working will multiply your earnings by X for Y minutes    
5. `.env` file support, to retreive token from (remember to add to `.gitignore`)   


## Store (Implement first)  
- Add sqlite-vec to database to support vector data  ✅
- Store items will be embedded into the program  
- Store command will have subcommands (list, buy, info)  
- Items will be given a name, description, and a 3-digit Product ID  
- Guild tables will have a new row, the "items" row  
- "items" row will be in the format `ProductID | Data0 | Data1 | Data2`  
- Use dynamic pricing based on server average balance  