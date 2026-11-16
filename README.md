> [!IMPORTANT]
> **[TEST BUILDS & DISCUSSION · FLAT2VR DISCORD](https://discord.gg/P4q9zt7ek)**
> Testing, build requests, feedback and discussion happen in the **Flat2VR Modding Discord**. Join the server and find the **Assassin’s Creed VR** thread.

<p align="center">
  <img src="assets/vr-banner.png" alt="Assassin’s Creed VR" width="470">
</p>

# Assassin’s Creed VR

[Flat2VR Discord](https://discord.gg/P4q9zt7ek) · [All projects](PORTFOLIO.md)

![Project status](assets/vr-status.svg)

An experimental VR mod for the original Assassin’s Creed on PC (DirectX 10). Explore in first person, climb with tracked hands and interact with the game’s sword combat.

**Package baseline on this page: DX10 OpenXR variants / November 14 grip branch.**

## Installation

1. Ask for the current **AC1VR DX10 OpenXR** test package in the Assassin’s Creed thread on Flat2VR. Use the exact game EXE supported by that package.
2. Extract the complete supplied mod folder and follow that variant’s game-folder placement instructions.
3. Connect PC VR, activate its OpenXR runtime and open the package’s **RUN.bat**.
4. Use the included controls and test the requested save/location. The current climbing/sword experiments are version-specific.

Current test-package availability is coordinated in Discord. Use the complete package for your supported game build; this project page is separate from a release download.

## What this project brings to VR

- OpenXR headset presentation and tracked first-person camera/hand integration.
- Experimental independent left/right ledge anchors and controller-driven pull-up.
- Grip keeps searching after a miss while held; support can transfer between hands.
- Climbing puts away the sword through the original inventory route.
- Sword attachment/contact work reaches original game damage in controlled tests.

<details>
<summary><b>Controller quick reference</b></summary>

| Input | Action |
| --- | --- |
| Grip near a tested ledge | Hold to seek and maintain a hand anchor in the rebuilt-grip candidate |
| Controller movement while anchored | Drive the experimental pull-up |
| Release Grip | Release that hand’s support |
| Included package controls | Use the exact layout supplied for your variant |

The complete package control sheet takes precedence for its version and interaction profile.

</details>

## Features in newer test builds

- **Transfer your weight while climbing.** The prototype uses the original Altaïr animation data to shift support between hands. XR Sim exercised both grip orders, movement under one hand and release back to the original game support.
- **The guard can get up again.** After a tracked sword hit and a physical fall, one tested guard completed the original get-up and returned to his idle state. Foot support quality and headset comfort remain open.

## Current status

**Experimental development.** The rebuilt-grip candidate passed 32 real-game/XR Sim checks across two Acre ledges, hand transfer, pull-up, landing, original enemy grab/throw and sword contact.

- Latest climbing/camera changes need physical-headset comfort validation; two tested ledges do not establish support for every city surface.
- Historical startup/load failures and the additional combat-test restoration issue remain documented development questions.

Loaded hanging-camera response, sword alignment and broader interaction coverage are active local experiments alongside preserved test variants.

[Detailed status and validation scope](docs/PROJECT_STATUS.md)

## Testing & feedback

Post in the game’s [Flat2VR thread](https://discord.gg/P4q9zt7ek) with your **mod version, game/store version, headset, OpenXR runtime, GPU, reproduction steps and the package’s diagnostic ZIP**. A short video is helpful for visual or handling problems.

<!-- COMMUNITY_TESTERS_START -->
## ❤️ Community testers — thank you!

These VR projects improve thanks to the people sharing test reports, logs, videos and practical feedback across the portfolio.

alvaro · Arkturus [CODA] · Arkturus Primacronus [HD2M] · Arthur G [ORE] · Bestgamer3 · Chtiblue · creative name [SC℧M] · Derp Dog · DNana51 [R1Δ] · Gritt [F2VR] · headbangerle. · huligan01 · jeremiasadasmki · Kerin\_Serica [1984] · kilo · Lawyer [WYRD] · little\_boxbr · Lord Beardsteak · MeWhenINameMyself · MetalikSix · neoz\_1980 · Notagameaddict · Pelmeschka · Potato Pancake Person · ReseTV · Rusty Gere · SilentBang [LTS] · SilentVortigaunt · Terry · ThE LaNd GuLl · Thomas-3D-VR · Uruz [F2VR] · Willthethrill · wxorys\_ · Xavier H. G.

[Full community credits, games, feedback contributors and testing volunteers](TESTERS.md).

The linked list shows which games each person helped with. Thank you as well to everyone whose reports arrived without a public display name.

<!-- COMMUNITY_TESTERS_END -->

## Other VR mods by Monsterdeadwood

| Game / project | Focus | Visibility |
| --- | --- | --- |
| [Crysis 2: VRevamp](https://github.com/Monsterdeadwood/C2VR) | Original Crysis 2 in VR with tracked weapons, physical melee and a spatial HUD | Public |
| [Star Wars: The Force Unleashed II VR](https://github.com/Monsterdeadwood/TFU2VR) | Tracked dual lightsabers, telekinesis and Force powers | Public |
| [NOVA · Counter-Strike: Global Offensive (Legacy) VR](https://github.com/Monsterdeadwood/CSGOVR) | Local 5v5 bot matches, motion-controlled aiming and haptics | Public |
| [TimeShift VR](https://github.com/Monsterdeadwood/TimeShiftVR) | Controller-driven time powers, tracked weapons and roomscale posture | Public |
| [You Are Empty: Absolute Edition VR](https://github.com/Monsterdeadwood/YouAreEmptyAEVR) | Absolute Edition with tracked weapons and melee with either hand | Public |
| [Alone in the Dark (2008) VR](https://github.com/Monsterdeadwood/AloneInTheDark2008VR) | Tracked items, wall contact and the original throw controls | Public |
| [Rainbow Six Siege VR](https://github.com/Monsterdeadwood/SiegeVR) | Shadow Legacy stereo and two-handed weapon handling | Public |
| [Burnout Paradise Remastered VR](https://github.com/Monsterdeadwood/BUrnOutPvr) | Head-tracked stereo driving, vehicle menus and boost effects | Public |
| [Titanfall 1 VR](https://github.com/Monsterdeadwood/Titanfall1VR) | R1Delta pilot aiming, stereo viewing and Titan cockpits | Public |
| [Metro 2033 VR](https://github.com/Monsterdeadwood/Metro2033VR) | Original Metro 2033 with tracked interaction and PhysX experiments | Public |
| [Insurgency VR](https://github.com/Monsterdeadwood/InsurgencyVR) | Early VR mod project for stereo rendering and the game camera | Private |
| [Counter-Strike: Source VR](https://github.com/Monsterdeadwood/CSSVR) | Early VR mod project for stereo rendering and head tracking | Private |

Private repository links are available to invited collaborators. Public project pages are marked above.

## Credits & development notes

Project maintained by [Monsterdeadwood](https://github.com/Monsterdeadwood). This is an independent fan VR project; you need your own supported copy of the original game.

Documentation reviewed: **14 November 2026**.
