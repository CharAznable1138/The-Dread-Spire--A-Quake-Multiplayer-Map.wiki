**Entry 1: October 6th, 2020**

When it came to brainstorming ideas for what my first Quake multiplayer map ought to be like, I pretty much went with the first idea that sprang to mind. For some reason, I've always been fascinated by the idea of creating levels themed around the "dark tower" aesthetic. In addition, Quake seemed like a perfect setting in which to realize this vision since it already has dark fantasy themes in its visuals. To be totally honest, the prospect of balancing a setup like this around such a small player count as 2-4 does worry me a little, but I think as long as I make sure it's a relatively small tower with no more than 3 floors, it should be fine. Going beyond 2 floors is risky because it creates the possibility that, even in a full 4-player match, one player will have an entire floor to himself, but I'm electing for now to take the risk of having a 3rd level in order to fit the tower theme.

***

**Entry 2: October 6th, 2020**

As of this evening I've completed my first draft of a 2D top-down map to visualize the general layout. Several of the finer details have not yet been decided; I included several thin, rectangular obstructions as placeholders where properly thought-out cover will go later. For now, you can imagine them as "sandbags". I also included a legend to indicate some objects I opted to label rather than attempt to draw accurately. For example, instead of drawing what an armor pickup would actually look like, I drew a box with an "A" in it and the legend informs you that "A" represents "armor pickup". Full disclosure, I expect this design will have to be thoroughly revised at least once before production proper can begin, this really was just a quick, messy mock-up. I tried to account for balance as best I could but, for right now, it's very rough and definitely needs a second opinion.

***

**Entry 3: October 13th, 2020**

I spent the better part of yesterday evening creating a basic greyboxed version of the floor plan from last week, and a little while today adding the last few touches. Basically, yesterday evening I created a three-story tower, populated it with pillars, platforms and bridges between the platforms in the areas indicated by the floor plan, and littered it with pickups in places which felt appropriate. One departure from the original floor plan is I decided to put the weapon pickups on the platforms on the second floor rather than on the ground on the first floor, as this makes them slightly harder to get to. Today I modified my bridges to give them a little dip in the middle, because the way I'm currently envisioning it, I want them to look like rickety wooden bridges. I also decided that the third floor's bridges should be noticeably thinner than the second floor's bridges to make sure the Rocket Launcher is as difficult to get to as possible. I also tried to fine-tune my ammo placement to prevent camping; shell pickups are situated far away from the super shotgun and likewise for the nailgun and the spike pickups. I'm going to record a short video showcasing all of this soon. When that video is done, you will find a link to it in Entry 4.

***

**Entry 4: October 13th, 2020**

