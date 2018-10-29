# For Developer
This part of wiki is for developers who want to contributing plugins for ooi3-remastered.
We have done something to simplify the process of development.

## How to get data sent from kcsapi?
Now you can register the listeners called `beforeXhrSend` and `onXhrReceive` to retrieve data sent from `/kcsapi`.
No worries about this will modify the original data because it just is a copy.

## How to sent something from the game iframe while local debugging if I can't start the game locally?
First, you should set the `FLASK_ENV` to 'development' and there will be a `Do not start game` choice
on the login page. 


By selecting it there will show a local test page rather than the official game board.
On the bottom of it there will be a "shell-like" console, in which we can input and execute some javascript
just like the browser's console.


Next is the most exciting part. You can raise a XMLHttpRequest in the console 
like `axios.get(url='/example', ...)`. What you have done here **is the same** as 
Kancolle's scripts do. And these requests will be hooked by an interceptor.


For catching it, all you need to do is registering a listener callback such as
`$.ooiXhrEventEmitter.on('beforeXhrSend', function(config){...});` or 
`$.ooiXhrEventEmitter.on('onXhrReceive', function(response){...});`. 
See implementation details in 
[ooi-xhrhook.js](https://github.com/EnderQIU/ooi3-remastered/blob/master/static/js/ooi-xhrhook.js).
