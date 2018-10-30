# For Developer
This part of wiki is for developers who want to contributing plugins for ooi3-remastered.
We have done something to simplify the process of development.

## How to get data sent from kcsapi?
Now you can register the listeners called `beforeXhrSend` and `onXhrReceive` to retrieve data sent from `/kcsapi`.
No worries about this will modify the original data because it just is a copy.

## How to sent something from the game iframe while local debugging without starting the game?
First, you should set the `FLASK_ENV` to 'development' and there will be a `Do not start game` choice
on the login page. 

![Local debug entry](https://github.com/EnderQIU/ooi3-remastered/blob/master/.github/screenshots/wiki/local_debug_entry.png)

By selecting it there will show a local test page rather than the official game board.
On the bottom of it there will be a "shell-like" console, in which we can input and execute some javascript
just like the browser's console.


Next is the most exciting part. You can raise a XMLHttpRequest in the console 
like `axios.get(url='/example', ...)`. What you have done here **is the same** as 
Kancolle's scripts do. And these requests will be hooked by an interceptor.

![Send requests in simulator](https://github.com/EnderQIU/ooi3-remastered/blob/master/.github/screenshots/wiki/send_requests_in_simulator.png)

For catching it, all you need to do is registering a listener callback such as
```javascript
$("#ooi-trigger").on("ooiXhrEventEmitterReady", function () {
    let trigger = $("#ooi-trigger");
    trigger.on('beforeXhrSend', function(event, config){console.log(config)});
    trigger.on('onXhrReceive', function(event, response){console.log(response)});
});
```
See implementation details in 
[ooi-xhrhook.js](https://github.com/EnderQIU/ooi3-remastered/blob/master/static/js/ooi-xhrhook.js).