I have finished recording the video mentioned in my previous entry, and will now provide a link as promised.

 [![YouTube thumbnail](https://yt-embed.herokuapp.com/embed?v=3uzFUGdZQVk)](https://youtu.be/3uzFUGdZQVk)

***

**Entry 5: October 19th, 2020**

Approximately half a week ago, on October 15th, I had 2 people playtest my greybox build of The Dread Spire described in previous entries. To provide feedback, I had them fill out a Microsoft Form, the results of which you will find as images below.

The first thing I immediately noticed was that I had made the rocket launcher entirely too easy to get for what was supposed to be the central MacGuffin of the map. This is partially because I had a fundamental misunderstanding of how Quake Deathmatch works. I had thought that, when a player picked up a weapon, the pickup trigger would temporarily disappear from the map and reappear later, much like how ammo, armor and health pickup triggers work. However, once the playtest session began, I discovered that this is not the case. Weapon pickup triggers linger forever, even when they are activated. As such, steps will have to be taken to make the rocket launcher harder to get to.

In their response to my form, one of my playtesters suggested removing the rocket launcher entirely and replacing it with the grenade launcher, but I find this idea unappealing because I had hoped whoever was lucky enough to get the MacGuffin would be able to use it to rocketjump about the map. That was a considerable vector of the point of making it vertical. Instead, I'm considering replacing the bridges that lead to the rocket launcher with trains, a feature I learned about only recently, to make reaching it all the harder.

Both playtesters found the ground floor unappealing compared to the 2nd and 3rd floors. While this was somewhat intentional, since I envision players of this map jumping over themselves to climb to the top and hopefully claim the rocket launcher, it's still worth addressing. I will be attempting to add more strategic value to the ground floor in response to this feedback, perhaps by adding more pickups. I had hoped the fact that the ground floor houses the sole health pickup of the entire map would make it stand out as a desirable location, but clearly this is not enough. Perhaps if I added more health pickups, it would become more apparent that the ground floor is an ideal place to be if you need recovery. This would have the added benefit of forcing rocket launcher players to temporarily sacrifice their vantage point to heal.

It may also be worth looking into adding some additional spawn points on the higher levels. I'm adamant that there should be no spawn points on the top floor because that would eradicate the challenge of climbing to the rocket launcher, but I'm open to adding more to the second floor, since one of my playtesters remarked that "most people spawn there". Factually, I have equal amounts of spawn points on both the second and first floors, but the fact that he got that impression isn't to be ignored. The fact is, with how limited in usable space the second floor is because of the donut-like structure I've implemented, there are very few remaining locations that could serve as spawnpoints on the second floor, but I'm toying with the idea of putting a few on the stairwells. There's room for one spawnpoint per stairwell. I'd be hesitant to put any on the second floor's stairwell because I feel that would still put players a little too close to the rocket launcher, but perhaps putting some on the ground floor's stairwell could shake things up a little.

In summary, my key takeaways from the playtest session are make the rocket launcher harder to get to, make the ground floor more interesting, and maybe put more spawnpoints in places other than the ground floor to avoid giving the false impression that most people spawn down there.

![Results of the Microsoft Form for playtest feedback](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/misc%20images/survey%20results%20complete.png?raw=true)

***

**Entry 6: October 20th, 2020**

In this entry, I'll be covering some changes I made to the map based on the feedback outlined in the previous entry. In the next, I'll cover more structural/architectural changes.

To start off with, I added some yellow armor pickups to the top floor. This was done because one of my playtesters felt the top floor was relatively safe, and I thought this might be because challengers didn't have enough of a fighting chance against whoever currently has the launcher. I figured placing these armors would 1) grant such a fighting chance, and 2) encourage players to take the long path to the center, a move for which there was previously no incentive.

**Before:**

![top floor pickups before](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/based%20on%20feedback/top%20floor%20before.PNG?raw=true)

**After:**

![top floor pickups after](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/based%20on%20feedback/top%20floor%20after.PNG?raw=true)

Secondly, I replaced the weapon at the center of the top floor, previously a rocket launcher, with a grenade launcher. As covered in my previous entry, I was initially reluctant to make this change because I wanted players rocketjumping from floor to floor, but then it suddenly occurred to me: I never actually tested to see if that was possible with my current floor heights. Upon testing, I soon discovered I would have to make the floors much shorter to allow this mechanic. I proceeded to duplicate my map to create a test version with shorter floors, but that proved to make the map far too small. So, my one major objection to my playtester's suggestion aside, I decided to heed their advice and swap out the rocket launcher for the grenade launcher. As a result, I also had to add skip brushes (as func_walls) to all of my wall pillars, because I soon discovered that shooting a grenade between a pillar and a wall causes an ungodly buzzing noise to occur for several seconds until the grenade explodes.

**Before:**

![top floor centerpiece before](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/based%20on%20feedback/top%20floor%20centerpiece%20before.PNG?raw=true)

**After:**

![top floor centerpiece after](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/based%20on%20feedback/top%20floor%20centerpiece%20after.PNG?raw=true)

Finally, I added some additional ammo pickups to the ground floor to grant it some more obvious strategic value. I toyed with the idea of adding more spawn points to the 2nd floor in response to my playtester who mistakenly thought that most players spawn on the ground, but ultimately I decided it was best to chalk that up to unfortunate luck and leave the spawns as they are. Instead, I hope these additional pickups will make it more obvious that the ground floor is _the_ place to be for restocking ammo.

**Before:**

![ground floor before](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/based%20on%20feedback/ground%20floor%20before.PNG?raw=true)

**After:**

![ground floor after](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/based%20on%20feedback/ground%20floor%20after.PNG?raw=true)

***

**Entry 7: October 20th, 2020**

Now to go over some of the structural changes I made after the previous playtest session, some of which you may have already noticed in the previous entry.

Firstly, to address the issue of the launcher being too easy to reach, I thought I'd try replacing the bridges with trains, a feature I learned about only recently.

**Bridges = Before, Train = After**

![bridges = before, train = after](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/structural/bridge%20vs%20train.PNG)
After I had four trains up and running, I thought it'd be cool if, instead of conspicuous floating blocks, I turned them into trolleys running on rails. This would not only help restore suspension of disbelief (floating platforms are a little cartoonish for the dark tone I'm going for) but also grant an alternative to standing in one place while the train moves from one side to another: running on the rails. It took a considerable amount of time to figure out how to make groups of brushes into func_trains, but eventually I found a way.

![trolleys](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/structural/trolleys.PNG?raw=true)

Secondly, I decided to slightly modify the ground floor pedestal so that, instead of the pyramids extending past the stairs, they now end where the stairs do, creating a less jagged look. However, this led to a problem related to how the Quake Engine handles slants. If a player stood just on the edge between the stairs and the slant, it would create this very unsatisfying camera effect. As a result, I decided to add clip brushes that mimic the old pedestal geometry, so that now players will see a nice-looking smooth pedestal but Quake's physics engine will treat it as a jagged, not-so-nice looking one.

**Before:**

![pedestal before](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/structural/pedestal%20before.PNG?raw=true)

**After:**

![pedestal after](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/structural/pedestal%20after.PNG?raw=true)

Finally, I decided to add some extra pillars to the top floor just for the sake of adding some design flavor. The top floor was previously the most structurally boring of the three levels, in my opinion, simply because the catwalk was so flat and featureless. This also allows the top floor to fit the first and second floors better thematically, since it was previously the only floor not to have pillars.

**Before:**

![top floor pillars before](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/structural/top%20floor%20pillars%20before.PNG?raw=true)

**After:**

![top floor pillars after](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/structural/top%20floor%20pillars%20after.PNG?raw=true)
You can also see in this image some of those skip brushes I mentioned in the previous entry. As previously mentioned, those are there for all pillars that are against walls because otherwise, players can shoot grenades between pillars and walls and cause egregiously annoying noises to happen.

***

**Entry 8: October 21st, 2020**

There was one last structural change I forgot to make yesterday that I decided to make today: windows. I tried my best to make them look as church-y as possible, to fit the Dread Spire's gothic atmosphere I'm envisioning.

![windows](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/alpha%20dreadspire%20changes/structural/windows.PNG?raw=true)

***

**Entry 9: October 24th, 2020**

Last Thursday, October 22nd, marked the final playtest session before completion. This time the reviews weren't quite so raving as last time. I've already made some adjustments based on the feedback, which you will see in my next entry. For now, here are the results of the final playtest session:

![alpha playtest survey results](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/misc%20images/survey%20results%20alpha.png?raw=true)

***

**Entry 10: October 24th, 2020**

Today I added quite a few new textures to my map (though it's still not finished being textured and the lighting is still just the same temp. lighting I've had since the greybox phase), but let's start with the changes I made last Thursday shortly after the playtest session. Ignore the texture changes for now, I will be discussing those later in this entry. What I did on Thursday is highlighted in red.

![new ground floor pickups](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2024%20changes/new%20ground%20floor%20pickups.PNG?raw=true)

The most immediately noticeable change is that the centerpiece of the pedestal, once the map's lone health pack, has been replaced with red armor. Notice that there are now health packs in all four corners (the fourth corner isn't visible in this image, but take my word for it). This is because one of my latest playtesters noted that there didn't seem to be enough health packs on the map, and this told me that health should be relatively accessible and not a hotly contested centerpiece.

