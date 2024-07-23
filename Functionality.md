`play: () => void`: used to start the stream programatically.

`emitUIEvent: (descriptor: string | object) => boolean`: used to send events to UE.

`onReceiveEvent: (name: string, listener: (response: string) => void ) => void`: used to add listeners for events coming from UE.

`toggleFullscreen: () => boolean`: toggles fullscreen of player, if not using it in a UI element, this needs to be triggered after the user had any interaction with the website (click or touch). Returns boolean of the fullscreen state.

`getPlayerState: () => PlayerState`: returns the state of the player. `loading | ready | idle | disconnected | exit`

`onPlayerEvent: (name: string, listener: () => void) => void`: used to add listeners for events from the player.