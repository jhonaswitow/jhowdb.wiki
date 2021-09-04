## Info
Hi! You are looking at the documentation on how to use the database in discord.js!

# How to use

### Get
```js
const discord = require("discord.js")
const client = new discord.Client()
const db = require("jhowdb")
const jdb = new db("jhowdb.json")


client.on("message", message => {
   let prefix = "!"
   if(message.content.startsWith(`${prefix}saldo`)) {
   let value = jdb.get("guild/${message.guild.id}/user/${message.author.id}/money")
   message.channel.send(`You have: ${value} of money!`)
  }
})
```

### Add
```js
const discord = require("discord.js")
const client = new discord.Client()
const db = require("jhowdb")
const jdb = new db("jhowdb.json")


client.on("message", message => {
   let prefix = "!"
   if(message.content.startsWith(`${prefix}daily`)) {
   let random = Math.floor(Math.random() * 3000)
   jdb.add("guild/${message.guild.id}/user/${message.author.id}/money", random)

   message.channel.send(`You got your diary from: ${random} money! Congratulations`)
  }
})
```