Thus, I decided to replace the pedestal's prize with something I hope will be more uniquely valuable, while making health a more common resource. 

Notice also that there are now far more ammo pickups surrounding the pillars. This is to compensate for the ammo I had to remove from the corners to make way for the extra healthpacks, but also to make the ground floor generally more appealing, since another complaint I got from my last playtest was that the ground floor simply wasn't worth visiting except for health.

Another change I made based on that playtest was adding some walls to my staircases to act as new cover options.

![new staircase cover](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2024%20changes/new%20staircase%20cover.PNG?raw=true)

None of my playtesters specifically asked for this, this is more based on my own observation. It seemed as if there generally weren't enough cover options, so I thought this small change might improve matters somewhat. It also serves as a moment of respite for players trying to make their way to the top floor. Lower flights of staircases leave them wide open, but the upper flights are now relatively safe, giving climbers a chance to breathe before making the next stretch.

This concludes the changes I made to my map on Thursday, October 22nd. I will now move on to discussing the texture changes I implemented today, October 24th.

![new textures](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2024%20changes/new%20wall+floor+ceiling+pillar+skybox%20textures%20+%20new%20window%20skip%20brushes.PNG?raw=true)
![new textures, part 2](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2024%20changes/new%20tiny%20pillar%20textures.PNG?raw=true)

