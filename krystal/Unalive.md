## Activation
Activated by messages with the pattern
> Krystal + [activation word]

## Activation words
- Kill
- Beat
- Punch
- Heal
- Shoot
- Attack
- Unalive
- Protect
- Exterminate
- [/end.+?suffering/i][regex]

## Target
This command has an [optional target][optionaltarget]

## Response
### If no target was chosen
> Krystal will respond to this command by sending the following [static image][staticimage] in the same channel in which it was called
> 
> ![The static image sent as a response consists of the character Krystal shooting a minigun pointed to the left of the image][example1]


### If a target was chosen
> Krystal will repond to this command by sending a [custom image][customimage] in the same channel in which it was called.
>
> Example of the command in use:
> ![The custom image sent as a response consists of the character Krystal shootinh at the player with either a minigun or a pistol. In the example image, she uses a minigun][example2]
> 
> If the target is the player that activated the command there's a 10% chance that Krystal will respond by saying "I do not condone suicide"
>
> Krystal will refuse to attack any of the main cast (except for Ray)
>
> Krystal will also refuse to attack someone she was [asked to spare][spare]


[customimage]: https://github.com/PrincessCyanMarine/TriviumComicsBotsTypeScript/wiki/response#static-image "Custom images"
[staticimage]: https://github.com/PrincessCyanMarine/TriviumComicsBotsTypeScript/wiki/response#static-image "Static images"
[example1]: https://github.com/PrincessCyanMarine/TriviumComicsBotsTypeScript/blob/master/assets/krystal/kill/kill.png
[example2]: images/unalive.png
[spare]: https://github.com/PrincessCyanMarine/TriviumComicsBotsTypeScript/wiki/Spare "Spared player"
[optionaltarget]: https://github.com/PrincessCyanMarine/TriviumComicsBotsTypeScript/wiki/Target#optional-target "Optional target"
[regex]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions "Regex"