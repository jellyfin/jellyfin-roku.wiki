## Definition of variables
`<Roku IP Address>` - the IP address of the Roku device you want to launch media on

`<Content ID>` - the guid ID of the media you want to play

`<MediaType>` - the type of media you want to play.

## Sample URL
This is what a URL will look like that you will need to post to for deep linking to work. The static parts of the URL are also important.

http://`<Roku IP Address>`:8060/launch/782030?contentID=`<Content ID>`&MediaType=`<MediaType>`

`:8060` - the port number the Roku device watches for commands. Without it, the Roku device will never receive your commands.

`782030` - is the channel ID for viv. Without it, the Roku device does not know which channel to launch.

## Examples URLs for each media type

### Movie
http://`192.31.111.79`:8060/launch/782030??contentID=`eaac8225ae7d41d59b338a70067a47d3`&MediaType=`movie`