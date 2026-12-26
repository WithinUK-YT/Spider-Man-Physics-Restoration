# Physics Restoration

*Marvel’s Spider-Man Remastered  •  PC  •  v1.0.0  •  WithinUK*

Ever knocked a guy across the street only for him to hit the pavement and stick to it like a magnet? This mod gives enemies room to tumble, roll and slide after a knockout. It also helps pieces of broken objects bounce and scatter before settling, effectively almost restoring the physics to console level parity, as the PC version seems to be bugged like this for some reason.

## AI disclosure

I made this mod with **Astra 6.3**. I know some people prefer to avoid AI-assisted mods, so I want to be upfront about it. I couldn’t have found and tweaked these settings on my own. I did the in-game testing and it took considerable time deciding what felt right and appropriate to match the console version.

## Quick start

**Supported version**  •  Windows x64, game build `4.0630.0.0`  
**My recommendation**  •  Start with **Extra clearance** and all five optional tweaks off.

1. Close the game and launcher. Back up your save and original game EXE.
2. Extract the ZIP to its own folder and run `PhysicsRestoration.exe`.
3. Check the game path and look for **Verified**. If needed, use **Browse** to select `Spider-Man.exe`.
4. Choose your settings, click **Apply changes** and confirm. Wait for verification, then close the tool and launch the game normally.

**To uninstall**, close the game and launcher, reopen the tool and choose **Restore original**. A verified backup stays beside the game. **Use defaults** only resets your selections.

## Which settings should I use?

**For just the physics fix**, choose **Original placement** and leave every optional tweak off.

### Rooftop web rescues  •  Choose one

* **Extra clearance** moves some web catches a little farther from walls. This is the default.
* **Original placement** keeps the game’s usual web catch positions.
* **Disable rescues** lets enemies fall from rooftops. This can affect missions and enemy cleanup. Try it in free roam first.

### Optional tweaks  •  Try one at a time

* **Ragdoll momentum** adds 12.5% more push to certain hits.
* **Joint resistance** helps keep limbs from folding too far. Some landings may look stiffer.
* **Smooth edges** aims to stop limbs catching where two surfaces meet.
* **Collision recovery** gives the physics engine six passes instead of four to resolve contacts and joints. This can increase CPU usage.
* **Lighter gravity** reduces gravity by 5% for bodies and props.

## Why I made this mod

I wanted to replay Spider-Man this Christmas. I’d last played it at launch on a much weaker PC. This time, once I noticed how quickly enemies went stiff after a knockout, I couldn’t unsee it. Even smashing a crate looked like someone had hit fast-forward.

I saw the same thing in other PC footage. Capping the game at 30 FPS helped a little, but it still happened. Then I watched some PS5 footage at 60 FPS. The bit that stood out was what happened after the first impact. Bodies carried on rolling and sliding, things had weight but not magnetism like in the PC version.

Five hours of trial and error later, it feels much closer. I don’t have the PS5 settings to compare directly.

*In the comparison video, watch the first landing. The clips show separate fights, with the optional tweaks enabled in the modded footage.*

## Why did everything look sped up?

In one early test, the game updated 120 times a second. That’s **8.3 milliseconds** between updates. Havok, the physics engine, was getting a base step of **33.3 milliseconds**. That mismatch could squeeze a lot of movement into a very short time.

The fix ties that step to the time between game updates, preserves slow motion and adjusts ragdoll contacts.

In a separate **60 FPS** test, physics time tracked game time to within 1%. I also playtested at **120 FPS**.

I’m planning to share the findings with Nixxes. I can’t say for sure why the PC version behaves differently.

## Known issues and compatibility

**Clipping.** A hand, elbow or foot can still get stuck in a wall, object or floor and make the body judder. I’ve seen this with the optional tweaks both on and off.

**Other mods.** The installer refuses unknown changes to Spider-Man.exe. Scripts, plugins and asset mods can still conflict, especially those affecting physics, combat or rooftop rescues, however I have not tested any other mods so use this at your own discretion and feel free to let me know of any conflicts.

**Game files.** The unsigned installer works offline. It patches `Spider-Man.exe`, changing its signed code, and leaves saves and game archives alone. If Windows blocks a file, keep your protections on and use your store’s repair option. See `START-HERE.txt` for recovery.

**Performance.** I tested on a Ryzen 9 9950X3D and an RTX 5070 Ti. Results may vary. However this shouldn't impact performance unless you're on really old hardware specifically CPU.

**Spotted something odd?** A short clip showing the impact and landing would really help. Please include your settings, FPS, whether frame generation was on and any other mods you’re using.

**Video Comparison:**  
<https://youtu.be/C6TZCooQ_tE>

**My Channel:**  
<https://www.youtube.com/channel/UCkFvCU0JD6v9mX1T1jm3YNA>

## Transparency & Source Code

I understand that running an executable that modifies another executable might raise some concerns, particularly given the involvement of AI in this project.

The installer operates entirely offline, requires no internet connection, collects no personal information and creates a verified backup of your original game executable.

I have retained the complete source code, build instructions and verification tests. These are available upon request for anyone interested in reviewing how the mod works or wanting to make their own tweaks!

I'm also happy to answer any technical questions or concerns in the comments.
