Below is a very, very simple example on how to use this package in a Discord Bot.  

  

### TypeScript
```typescript
import { Client, Intents, Message } from 'discord.js';
import { youtube } from 'scrape-youtube';

const client = new Client({ intents: Intents.FLAGS.GUILD_MESSAGES });
const prefix = '~';

client.on('message', (message: Message) => {
    if (!message.content.startsWith(prefix)) return;

    const args = message.content.split(' ');
    const cmd = args.shift().replace(prefix, '');

    if (cmd === 'youtube') {
        youtube.search(args.join(' ')).then((results) => {
            const { videos } = results;

            if (videos.length) message.channel.send('Here you go:\n' + videos[0].link);
            else message.channel.send('No results for that query');
        });
    }
});

client.login('token');
```  
  
### JavaScript  
```js
const Discord = require('discord.js');
const youtube = require('scrape-youtube');

const client = new Discord.Client({ intents: Discord.Intents.FLAGS.GUILD_MESSAGES });
const prefix = '~';

client.on('message', (message) => {
    if (!message.content.startsWith(prefix)) return;

    const args = message.content.split(' ');
    const cmd = args.shift().replace(prefix, '');

    if (cmd === 'youtube') {
        youtube.search(args.join(' ')).then((results) => {
            const { videos } = results;

            if (videos.length) message.channel.send('Here you go:\n' + videos[0].link);
            else message.channel.send('No results for that query');
        });
    }
});

client.login('token');

```