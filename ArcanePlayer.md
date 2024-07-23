# Properties
`id="arcane-player"`

***

`data-project-id="1"`

(optional) if your player is watermarked, clicking on it will take the user to the ArcaneMirage project page

***

`data-project-key="aaa-bbb-ccc-ddd-eee"`

(mandatory) the actual identification of the project, you need to get this from ArcaneMirage project embedding settings

***

`data-token="abcdefg"`

(optional) if your project is private, you need to provide a token to access it

***

`data-idle-timeout="10"`

(optional) AFK timeout for the user in seconds, by default it's 10 seconds

***

`data-hide-ui-controls="false"`

(optional) hides the fullscreen/mute/download buttons, if you hide them and need to use the functionality, you'll need to implement it yourself

***

`data-capture-mouse="true"`
 
(optional) captures the user mouse, if enabled you'll need to implement a cursor on your experience as the arrow disappears

***

`data-enable-events-passthrough="true"`

(optional) enables player and frontend<->UE events

***

`data-autoplay="false"` 

(optional) starts the experience automatically, if there was no user interaction previously on the page, the experience could start muted

***

`data-duration="60"`
 
(optional) max session duration, it will show a timer on the last 20s of the experience and show the end message

***

`data-end-message="Thanks for playing"`

(optional) message shown at the end of the experience

***

`data-mic-enabled="false"`

(optional) enables mic passthrough to the UE experience

***

# Event Types
`loading | ready | idle | disconnected | exit | afkWarning | afkWarningDeactivate | afkTimedOut | fileProgress | fileReceived`