Between these two images, you should be able to see all the new textures I implemented this week: the floor, the walls, the ceiling, the skyboxes, the large pillars, the medium pillars, the small pillars, and the bridges. 

You will also notice that there are now skip brushes adorning the windows. This is because I noticed during one of my tests that launching grenades into the new skybox textures causes odd splashing noises to happen, so these new brushes prevent that. 

As for the textures themselves, I'm hoping to invoke the feeling of an evil wizard's tower, the likes of which might be seen in a Dracula or Lord of the Rings film. 

I was going to also texture the catwalks today but I couldn't find one that fit the theme I'm going for without blending in too well to the point of being boring, so I'm putting it off for now.

You may or may not have noticed that the corners now have steel beams. This is to hide the strange way in which the brick textures align.

![corner before](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2024%20changes/corner%20before.PNG?raw=true)
![corner after](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2024%20changes/corner%20after.PNG?raw=true)

Notice how the bricks appear to bend in on themselves when they reach the corner. This obviously makes no sense but, try as I did, I couldn't seem to get them to line up correctly, and so I decided implementing a steel beam would hide the oddity under the clever guise of providing extra design flavor.

This concludes the changes I made today. Rest assured there will be more before the map is completed, which is currently planned to happen by next Thursday, October 29th.

***

**Entry 11: October 25th, 2020**

Today I finished texturing the map. To begin with, most of the changes I made are visible in this screenshot:

![several new textures](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2025%20changes/new%20pillar%20trim%20+%20stair%20texture%20+%20steel%20beam%20+%20wall%20texturing.PNG?raw=true)

Notice how the large pillars now have trim. This is because, when I went to texture the platforms on the second floor, it occurred to me that they were too boxy, so I clipped off the edges. After then texturing them, I realize the pillars would look a lot better if this change were mirrored on bottom as well as on top. This then ballooned into giving top and bottom textures to all 12 large pillars in the map.

Notice also that there are new steel beams in the corner where the staircase wall meets the main wall. This is because, when I decided the staircase walls would have the same texture as the main walls, it became necessary to add more steel beams to hide the same problem from yesterday, of bricks seeming to fold in on themselves.

