- Using method `getFile` (https://core.telegram.org/bots/api#getfile) does not always return the same path. The link to files is not stored at database due to it's necessary to request every time. See: https://github.com/gilpanal/bunchofsongs_api/blob/master/src/resolvers.js

- Requesting the file via XMLHTTPRequest in the web client turns into a CORS problem. To skip that it's used the library CORS Aywhere (https://github.com/Rob--W/cors-anywhere). See: https://github.com/gilpanal/bunchofsongs_api/blob/d15233cf9d4e7f5aefce464e9394d742e4926477/src/api.js#L16
