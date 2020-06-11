- Using method `getFile` (https://core.telegram.org/bots/api#getfile) does not always return the same path. The link to files is not stored at database due to it's necessary to request every time. See: https://github.com/gilpanal/bunchofsongs_api/blob/master/src/resolvers.js

- Getting a file from Telegram without exposing Bot Secret Token in the client side. Example: https://gist.github.com/gilpanal/099ff5fc94366fbaabd5e2fbedc7c86f
