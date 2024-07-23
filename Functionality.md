You can grab the instance of the player from the window once it finished initializing, note that this functionality needs the `data-enable-events-passthrough` enabled to work 

```
window.addEventListener('ArcanePlayerLoaded', () => {

   var player = window.ArcanePlayer;

});
```

once it's available, you'll have the following methods to use:

`play: () => void`

Used to start the stream programatically.

***

`toggleFullscreen: () => boolean`

Toggles fullscreen of player, if not using it in a UI element, this needs to be triggered after the user had any interaction with the website (click or touch). Returns boolean of the fullscreen state.

***

`getPlayerState: () => PlayerState`

Returns the state of the player. `loading | ready | idle | disconnected | exit`

***

`onPlayerEvent: (name: string, listener: () => void) => void`

Used to add listeners for events from the player.

the events can be the following:

`loading | ready | idle | disconnected | exit | afkWarning | afkWarningDeactivate | afkTimedOut | fileProgress | fileReceived`

```
window.ArcanePlayer.onPlayerEvent('ready', () => {
   console.log('ready');
});
```

***

# Unreal Communication
Send and Receive messages to the unreal app, make sure the experience has started before sending any events
Refer to this [example](https://github.com/ArcaneMirage/AutomaticTouchUI) on how to implement it from the Unreal side


`emitUIEvent: (descriptor: string | object) => boolean`

Used to send events to UE.

***

`onReceiveEvent: (name: string, listener: (response: string) => void ) => void`

Used to add listeners for events coming from UE.

***