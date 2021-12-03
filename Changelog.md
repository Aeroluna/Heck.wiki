## Heck v1.3.1
* Changed the arrow in the settings setter ui from `>` to `->`.
* Fixed recommended settings setter ui frequently soft locking.
* Added allowing `_track` field on `AnimateTrack` and `AssignPathAnimation` to use an array to affect multiple tracks at once.
* Fixed tracks not being created for objects that get removed from modifiers.
* Added `InvokeEvent` event and `_eventDefinitions`. (dont worry about these for now c: )

## Chroma v2.5.7
* Added `Disable Note Coloring` option. BLAME MAWNTEE
* Fixed fades/flashes/new tweening not working with `_lightID`.
* Added `_easing` and `_lerpType` to new tween lighting system.
* Fixed environment enhancement not properly affecting objects with `ParametricBoxController`.
* Added Halloween light ID mappings.
* Changed light ID mappings for 1.18.1.
* Fixed Billie light IDs. (Sorry these changes took so long to publish)
* Added native LookupID.dll as a dependency because regular expressions are unbelievably slow in unity mono but speedy fast in C++. This means MASSIVELY improved loading times for maps with a lot of regex. (See Mawntee's "The 15 Sublimit")
* Added `AssignFogTrack` event and `_attenuation` `_offset` `_startY` `_height` track properties.

## Noodle Extensions v1.4.6 
* Fixed important bug where assigning a note position did not correctly add it's z offset. (please report bugs to me thanks)
* Fixed important bug where moving the player at the same time as cutting a note did not calculate the score correctly.

Expect some better accs from both of these above fixes!

* Added `_worldPositionStays` for `AssignTrackParent`, see [here](https://docs.unity3d.com/ScriptReference/Transform.SetParent.html) for what it does.