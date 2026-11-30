# GDIM 31 Final: 3D
## IMPORTANT: Information About Changes Made Deviating From Rubric
### Katamari Collection/Ejection Logic Change
The code within Katamari.cs and Collectable.cs slightly deviate from the rubric's specifications to allow the Katamari to treat any object with a Collectable Component larger than it as an Obstacle, and any object with a Collectable Component smaller than it as a Collectable. This means that objects that would not typically act as an Obstacle (ex: a table) might cause the Katamari to eject items if collided with if the Katamari is smaller than it, and objects that would not typically act as Collectables (ex: a building) might be collected into the Katamari if the Katamari is larger than it. The specific locations and details of these changes should be specified within comments in both Katamari.cs and Collectable.cs right before the added change.

## Devlogs
### Milestone 1
I received a playtest report that noted that my player character was able to double-jump, despite me adding code to prevent such a thing from occuring in Player.cs. When I opened my project to verify if this was the case, it was indeed true: if the player pressed the space bar while in the air, they were able to jump one more time before being unable to, despite there being code checking if the _isGrounded variable is false when the player presses the space bar and (presumably) preventing them from jumping if that is the case.

Eventually, after using some Debug.Log statements to track how _isGrounded was being updated in the method OnCollisionStay() (which I was using to re-enable _isGrounded if the player makes contact with a GameObject with the "Ground" tag) and the Space input conditional, I reasoned that the issue was because the OnCollisionStay() method was calling every frame it had contact with another collider. The reason I knew this, besides the information being present in the method's description, was that the Debug.Log statement tracking _isGrounded's value in OnCollisionStay() was being repeatedly called, even when I had received a message from the Space input conditional's Debug.Log notifying that the player had just pressed space and that _isGrounded was just set to false. From that information, it would stand to reason that, for some reason, the player was still colliding with the Terrain when airborne, despite not necessarily being in contact with the Terrain collider.

Therefore, to resolve this issue, I changed the OnCollisionStay() method to the OnCollisionEnter() method, which is called once, during the first frame a collision is made. Therefore, the method would only call upon the player's initial contact with the ground, which avoids the issue of it continuously re-enabling _isGrounded even when the player is jumping. Some quick testing confirmed that the change of method resolved the issue entirely - the player will no longer double jump, even if the space bar is spammed in midair.

### Milestone 2
TODO.

## Playtesting Reports
### Milestone 1
#### Report 1

(The following was the report that I made to Brennan Roylo on Novmeber 28th.)

Hi, I think that your game looks pretty neat! The environment looks very nice, the katamari definitely seems to be working as intended in regards to collection/ejection, the player movement follows specifications, and NPCs path correctly around the terrain/buildings in response to you getting close to them!

Here's the list of prospective bugs that I found when playing through:
- There are certain locations along the terrain where it is really easy to clip through the terrain and fall below the level, just by walking against it. I think this issue is slightly more prevalent along terrain that is both raised and posessing a flat, angled surface, as opposed to raised terrain that resembles a vertice/any surface significantly more complex than a angled, flat plane. I don't think jumping is potentially increasing the likelihood of this issue occuring, as I mainly found that this issue will eventually occur if you just walk forward and to the side along any given piece of the raised terrain.
- When NPCs are ejected from the Katamari, they enter an odd state where they do not resume their regular orientation of standing on the ground, but instead roll around like a dislodged physics object. Additionally, after they are removed from the Katamari, they will still retain their behavior of running away from the player in a bit of an odd manner - if the player gets somewhat close, the NPC will sort of quickly path away while still rolling, but after a very short distance resume their physics simulation behavior of rolling around. I think this would probably be solved by implementing the feature in Milestone 2 where the NPC GameObjects get destroyed if they collide with anything after being ejected from the Katamari, but regardless, this means that they will still behave in the aforementioned manner in the short period after getting ejected from the Katamari and before getting destroyed by colliding with something.

(I then replied to my report a little later with the following, because I had noticed another bug.)

Pardon, just another potential bug I noticed that I'd like to tack onto here: as the timer updates per frame, it seems to occasionally clip outside of the screen before returning to being positioned a line below the "Timer: " text, causing the text to sort of flash a little. I think this is because the current way the timer text is handling overflow text is by allowing the text to create a new line and put the overflowing text there, but in the occasional frame where the float value containing the remaining time does not overflow the text box, it appears regularly positioned on the same line as the "Timer: " text, which causes it to currently display off-screen. I think you could probably solve this by either repositioning the text box and extending its boundaries to fit within the screen so that the timer text never encounters an overflow case due to sufficient boundaries, or by rounding the time remaining value to the nearest integer value per frame so that the text is assured to never be long enough to cause an overflow.

#### Report 2

(The following was the report that I made to jameson on November 29th.)

Hi, I playtested your Milestone 1 build! I think that it's going pretty well in terms of timer functionality, player movement, and Katamari collection/ejection functionality, though I think it needs a little polish in terms of a few bugs that I noticed when playing.

Namely, the prospective bugs that I found are as follows:
- When jumping, the player appears to perform the jumping animation multiple times. This may be tied to the fact that the player performs the jumping animation whenever they are airborne. I think this could also be potentially caused by the animation parameter responsible for tracking whether the player is jumping being something other than a trigger, which would allow the animation to be called once per activation of the parameter.
- If the player is standing on uneven parts of the terrain when the timer completes, they will rotate in an unusual manner and fall against the ground. I think this might be caused by the player's RigidBody Component not having sufficient rotation constraints.
- If an NPC is ejected from the Katamari, they will not destroy upon impact with another collider. This can be solved by applying the changes for Milestone 2, but an unusual behavior that I noticed is that they are unable to be picked up after they eject, even if they are colliding with the Katamari.
- Certain small objects will sometimes clip through the terrain after being ejected. Perhaps due to a missed re-enabling of the ejected Collectable's colliders?
- The Katamari sometimes disappears after colliding with an Obstacle once or twice, even if it collected more than one or two objects. Maybe this is due to some inconsistency in changing the scale of the Katamari's sphere, particularly when reducing?

### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Ground textures and skybox](https://assetstore.unity.com/packages/3d/environments/landscapes/mountain-stylized-fantasy-environment-307488)
- [Quirky animals and animations](https://assetstore.unity.com/packages/3d/characters/animals/quirky-series-free-animals-pack-178235)
- [Building and RPG objects](https://assetstore.unity.com/packages/3d/environments/landscapes/rpg-poly-pack-lite-148410)
- [Dust cloud texture](https://assetstore.unity.com/packages/vfx/particles/fire-explosions/free-stylized-smoke-effects-pack-226406)
- [Sound effects](https://assetstore.unity.com/packages/audio/sound-fx/rpg-essentials-sound-effects-free-227708)
- [Jazz music](https://freesound.org/people/Mrthenoronha/sounds/518918/)