Notice also that the stairs are now textured. This was by far the hardest part of the texturing process so far because it took me forever to find a texture that stands out enough that players can tell it apart from the wall, but not stand out _too_ much to the point where it would've clashed with the general aesthetic. I finally settled on this dark brown, rocky texture that serves my purposes well.

Finally, notice that the catwalks have now been textured. You will see the upper catwalk in more detail in the next screenshot.

![new train + upper catwalk textures](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2025%20changes/new%20train%20texture%20+%20upper%20catwalk%20texture.PNG?raw=true)

Notice that the texture atop the upper catwalk does not match the texture beneath, which you saw in the previous screenshot. In the interest of making the map look good from all angles, it became clear that this would have to be the case. I wanted the upper catwalk to be noticeably more decayed than the lower to match the bloodier pillars and, more importantly, the fact that this floor contains the hotly contested grenade launcher pickup, but reflecting this across all faces caused the view from below to suffer greatly. As such, I found two sister textures, one with decay and one without, and made it so that the decayed texture occupied all faces except the underside, which would appear cleaner. Since dirt settles from above, I figure this makes logically as well.

Notice also that the trains and their rails have now been textured. The wheels were a bit of a challenge but, as a happy coincidence, it turned out that there was a black, riveted metal texture where each rivet was exactly the right size to fit on my wheel brushes' circular faces, without having to resize the textures at all. For the other faces, I simply found a matching black metal texture without rivets.

In addition, the central platform on which the Grenade Launcher lies has now been textured. This is the only texture that loudly stands out from the rest of the map's aesthetic. A risky choice, but one I think works when considering the context that the MacGuffin of the whole map lies here; it _should_ stand out harshly from everything else.

To close out this entry, let's have a look at some changes I made to the ground floor's pedestal, the last part of the map I textured.

![new pedestal](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2025%20changes/new%20pedestal%20texture.PNG?raw=true)

In addition to the new textures, notice that the clip brushes which once surrounded the corner pyramids are gone, and that said pyramids have now collectively been made into a "func_illusionary". Func_illusionary is essentially the opposite of a clip brush; instead of being invisible to the player but visible to the physics engine, it's invisible to the physics engine but visible to the player. This effectively means that the player can walk right through them as if they weren't there. Naturally, this could prove problematic, but if we take a look under the func_illusionary:

![under the func_illusionary](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2025%20changes/under%20new%20func%20illusionary.PNG?raw=true)

We find new corner staircases comprised of clip brushes. This is the once-and-for-all solution to the pedestal sliding problem I've been facing with this map since the greyboxing phase. No matter how I tried to manipulate the pyramids, it would always create a horrendously dissatisfying effect where, if the player ran right between the stairs and a pyramid, the physics would try to make them both climb stairs and slide at the same time.

Now, I've finally arrived at the solution: a staircase that only the physics engine sees, enveloped by a pyramid that only the player sees. This perfectly achieves the desired effect of players being able to approach the pedestal from any angle without having to worry about sliding all over the place, while still maintaining an appearance of a nice-looking pedestal rather than an ugly all-way staircase.

This concludes the texturing phase of The Dread Spire's development. Now all that remains is to light it. 

Technically lighting is present already, but the current lighting is merely a quick-fix/hack-job designed to maximize visibility during greybox playtesting. Now it's time to take the lighting more seriously and come up with something worthy of the name "Dread Spire".

***

**Entry 12: October 25th, 2020**

So it turns out that illusory pyramid thing wasn't the "once-and-for-all solution" after all. In fact it only caused a new problem: while testing my compiled map, I noticed that this new system allowed players to easily hide grenades inside the ramp, which is obviously a problem. I am determined that this will be the final change I make to the map before moving on to lighting:

![new pedestal staircase (final, hopefully)](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2025%20changes/new%20pedestal%20stairs.PNG?raw=true)

