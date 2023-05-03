# **Welcome to the loa-details wiki!**

LOA Details allows you to track real-time statistics of the game Lost Ark and to view and analyze the recorded data.
In this wiki, you can find out how to install and use LOA Details, as well as how to interpret the data.

# **Getting Started**

## Installing

See [README#Requirements](https://github.com/lost-ark-dev/loa-details#requirements) for requirements & installation instructions

## Usage instruction & tips

-   To have proper data, you should always start your meter (at least) before entering a raid (before the loading start). It is fine as long as you can see the name of every player (including you)
-   It is NOT required to run in a VM or 2PC. It may be safer? or maybe not?
-   If you are using a VM, pls be sure you have followed each step of the [VM community guide](https://docs.google.com/document/d/1HTXsGOHWmSRR4JF1WYoYnTh18qGr8xSLaocCU8LtRSg/edit#heading=h.kwuvzrym98x7)
-   If you are using a VPN, you often will need to turn on "Raw socket" in the options. Some vpns may not work, pls refer to our support forum on [discord](https://discord.gg/C3fr3EBXbS)

# **How to read data**

## **Data Tables**

Data tables will display data for all players in the current encounter. You will by default see the overview, with a summury for each player. And you can open skill breakdown by left clicking on a player.
You can go back to the breakdown by right-clicking on a skill

### <ins>**Damage (DMG)**</ins>

This tab will display damage of all players, as well as siderals (if enabled)

Damage tab has many different metrics that you can chose to display or not in the settings:

-   Dead for: This will be displayed across all other tabs and says since how many seconds a given player has been dead
-   Damage
-   DPS: Damage per second
-   CRIT: Crit percent (percentage of hits that were crit)
-   F.A.: Front attack percent (percentage of hits that were front attack, across all the hits that can be)
-   B.A.: Back attack percent (percentage of hits that were back attack, across all the hits that can be)
-   HBuf%: Hits buffed percent (percent of hits done while the player was buffed by a support)
-   DBuf%: Damage buffed percent (percent of damage done while the player was buffed by a support)
-   HDebuf%: Hits debuffed percent (percent of hits done while the player was debuffed by a support -> brand)
-   DDebuf%: Damage debuffed percent (percent of damage done while the player was debuffed by a support-> brand)
-   CNTR: Counter (number of counters done by the player)

![data_table_damage](https://user-images.githubusercontent.com/19239973/236068095-c91cf039-3aef-41d4-a89f-0db41cf24238.png)

When opening skill breakdown, you can see extra columns:

-   MaxDmg: Maximum damage done in a single hit of the skill
-   AvgDmg: Average damage done per hit
-   AvgCast: Average damage done per cast (`total damage/number of cast`)
-   TotalHits: Number of hits
-   TotalCasts: Number of casts (including canceled casts, by user or by abnormal move)
-   Hits/s: Hits per second
-   Casts/s: Casts per second

![data_table_damage_breakdown](https://user-images.githubusercontent.com/19239973/236071006-0cfa0e4a-5234-4b84-bb45-d67a118faa87.png)

For some skills, you may see 2 entries with the same skill name, it is because that skill has multiple casts with different SkillId, or not SkillId but different SkillEffectId (for example for damage coming from dots on tripods). You can see the SkillId or SkillEffectId by hovering the skill icon:

![image](https://user-images.githubusercontent.com/19239973/236071077-a2596b58-9ca8-4adc-949c-62bc64cc57a5.png)

### <ins>**Tanked (TANK)**</ins>

Tank tabs shows the amount of damage received (health lost) with 3 metrics:

-   Tanked: damage received
-   T%: Tanked percent (Percent of damaged tanked across all players)
-   TPS: Tanked per second

![data_table_tank](https://user-images.githubusercontent.com/19239973/236068127-0af2b553-8eef-4118-9a9a-a857f7c05b65.png)

### <ins>**Shields**</ins>

Shield tabs are split into 4, each provide different metrics

-   Shield Done (SHIELD D) -> Total amount of shield casted (to you and your team)
-   Shield Gotten (SHIELD G) -> Total amount of shield received (to you and your team)
-   Effective Shield Done (ESHIELD D) -> Amount of shield given that has been consumed by damage
-   Effective Shield Gotten (ESHIELD G) -> Amount of shield received that has been consumed by damage

For each of those tabs, you will be able to see 3 constant metrics:

-   Respectively: Shielded/Received/Prevented/Prevented
-   S%: Shield percent (Percent of the previous metric across all players)
-   SPS: Shield per second (1st metric per second)

As well as detailed columns for each shield source
![data_table_shield](https://user-images.githubusercontent.com/19239973/236067973-7a45ac7c-27ca-41af-9aaf-bc0fe2483c39.png)

For each column, you can see details about the source by hovering the icon with your mouse. In general:

-   For class skills you'll see Class, buff name as well as source skill (Note: source skill may be wrong if 2 skills share the exact same buff internally)
-   For the rest, they will be grouped by unique buff, with it's category displayed (etc, pet)

The value below is displayed abbreviated, but the exact value can be seen by hovering it with your mouse

### <ins>**Buffs**</ins>

Every value will be represented in % for [hit/damage] done when the buff is active. We think it is more meaningfulll than an uptime as it weights in how well timed your buff is. **IT IS NOT THE % OF DAMAGE INCREASED NOR THE UPTIME**
For example, a single buff during an igniter sorc burst would be a low uptime, but as it is most of igniter's damage, it'll result in a high %. But it doesn't mean how much damage the buff gave.

A buff will be displayed by columns, regrouped by source or overlapping effects.
For example a bard Dmg buff from Heavenly Tune & Sonic Vibration will be in a single column, with a total %:

![image](https://user-images.githubusercontent.com/19239973/224734619-8a52bf2d-696c-4743-b0fd-52b144170a23.png)

You will be able to see what source/buff is involved by hovering the table header:

![image](https://user-images.githubusercontent.com/19239973/224734794-7a3c1505-9fbf-4a35-97eb-3436eb6fe95a.png)

And the details of the buff by hovering the value %

![image](https://user-images.githubusercontent.com/19239973/224734993-35219b24-7624-468d-86fc-27b54b28bf68.png)

Buffs tabs are split into 3, that provide the same metric, but split buffs by source:

-   PBDMG/PBHIT: Party Buff Damage/Hit (Contains party synergies, from skills)
-   SBDMG/SBHIT: Self Buff Damage/Hit (This one contains different data if you are looking to overview or skill breakdown)
    -   Overview: Bracelets, Battle items, Cooks (food & feast),
    -   Breakdown: Engravings, Tripods, Class identities
-   OBDMG/OBHIT: Other Buff Damage/Hit (Everything else)

<ins>Settings</ins>

-   Those 3 last parts come with individual settings for buff type filtering among:

    ![image](https://user-images.githubusercontent.com/19239973/224739217-56c6843c-1451-4058-8004-df288375fa50.png)
    Setting Show Any will ignore all the buff types & display everything.
    Settings other will show the buff if at least one of the selected types matches the one or more effects of the buff.

-   Checkboxes to toggle pages (for dmg & hit individually):

    ![image](https://user-images.githubusercontent.com/19239973/224739709-26267a60-6cd9-4e7e-99a3-9ede972aa2d5.png)

-   Checkboxes to toggle support buff overview:

    ![image](https://user-images.githubusercontent.com/19239973/224740140-eed36d76-e25e-426c-91df-5dbac747aecd.png)

---

## **Data Graphs (soon?)**

...

---

## **Live view and Parsed logs**

Data can be seen in 2 different places: Live view and Parsed logs.

Live view allow you to see your encounter performance in real time, with the encounter starting from the 1st entity getting hit, and stopping on boss death or resets.
You can also manually reset live view or pause the timer as you like, but this will have no effect on the parse view.

![live_view](https://user-images.githubusercontent.com/19239973/236068172-725d54cc-c2f3-4d98-9966-8f82d0197c58.png)

The parse view will reprocess your encounter from the log file, and provide the same output for everyone, it allows you to come back to your previous encounters for a more in-depth analysis.
Parse view can't be manually resetted or time manipulated, so the output will be the same for everyone parsing it.

It is currently sharing the same features as live view, but it is planned to have more data displayed exclusively there in the future

The parse view allows you to nagivate your logging sessions, pick the one you want and will display a list of all encounters you did during that session.

![parse_session_list](https://user-images.githubusercontent.com/19239973/236073085-efc9750a-cb4c-41a9-9fba-87d53284f03d.png)

![parse_encounter_list](https://user-images.githubusercontent.com/19239973/236073200-80f6a699-128c-4bf8-9412-82acba874e5d.png)


# **UI Features**

## **Live view**

![live_view_ui_features](https://user-images.githubusercontent.com/19239973/236068233-547f3623-c110-44c2-ba78-62b0c345c30e.png)

1. Current time of the encounter
2. Version of the app, to be sure your bring the latest features & last game version support
3. Encounter header: May include encounter wide stats (customizable in the settings), like:
    - Total damage done
    - Total damage tanked
    - Total dps
    - Current boss hp/max hp
4. Current table page columns (see [How to read data](#how-to-read-data) for more mode details). Right click here allow for quick settings edition
5. Take screenshot of the current view, saved in logs folder & copied to clipboard
6. Enable clickthrough, so that you don't miss click on the meter, until you alt-tab to it
7. Pause timer (only for live view, not parses, and it doesn't pause the logger)
8. Minimize: behaviour will vary depending on your settings
9. Navigate between different data table view (see [How to read data](#how-to-read-data) for more mode details). If the window is too small, you'll have to click the tiny uparrow to upen the tab list
10. Current status of the auto-upload feature
11. Resets timer & damage done to 0 (only for live view)

---

## **Main window**

The main page allows you to have a quick overview of LOA Details' info, including version history to see what are the latest features about. As well as navigating through your parsed logs (Logs button), view and edit your settings, join our discord, or even view this wiki.

---

## **Tray icon & menu**

When LOA Details is running, you'll see a mokoko icon (![favicon-16x16](https://user-images.githubusercontent.com/19239973/236068266-d6e8536a-3052-4e03-a66c-8b86b384d9c4.png)) in windows' system tray.

-   Double clicking (left) this icon will bring up [Main window](#main-window).
-   Right clicking will open the system tray menu.

    ![tray_menu](https://user-images.githubusercontent.com/19239973/236068308-f5943329-3310-4785-8edc-60a11f404414.png)

    It will allow you to:

    -   Show LOA Details' main window
    -   Reset any window positions (usefull if you don't see the windows, after for example changing monitor resolution)
    -   Close LOA Details
