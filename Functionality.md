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

Used to send events to UE. it can send strings or JSON objects
```
window.ArcanePlayer.emitUIEvent('MyCustomEventWithoutData');
window.ArcanePlayer.emitUIEvent({ event: 'MyCustomEventWithData', data: {
      foo: 'bar',
} });
```

***

`onReceiveEvent: (name: string, listener: (response: string) => void ) => void`

Used to add listeners for events coming from UE.

If the response from UE is a json, you'll need to set the descriptor
of the listener as 'event.' + name or 'cmd.' + name, this response will
look like this:

```
window.ArcanePlayer.onReceiveEvent('event.MyCustomEventWithData', (response) => {
   console.log({ ArcaneResponse: response }); // { "foo": "bar" }
});
{
   "event": "MyCustomEventWithData",
    "data": {
        "foo": "bar"
        }
}
```
***

#### Receiving files from UE
You can send any file from UE to the frontend using the [Send File](https://docs.unrealengine.com/5.3/en-US/BlueprintAPI/PixelStreaming/SendFile/) blueprint, by default the player has a progress and download button if you don't want to implement your own, to override this you need to add listeners to the `fileProgress` and `fileReceived` player events like this:

```
ArcanePlayer.onPlayerEvent( 'fileProgress', (progress: number) => {
    console.log('File download progress:', progress);
} );

ArcanePlayer.onPlayerEvent( 'fileReceived', (data: { file: Blob, extension: string }) => {
    // Do what you need with the blob, for example, create a hidden anchor tag
    // and download automatically
    const a = document.createElement('a');
    a.setAttribute('href', URL.createObjectURL(data.file));
    a.style.display = 'none';
    a.setAttribute('download', `received_file.${data.extension}`);
    document.body.append(a);
    a.click();
    a.remove();
} );

```