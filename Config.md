In order to run the bot, you will need to create a file called `config.json` in the same folder as `bot.js`. 
This config file requires the following fields:  
`{`  
  "friendcode": "",  
  "ownerID": "",  
  "switchIP": "",  
  "token": ""  
`}`  

After filling in the config.json fields and creating a database, you can start the bot by running the following command in the root folder of the repository:  
* `node bot.js`

### Fields config.json
* `ownerID`: ID of the person hosting the bot, grants access to owner only commands.
* `token`: Bot login token.
  * You can request this by creating an application at the [Discord Developer Portal](https://discord.com/developers/applications).
  * After creating it the token can be found [here](https://i.imgur.com/yjK6wPk.png).