Aesthetically I'm not thrilled with making the ramps this much shorter than the steps, but functionally this works fine. Gone is the func_illusionary nonsense, now it's just a simple, structural pyramid that's enveloped by a staircase of clips. This way, not only will players see a pyramid yet be able to climb it like stairs, but also grenades passing through the stairs will bounce off the pyramid. Again, aesthetically this isn't my first choice, I really wanted the stairs to be more sunken in, but functionally this serves its purpose.

Mark my words, the next time I make an entry in this journal, it _will_ be because I've finally moved on to lighting.

***

**Entry 13: October 26th, 2020**

Today, I lit the ground floor area of Dread Spire. To begin with, here's a screenshot of what the ground floor now looks like running in the compiler.

![first floor lit - compiler vers.](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2026%20changes/first%20floor%20lit.png?raw=true)

My idea here was to light important areas such as stairs and items while still keeping an overall gloomy mood by having the light still be mostly dim.

For a better look at how this works mechanically, let's have a look at the editor.

![first floor lit - editor vers.](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2026%20changes/first%20floor%20lit%20-%20editor%20vers.PNG?raw=true)

Notice how my staircases have been turned into func_groups, which are now being targeted by one light each. This allows uniquely bright lights to target important areas while the rest of the map maintains a dark tone.

Finally, here's a closer look at the pillars, which are now func_details.

![func_detail and phong](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/oct%2026%20changes/func%20detail%20and%20phong.PNG?raw=true)

Notice the "_phong" key with a value of 1. To be perfectly honest, I'm not 100% sure how this key works or why it's called "_phong", but someone suggested it in Dumptruck's Quake mapping Discord server and, according to Google, "phong lighting" basically forces Quake's light system to treat these objects as if they were curved, even though they are actually flat. This was necessary to do because, back when my pillars were just structural/"worldspawn" brushes, the lighting always caused ugly-looking harsh shadows no matter what the angle or intensity.

This concludes my entry covering the lighting of the ground floor. Now, once the second and third floors have been lit, the Dread Spire will be officially complete.

***

**Entry 14: October 27th, 2020**

Well, as of today, the Dread Spire is officially finished. I've finally lit the 2nd and 3rd floors, completing the map.

![2nd and 3rd floors lit](https://github.com/CharAznable1138/The-Dread-Spire--A-Quake-Multiplayer-Map/blob/main/screenshots/2nd%20and%203rd%20floors%20lit.PNG?raw=true)

As you can see, there are quite a lot of lights here. A few of them are my "main lights", if you will, doing the heavy lifting of providing ample light to large areas, but the vast majority of these lights are "fill lights", weaker lights designed to fill in some of the shadowy areas created by the main lights.

In addition, torches mean "there is an object of interest here you might've otherwise overlooked." I came up with this system of visual language when, no matter how hard I tried to literally shine a spotlight on the weapon pickups on the second floor, it was just impossible to get them to stand out much from the map. I settled for the alternative of surrounding their platforms with torches, trusting that this would make them more eyecatching, causing players to hopefully notice the presence of weapon pickups.

That being said, the process still isn't quite over yet. I will be recording a video walkthrough of the map later today and posting a link to that in my next and final journal entry.

***

**Entry 15: October 27th, 2020**

Well, this is it. The Dread Spire is complete and I just finished creating the video walkthrough. I'm glad to made it but ultimately I think it's very obviously someone's first map. I wish I would've changed the geometry more after the greyboxing phase, to grant more cover options and such. As it is, I like the layout okay, but I can't escape the feeling that it's a little too open. In addition, I think worry if I might've gone a little too far in making the ground floor by far the most dense with pickups. The intention was to give players a reason to come back down even after making it to the top and receiving the grenade launcher, but with so many pickups on the ground floor, will players even bother with the other two?

In any case, the Dread Spire is what it is. You can find my video walkthrough here:

[![YouTube thumbnail](https://yt-embed.herokuapp.com/embed?v=8suDk6QTsV0)](https://youtu.be/8suDk6QTsV0)

Over and out.