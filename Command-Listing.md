**!listCommands**: Lists all simple commands available in the current server

**!listServerCommands**: Lists all simple commands created in the current server

**!listGlobalCommands**: Lists all global commands

These commands support the following flags:  
* -p or --page: For pagination  
* -q or --query: For search (case insensitive, doesn't support regex)

Example:  
* !listCommands -p 2  
* !listCommands -q rules