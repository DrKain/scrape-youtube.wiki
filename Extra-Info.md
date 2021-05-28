If you want more information on a single video you can use [ytdl-core](https://github.com/fent/node-ytdl-core) by [fent](https://github.com/fent) to fetch full video information like descriptions, exact upload date, likes and dislikes, ect.  
  
### Example:  
  
```ts
import youtube from 'scrape-youtube';
import * as ytdl from 'ytdl-core';

youtube.search('Short Change Hero').then(async (results) => {
    const target = results.videos[0];
    const info = await ytdl.getInfo(target.link);

    console.log(info.videoDetails.title); // Short Change Hero
    console.log(info.videoDetails.uploadDate); // 2017-02-11
    console.log(info.videoDetails.dislikes); // 8046
    console.log(info.videoDetails.channelId); // UCbGFbVqBTN3aCjUwz3FChFw
});
```  
  
### Notice  
  
I would recommend against using this on every single result returned by this package, only on a single video you want specific information for. The last thing you want to do is hammer the YouTube API with 20+ requests per search.  