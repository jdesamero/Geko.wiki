To make registering and triggering events more simple, the Geko Core Plugin uses a plugin called `gekoObserver`. This plugin allows you to 'register' listeners to custom events, thereby removing the need to hard code your listeners into the `.trigger` function, and greatly simplifying the task.
The plugin can be found in `plugins/geko_core/js/jquery_geko_util.js`

`gekoObserver` has four steps:

1. **Create custom event(s)**

Call the plugin on your event handler, then declare and event name (and optional prefix) that can be subscribed to.

```javascript
eBox.gekoObserver( {	
prefix: 'box',		
events: 'reposition'
} );
```

2. **Register listener(s)**

Register any listeners for the event, using the 'register' argument, followed by the name of the listener. These will listen to the event handler (in this example, `eMap`) to know when to fire.

```javascript
eBox.gekoObserver( 'register', eHandle );
```

3. **Set trigger(s)**

Set up any triggers for your listeners using jQuery's `.on` function. This will decide what the listener does when the event fires. If you used a prefix for your event, the correct format to call it is 'prefix:eventname', other wise it is just 'eventname'.

```javascript
eHandle.on( 'box:reposition', function( e, [arg1,] [arg2] ) {
        // what to do on event trigger
} );
```

4. **Trigger event(s)**

Finally, you can trigger your event on your original event handler. In this example, when 'reposition' happens on `eBox`, `eHandle` automatically fires the code from Step 3, as do any other registered listeners. 
Note: When you trigger an event, you only call the event name and not the prefix (if specified).

```javascript
eBox.trigger( 'reposition', [ [arg1,] [arg2] ] );
```