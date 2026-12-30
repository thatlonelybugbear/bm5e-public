## 14.612.2.2

- Fixed an error when saving changes in **Edit Status**, including updates to the status image URL.
- Updated pt_BR translation by [Kharmans](<https://github.com/Kharmans>)

## 14.612.2.1

- Fixed an invisible button in **Activation > Time** that could open the **BM5e Activation Triggers** editor with another activity cost selected. The button now appears and works only when the cost is set to **Triggers**.

## 14.612.2

- **Roll responses and contests**
  - **Force Success** and **Force Failure** let a feature change a native saving throw’s outcome while keeping the die, total, and DC. For a PC’s Legendary Resistance style feature, use **Force Success** with a prompt and a limited-use cost. For ordinary d20 replacements and rerolls, leave **Compare** blank to skip the numeric filter.
  - **Alter Triggering Roll** lets a response or a winning contest change the original public roll before damage or effects are applied. Reroll a d20 with Advantage or Disadvantage, roll extra d20s and keep the highest or lowest, or apply a bonus formula. **Damage or Healing Rolled** supports bonus formulas and lets you choose which part of a multi part roll to change. These controls use native D&D5e cards.
  - Contest checks support private results. Hidden totals stay hidden, and only viewers who can see both rolls and have permission can resolve the contest. Private attack, damage, and healing rolls offer manual responses only to eligible users who can see the triggering roll.
  - **Is About to Be Hit** accepts dice in **AC bonus for this attack**, including formulas copied from a Scale Value advancement. BM5E rolls once after the reaction is spent, shows the bonus on the attack card, and rechecks that defender’s hit.
  - **Temporary HP** and **Statuses** have independent toggles in the trigger editor.
- **Automatic effect application**
  - GMs can enable **Auto-apply damage to owned targets** in **Damage Mechanics** when **Deselect effect targets by roll outcome** is enabled. Attack damage applies to recorded damage targets that the associated attack hit. Saves use their configured full, half, or no damage on success. Cards with eligible roll altering responses stay manual. A zero damage application leaves the target available in the tray for manual correction. Players need **Allow Player Damage Tray** enabled.
  - GMs can enable **Auto-apply effects** in **Conditions and Effects** for activities that list effects on their usage card, including self-targeted buffs. Immediate effects apply on use. Attacks, saves, and checks use visible native outcomes and skip misses and successful saves or checks. Hidden outcomes, unresolved Legendary Resistance, ambiguous attack rolls, and Move Effect profiles can be handled in the native tray. After an outcome changes, the GM can remove the applied effects and apply them again to the correct targets. For activities with multiple linked effects, **Choose Effects** opens the native tray with **Select All**. Clear the checkbox to apply all eligible effects to owned targets automatically. The active GM reviews effects for unowned actors in the Effects tray, selects the recipients, and clicks **Apply**. Players need **Allow Player Effects Tray** enabled.
  - If you change targets before rolling an attack, effects apply automatically only to creatures targeted both times that were hit. **Choose Effects** preselects eligible targets you own after the rolls are resolved.
- **Rider items and compendium updates**
  - Enable **Use source roll data** on a granting effect so rider activities can use the caster’s proficiency, ability modifier, spell save DC, and spell level or scaling. The bundled **Dragon’s Breath** uses this so **Exhale** follows the original caster’s save DC and slot level. **Update from Compendium (BM5e)** can add the setup to existing SRD 5.2 and 2024 Player’s Handbook copies.
  - Updating from a compendium preserves whether existing effects are enabled, their remaining duration, and their links to other documents.
- **Active Effect editor**
  - **BM5e + DAE** is the default Active Effect editor when a compatible DAE version is active. Saved world and effect sheet choices still take precedence.
- **AC5E trigger conditions**
  - With AC5E 14.612.5.2 or newer, use `opponentInResponseRange` and `responseCanSeeOpponent` to offer a response only when the opponent is in range and visible.
  - To offer a `+5` AC reaction only when it can turn a hit into a miss, use `!isCritical && attackRollOverAC < 5`. For a `1d6` bonus, use `< 6` to check whether the best roll could help. A tie still hits.
- **Damage responses**
  - Fixed **Resist Incoming Damage** and **Immune to Incoming Damage** carrying over to later hits on the same actor when Mutable Damage Calculation is enabled.
- **Compatibility**
  - Fixed a startup error with some Mage Hand Press activities.
  - BM5E shows which options are unavailable while Midi-QOL is active. After disabling Midi-QOL and reloading, its older chat cards won’t start new BM5E responses.
  - Fixed a compatibility warning about rider items on unlinked tokens when Midi-QOL is active.
- Updated pt_BR translation by [Kharmans](<https://github.com/Kharmans>)

## 14.612.1

- **Hunter’s Mark and spell follow-ups**
  - **Move Mark** is ready to use on *Hunter’s Mark* in **Items (BM5e)**. Move the mark from a creature at 0 HP and keep its remaining duration, spell level, and concentration. Use **Update from Compendium (BM5e)** to add this setup to an existing SRD 5.2 or 2024 Player’s Handbook copy.
  - In the native D&D5e Effects tray, other spell follow-ups can also move or reapply an effect. Open the linked effect’s **Additional Settings** to choose what to keep and whether to remove the old effect.
  - **Remember cast level (BM5e)** looks up your latest active cast on the target, so the follow-up can use that level without asking for another slot. **Bonus Mark Damage** uses this setting. For a follow-up that applies an effect, **Scale this follow-up using the original cast** can also reuse the cast’s scaling for its rolls.
- **Triggers and areas**
  - **Respond to Attack (BM5e)** lets an aura offer or use an Attack or Save against the attacker or the creature attacked. Link an activity with an enabled AC5e condition. Choose **Attack Rolled Near Aura Owner** to include misses, or **Attack Hits Near Aura Owner** for hits only.
  - **d20 roll response** can reroll the die that counted or replace it with a fixed result, such as treating a natural 1 as a 10. It works on native D&D5e attacks, checks, and saves. You can limit which rolls qualify and assign a resource cost.
  - Triggered **Self** activities, including **Cast** and **Forward** follow-ups, use the token that triggered them. Native **Self** emanations use that token as their center when its scene is open. Turn-based trigger cards and Overtime outcomes also use the correct token when an actor has several.
  - With **Automatically target the other creature** enabled, **Actor Damages** and **Actor Heals** follow the recipient recorded by the damage tray, including on BM5E compact cards. With it off, follow-ups that target other creatures use your current targets.
  - **Cast** and **Forward** responses that count as a reaction spend it when the linked activity succeeds. If you spend your reaction while the spell dialog is open, the cast is blocked.
  - Ending concentration removes that cast’s region, even if you placed it later with **Area**. It also removes effects applied through the linked **In Range** follow-up’s Effects tray, such as Web’s Restrained effect. To remove those effects when a token leaves the area, enable **Remove applied effects when the target leaves**.
  - In **Template Settings**, enable **Clean up expired regions** to follow a cast’s game-time, combat, or rest duration. **Confirm expired region deletion** asks the active GM first. Reusing a timed activity without concentration can refresh the previous area, replace it, or place another.
  - **Save Succeeds** and **Save Fails** can link an **Apply Effect** response to the source’s concentration. Removing an effect application from the native tray keeps other casts separate and leaves expired effects removed.
- **Overtime**
  - **End with an Action** lets the affected creature or a helper stop an Overtime effect. Select the token taking the action, then click the effect icon on the Token or the chat card’s action button. An effect can end immediately or require a check or save. Record the action separately unless an integration tracks it.
  - Out-of-combat Overtime damage can use the source’s damage rules, including **Ignore Resistance**. Transferred effects use the actor’s copy of the item when available. An Active Effect marked **Magical** makes its Overtime damage magical and lets antimagic suppress its triggers and ticks.
- **Compendium updates**
- If your world has the same spell imported from both the 2024 Player’s Handbook and SRD 5.2, a GM can update both sets of copies in one pass. In **Update Sourced Items (BM5e)**, select **Include matching PHB and SRD 5.2 copies**. Each copy keeps the compendium link it was imported with.
  - Updating a sourced item keeps its D&D5e advancement selection or its link to a granting enchantment or BM5e effect. Updating a matching BM5e granting effect also keeps track of the items it has already granted.
- **Compatibility fixes**
  - **D&D5e 6.1.2:** enchantment cards keep the chosen profile, and contest cards keep their participants and checks.
  - **Midi-QOL:** triggered **Self** attacks use the correct token for automatic hit checks. **On Region Creation** waits for concentration setup, and a failed **In Range** follow-up leaves the original concentration in place. Regions created with Midi-QOL can still run **In Range** after you disable it. Linked effects whose concentration ended without an active GM are cleaned up when a GM becomes active.
  - **AC5e:** trigger conditions use consistent item and activity names and IDs. Damage linked to a single attack uses that attack’s recorded target AC. Conditions also use the recorded spell level, scaling, and saving throw ability when available. The editor explains when mastery, falling-damage modifiers, and proficiency are available. Use `itemType` for comparisons such as `itemType === "spell"`.

## 14.611.1

* Trigger filters and setup
  * Added roll conditions for critical hits, advantage/disadvantage, natural 20/1, double natural 20/1 and maximum damage. Double naturals include any two matching dice from Elven Accuracy. Maximum damage also supports grouped formulas.
  * Compare rolled, calculated or applied damage/healing amounts and filter movement by distance. Applied amounts reflect actual HP and temporary HP changes, so *overkill* and excess healing do not inflate them.
  * Grouped HP, temporary HP and status filters under Actor state and Opponent state. Check required or excluded statuses and choose whether any or all required statuses must match.
  * Opponent Types can match subtypes, custom types and race identifiers. Use comma or semicolon-separated alternatives and partial matches such as `elf*` or `*red`.
  * Added **This item only** for source triggers. Limit a response to uses, attacks, damage, healing or target saves caused by its own item.
  * **Is Attacked** now has the same All / Hit / Miss filter as **Actor Attacks**. Grouped source and target events more clearly in the event list.
  * The trigger editor scrolls when needed while keeping Save and Cancel accessible. Improved filter spacing and moved explanatory hints to label tooltips.
  * Added **Ability Rolls** group.
    * Added **Roll Check**, **Check Succeeds**, **Check Fails** and **Roll Save** alongside **Save Succeeds** and **Save Fails** in a new **Ability Rolls** group.
    * Filter checks by ability, skill or tool. Roll Types distinguish checks, initiative, ordinary saves, death saves and concentration saves.
    * Roll Check and Roll Save work without a DC. Success/failure events require a recorded DC; initiative only fires Roll Check.
    * Fixed save triggers being skipped when a save message is first created, including responses to a failed save from the same item.
* Reactions and damage responses
  * Added **Counts as a reaction** to choose whether a triggered activity requires and spends a reaction.
  * **Is About to Be Hit** responses can automatically target the attacker.
  * Added **Actor Falls** for falling damage. It triggers after descent. With Mutable Damage Calculation enabled, damage protection responses can run during damage calculation before HP changes, even after the Falling status clears.
  * Added **Immune to Incoming Damage** for the current damage application. Protect selected damage types or All damage without a reduction formula or lasting actor changes.
  * Damage inclusion and exclusion lists now include the system's **Unique Types**, including Falling. New system-defined types become available automatically for filters and damage protection.
  * Spell triggers can offer an eligible higher-level slot when the use dialog is enabled. **Bypass use dialog** requires resources for the default casting configuration.
  * Fixed temporary-HP grants not firing Actor Heals or Is Healed.
* AC5e conditions
  * Use AC5e's condition editor alongside BM5e filters. Configured conditions appear green. When AC5e is unavailable, preserved conditions appear red with an option to remove them.
  * Conditions use recorded roll information, including advantage/disadvantage, mastery, ability modifiers and ammunition. Unsupported suggestions are disabled and missing data prevents conditions from passing accidentally.
  * Fixed standalone rolls incorrectly treating the rolling actor as an opponent. Closing the trigger editor while the AC5e editor is open no longer causes an error when returning.
* Chat cards
  * Merged overlapping refresh requests and skipped delayed updates for deleted messages or closed cards to reduce unnecessary rendering.
  * Fixed compact attack trays sometimes pinning chat to the bottom and preventing scrolling through older messages.
  * Attack button colors follow fumbles, recorded hit/miss results and AC changes from Shield-style responses.
  * Reaction offers expire without rebuilding cards. Deleting an attack cancels its pending reaction timers and closes its reaction dialogs.
  * Damage restoration and compact Apply controls avoid unnecessary rebuilding when token selection changes. Enchantment cards update selection only while visible.
  * Fixed a Foundry v14 compatibility warning when clearing the previous damage-button state.
* Token HUD and Active Effects
  * Moved status labels, sorting, search and scaling to **Bugbear's Assign Status Effects Sorter** module. A notice explains the move and saved HUD preferences remain available for import. BM5e keeps prone, grapple and falling mechanics.
  * Fixed a rider-item preparation loop on unlinked tokens when DAE is enabled. Rider items still follow their granting effect's active state.
* Compatibility and labels
  * Updated D&D5e compatibility verification to **6.1.1**.
  * Renamed bundled compendiums to **Items (BM5e)** and **Effects (BM5e)**, with consistent **(BM5e)** names for their entries.
  * Fixed the missing **Condition** label in Default Document Sheets.

## 14.610.1.1

- Added official support for D&D5e 6.1.0 and Foundry VTT 14.370.

### Updating items from compendiums

- Added **Update from Compendium (BM5e)** to items in actor inventories and the world Items directory when they have a compendium source.
- GMs can update all existing copies of a compendium item or all items from a particular compendium, including items on unlinked tokens.
- Choose whether to keep the item's name, image or description. You can also keep Active Effect world/module flags and optionally limit module flags to enabled modules. This includes effects configured through the BM5e Effect Editor, such as Resilience.
- Updates keep item identity and character state, including class levels, advancement choices, remaining resources, equipment, spell preparation, container contents and money. Current equipment HP and assigned crew are also retained.

### Active Effect sheet

- Added the **BM5e Active Effect** sheet with separate sections for attribute changes, applied statuses and rider items.
- Customize individual status names, icons and icon visibility. Mark statuses as **Separate** to keep them after the effect is deleted or **Defining** to suppress the whole effect while the actor is immune to them.
- Grant rider items while an effect is active, hide them while it is inactive and remove them when it is deleted.
- Added a **BM5e + DAE Active Effect** sheet option for use with DAE.

### Chat cards and rolls

- Adopted D&D5e 6.1's native button labels and separate action/resource rows.
- With **Show roll results on message buttons** enabled, buttons have equal widths and retain BM5e colors and roll tooltips. Disable it to keep the system's appearance.
- Heal buttons now highlight after rolling. Resource controls turn green when consumed and Area/Template controls turn green after successful placement.
- Restored reroll buttons on D&D5e 6.1 cards. Upcast damage rerolls now retain the original casting level.
- Improved restoration of saved damage/effect application controls when loading chat history or changing scenes.

### Reactions and In Range triggers

- Attack reaction buttons now show the activity name, with AC details on hover. A completed reaction remains visible and turns green when button coloring is enabled.
- **Show in chat** offers reactions on the attack card. Turning it off offers them in a separate message visible to the defender's owners.
- Moved the optional **AC bonus for this attack** into Behaviours behind a checkbox. Renamed **Bypass configuration dialog** to **Bypass use dialog**.
- The final In Range response remains usable after its trigger limit removes the area. It keeps the original targets and casting level. Cancelling allows another attempt while completed responses cannot be used twice.

### Damage calculation

- Updated damage defenses for D&D5e 6.1, including special defenses and controls that ignore or downgrade defenses for individual damage types or all damage.
- Triggered damage reductions retain the information needed to apply those defenses correctly.

## 14.606.6

- Added Save succeeds / Save fails triggers with source activity filters and optional Apply Effect responses, supporting compendium AE UUIDs.
- Added Apply Effect UUID linking to every overtime outcome selector.
- Added a Contested Check activity using the system's Group check request cards, separate check choices, tie handling, and manual loser-effect application/removal.
- Added an About to be hit trigger offering Shield style AC reactions on native attack cards, with normal activity consumption, reaction tracking, and target specific hit reevaluation.
- Attack reactions automatically apply the cast's applicable effects to the defender, retaining native duration/scaling and counting their AC increase toward the configured attack bonus.
- Kept attack reaction buttons visible in compact cards with automatically rolled damage, above the damage application controls.
- Added optional excluded damage types to damage and attack triggers.
- Added Use and Heals triggers, with source activity/type filters for Use.
- Reaction uses in combat apply Reaction Used, expiring at the Actor's next turn start.
- Resilience and Undead Fortitude now retain the system's saving throw title and identify the granting effect or feature.
- Added a world toggle for template targeting. Defers to Midi-QOL only when its template targeting is enabled.
- Damaged triggers can grant resistance to matching damage types for the triggering application, using normal damage calculation.
- Added an Absorb Elements example item with elemental resistance triggers and AC5E bonus damage to the compendium.

## 14.606.5

- **Template appearance:** Choose Custom, Palette, or system defaults on Items, with wall restrictions, grid rules, optional Level/elevation settings, and per-activity overrides.
- **Template targeting:** Preview eligible targets during placement, confirm targets on the casting card, and restore the previous selection on cancellation.
- **Self emanations:** Automatically attach to the caster unless Stationary (Range: Self). Added Re-Cast/Turn Off controls, concentration cleanup, and cleanup of matching Sequencer animations. Defers to Midi-QOL when active.
- **In Range:** Trigger another activity on the same Item. On Creation groups eligible targets into one use; triggered spells retain their casting level.
- **Movement triggers:** Added Token Moves Within, Region Moves Onto Token, and Region Moves Away From Token. All timings share each token's per-turn limit.
- **Spirit Guardians:** Added a compendium example item with casting, triggered saves, spell-level damage scaling, and Half Speed.
- **Compact cards:** Remain available when attack results are hidden, respecting the system's result visibility.
- **Chat controls:** Fixed grouped activity-button labels and Save/Check highlighting after rolls.
- **Personal settings:** Compact combined cards now follow each user across browsers, preserving existing client preferences on migration.
- **Effect editor:** Preserved existing keys and JSON values, and improved DAE autocomplete compatibility.
- **Roll dialogs:** Clearer labels for grapple escapes, grapple contests, and Undead Fortitude.
- **Damage settings:** More compact menu, with hints available on hover.
- **Resilience:** Configure an effect with `flags.bm5e.resilience` to grant a save when damage would reduce positive HP to 0. Success leaves 1 HP.
- **Documentation:** Shortened README and moved detailed configuration rules into the [reference](docs/REFERENCE.md).

## 14.606.4

- Grappled riders from Check activities now preserve their DC for 2024 escape attempts, matching Save activities.
- Reorganized the README around setup and everyday tasks.
- Enchantment item preferences accept `tag:true-strike` to match tags supplied by BM5e or BLT5e. Tag pickers show compatible matches and respect existing application limits. Add item tags below Item Identifier using the native input and Add button; BLT5e tags are shown read-only.
- Added **No combat trigger** for interval-only overtime effects. The regeneration examples use it to avoid extra turn-start healing offers.
- Updating an overtime effect without changing its configuration preserves its success/failure progress, trigger count, and interval timer.
- Corrected the Activity Outcome example's AC penalty and removed unintended initial damage from the Ensnaring Strike example.
- Overtime activities can use same-item relative links that survive compendium import and resolve against the source actor's item. Updated Ensnaring Strike to use these links. **Also usable outside combat** now preserves the configured combat timing.
- Rerolls now refresh linked activity cards and their popouts on all connected clients, including save/check outcomes and damage previews, without requiring a reload.
- Fixed overtime checks and saves rolled on the active GM client with Midi-QOL: rolls such as **Escape Restraint** now resolve effect removal using the final result, including optional bonuses and rerolls within that roll.
- Fixed relative overtime links on concentration effects such as Ensnaring Strike.
- Linked overtime damage and healing preserve the original cast's spell-slot scaling. Generated damage and healing ticks preserve source physical properties and exclude native recipient bonuses to damage or healing performed. Added an explicit activity flag for other bonus providers; damage-roll hooks remain available.

## v14.606.3

- **First release through Foundry VTT's Patreon integration and Protected Content system.**
  - Link an eligible Patreon account to your Foundry account to install and receive updates through Foundry's package installer.
  - If your membership includes BM5E but you cannot install or update it, contact me through Patreon or Discord for help.
- **Auto Roll Damage** now offers **Disabled**, **When the attack hits**, and **Always**. Existing enabled preferences retain hit-only behavior. Save activities continue opening the damage dialog on use in either enabled mode.
- **Item properties:** Added an optional world setting for **Wooden**, **Metal**, **Glass**, and **Crystal** properties on weapons and equipment. Materials are assigned manually; disabled by default.
- Enchantments:
  - Added multiple preferred item identifiers and `*` wildcards, such as `shield*`. Wildcard pickers show compatible matches; **Apply to all matching items** applies those matches within the configured limits. Blank identifiers or no matches use the normal picker.
  - Item pickers open beside the clicked chat message and explain when no matching identifiers were found.
  - Added **Maximum enchanted items per use**, separate from the overall limit. Set it to **1** for one application per use, including repeated stacks; **0** means unlimited. Trays retain active enchantments from earlier uses.
  - Clearing **Maximum enchanted items** restores its default of **1**; an explicit **0** means unlimited.
  - Self-enchanting activities show **(Self-enchant)** in the chat-card header. Irrelevant limits and matching options are hidden and ignored, preserving their saved values for switching back. Stacking remains available.
  - Row undo controls support **Shift+Click** to undo all enchantments shown and **Ctrl+Shift+Click** to undo all enchantments shown for that item, including earlier stacks and subject to item ownership. Shortcut tooltips appear when more than one enchantment is shown. Removed the separate Undo All button to preserve target layout.
  - Grouped enchantment options under a collapsible **Bugbear's Mechanics** fieldset, with shorter hints, detailed hover tooltips, and clickable labels that focus fields or toggle checkboxes.
  - **Valid Properties** restrictions are available with **Any** item type, allowing one activity to affect matching weapons and equipment. A **(BM5e)** tooltip identifies the addition; native validation remains in use.

## v14.606.2.1 - Hotfix for BM5e v14.606.2

- Improved compatibility between document double-clicks and **Midi-QOL** cards: item descriptions expand normally, and single clicks retain their original target and modifier keys.
- **Hide chat-card tags for** now lets GMs select **GMs**, **Players**, or both. Leave it empty to show tags to everyone. Existing player-only preferences are preserved.

## v14.606.2

- Distribution and licensing
  - Releases continue through the existing distribution method. Foundry VTT's Patreon integration and Protected Content distribution are planned once approved by Foundry.
  - Updated license: previously obtained versions remain usable after a subscription ends; further updates require an active entitlement.
  - Commercial games and streams are permitted with module credit and a Patreon link.
- Chat cards and rolls
  - Added **Compact combined cards**, an optional setting for each client. Linked attack and damage results share a row, with target pills showing hit/miss and expected damage. Compact multipliers and an Apply checkmark keep controls close to the results; after a recorded application, the checkmark offers **Apply again / Restore** when damage restoration is enabled.
  - Hold **Shift** to reveal a trash control beside a compact attack's chevron. Deleting the row removes that attack and its paired damage together, subject to your permissions. Deleting a row does not undo damage already applied.
  - Added **Hide chat-card tags from players**, a world setting under **Chat & Rolls**, disabled by default. Enable it to hide item and activity tags from players while keeping them visible to GMs; changes apply immediately.
  - Fixed combined chat cards so rerolling an attack updates only its associated damage, preserving each target's hit or miss. Ambiguous older damage remains unlinked.
  - Fold individual attacks with the chevron on their dotted divider. Collapsed rows show **Attack 1**, **Attack 2**, etc. Automatic folding follows the system's **Collapse Trays in Chat** setting, and your manual choices are remembered on this client.
  - Extra rolls from the Damage button keep existing attack/damage pairs intact and appear as separate compact damage entries. Use a damage row's reroll control to replace its roll. Damage-history tooltips follow attack numbering and show **-** for attacks without damage.
  - Reroll menus outline the current advantage or critical mode. Attack-history tooltips indent target outcomes for easier reading.
  - Combined and compact attack cards are bypassed when **Midi-QOL** is active, leaving its card layout in control.
  - **Auto Roll Damage** now rolls missing damage when a rerolled attack changes from a miss to a hit, using that attack's original targets without duplicating existing damage.
- Updated pt_BR translation by [Kharmans](https://github.com/Kharmans) ðŸ¤—

## v14.606.1

- Compatibility and settings
  - Updated compatibility for D&D5e 6.0.6.
  - Grouped settings into **Chat & Rolls**, **Token HUD**, **Damage Mechanics**, **Conditions & Effects**, and **Troubleshooting**. Menus save changes immediately; close them with the window's X. Existing preferences are preserved.
  - All Chat & Rolls preferences are now per-user, without a GM master switch or reload requirement. Label, reroll-control, and result-display changes refresh existing chat cards and popouts. Users without a saved label preference inherit the previous world setting.
  - Token HUD settings update an open HUD immediately and preserve unrelated effect changes.
- Chat cards and rolls
  - Attack, Save, and Check Rerolls switch between **Advantage / Normal / Disadvantage** while retaining the rolled d20 results, including after reload. Extra dice are rolled only when needed; Normal shows the first die and keeps the others available for later switches.
  - **Shift-click** a dice-icon reroll control to roll fresh dice using the current advantage mode, or the current Normal/Critical damage mode. Fresh d20 rolls replace the stored pool without applying advantage twice. Controls remain limited to messages you can update.
  - Rerolls preserve modifiers, critical/fumble thresholds, and the original total in their history. Concentration rerolls retain the concentration DC instead of using the originating spell's save DC.
  - Attack rerolls refresh hit/miss colors, tooltips, and existing per-target damage multipliers, including after reload. Save and Check labels turn green once a visible roll has been made, when result display is enabled.
  - Attack and Damage tooltips show numbered roll history, per-target outcomes, and damage modes. Replacing a roll updates its existing entry. Clicking Damage creates a new roll without a Reroll/Replace dialog; dice-icon controls update existing rolls.
  - Combined chat-card popouts refresh when associated attack or damage messages change, including rerolls from other clients. Individual popouts also rebuild their damage and effect target trays correctly.
  - Preserved AC5e tooltip visibility preferences and native weapon mastery links used by WM5e.
  - Added item-icon double-click support to Triggered and Overtime activity lists.
- Damage and effect application
  - Players can record and restore damage, and record effect Apply/Remove actions, on another user's chat cards through the active GM. Records are limited to owned actors and preserve other recipients' entries.
  - Damage and effect controls respect the system's player-tray settings and actor ownership. Damage Apply is hidden when there are no owned targets; Restore lists only permitted records. Changing player-tray settings refreshes existing cards immediately.
  - Fixed damage-tray crashes when mutable calculations return damage parts without trait metadata, including parts added by Midi-QOL.
  - Fixed healing dealing damage with **Midi-QOL** when Mutable Damage Calculation is enabled. Native healing, defenses, and multipliers are processed before Midi adjustments, including its noCalc path.
  - Midi damage/healing triggers now follow actual HP changes, including manual card applications. Healing and temporary HP gains do not trigger Damaged. **Reverse / Reverse All** restore HP without firing Damaged, Healed, or outgoing Damages triggers; normal reapplications still trigger.
- Arcane Ward
  - Added **2014 and 2024 Arcane Ward** support. An owned item with the identifier `arcane-ward` displays current/maximum ward HP and resets after a Long Rest.
  - **2014:** level 1+ Abjuration spells create or replenish the ward, including rituals and slotless casts. The ward absorbs damage before the Wizard's defenses apply to overflow.
  - **2024:** Abjuration spells replenish the ward when a spell slot is consumed; its Bonus Action activity can also consume a slot to replenish it. Resistance and vulnerability apply before absorption; immunity applies to overflow. Slot tracking includes Mage Armor casts.
  - Hover previews show each target's absorption, remaining damage, and ward HP while preserving native token highlighting. Previews refresh after rerolls and rebuild after reload.
  - Restore returns the ward HP spent by that application, even when the ward absorbed all damage. Application records survive reload and remain available after damage rerolls; Restore appears only after an application is recorded.
- Activation triggers
  - Added outgoing **Damages** and **Attacks** events, outgoing damage-type filters, and source item-type filters for damage, healing, and attack events.
  - Added **In Range** emanations that trigger on source/in-range token turn starts or ends, or when tokens move in or out. Target filters and per-token turn limits apply, including in encounters not linked to a scene.
  - In Range's **Total triggers before removal** deletes the emanation after a configured number of trigger offers across all tokens and turns. Zero means unlimited; filtered or unavailable activities do not count. The counter persists, and the editor uses compact number fields and keeps changes in sync with the current activity.
  - Reorganized the editor into Trigger, Behaviours, and Toggle Filters. Disabled filters and damage reductions retain their configured values. Actor/opponent HP filters are independent, size/type filters apply per opponent, and attack events support damage-type filtering. All enabled filters must match; multiple choices within one filter match any selected value. Existing HP filters retain their original subject.
  - Added an **All / Hit / Miss** filter for outgoing attacks, evaluated per target. Existing triggers default to All; unknown outcomes do not match Hit or Miss.
  - Trigger offers, automatic selections, and incoming damage-reduction prompts skip activities whose configured resources are unavailable, without spending resources during the check. Actual use still validates consumption.
  - Added trigger roll data: `@bm5e.damageRolled.total` (before defenses), `@bm5e.damageIncoming.total` (before trigger reductions), `@bm5e.damageDealt.total` (after reductions), and `@bm5e.damageApplied.total` (actual HP + temporary HP lost). The first three also expose damage-type values, such as `@bm5e.damageIncoming.fire` and `@bm5e.damageDealt.necrotic`; `@bm5e.damageApplied.hpLost` and `@bm5e.damageApplied.tempHpLost` separate the applied losses. Damage context remains available on trigger and usage messages after reload. The README includes per-type formula examples.
  - Added **Ghostly Command** to the compendium of example items: a prompted reduction of half the incoming damage, rounded up, capped at 10. Requires Mutable Damage Calculation and filters for Weapon/Spell sources. Declining or lacking resources leaves damage unchanged; healing does not trigger it. Reaction costs and timing remain manual.
  - **Forced Movement** is available only with BAA5E active and requires an explicit forced-movement marker. Existing configurations remain disabled without BAA5E; ordinary movement cannot trigger this event on its own.
- Enchantments
  - Checked recipients are processed sequentially with actor-labelled **Apply / Skip / Cancel Remaining** choices, including GM requests. Recipient counts and enchanted-item limits remain enforced; applied entries show Item (Actor).
  - Added an optional **Preferred item identifier**. A unique compatible match is selected automatically; multiple matches are prioritized in the picker. Normal selection and manual item drops remain available.
  - Trays are visible to GMs, source-actor owners, and owners of recorded targets. Target owners see only their own recipients. Without recorded targets, only GMs and source owners have access; another client's selected token or message authorship does not grant access.
  - Compact cards use the native icon-style Targeted/Selected toggle and compact target rows. These features use the existing **Enable enchantment handling** setting.
- Grapple escapes
  - Added optional **Grapple mechanics**. Click an owned actor's Grappled token icon to attempt a 2014 contested or 2024 DC-based escape. The active GM handles opposing rolls and effect removal; spending the action remains manual. In 2024, grapples also end when the grappler becomes Incapacitated or the tokens move out of range.
  - When an escape DC cannot be resolved, the active GM receives a DC-only prompt before the player chooses Acrobatics or Athletics. **Set** saves the DC and closes without requesting a roll; **Request Escape** saves it and continues. Invalid DCs keep the dialog open; X cancels. Concurrent requests for the same effect share one prompt.
  - The saved DC is reused for later attempts. The active GM can right-click Grappled to edit it.
  - Active player owners receive escape requests in chat and choose **Acrobatics / Athletics**. The GM rolls locally when no player owner is active. Closing a roll-choice dialog cancels the attempt.
  - Escape checks retain their effect and attempt references. Rerolling either check reevaluates an unresolved escape without recreating deleted effects or undoing previously applied changes. The active GM must be connected.
  - Grappled effects retain their source and icon, including when applied by activities. Grapple tracking avoids scanning every scene on movement.
- Prone and Falling
  - Prone and Grappled token-icon controls work on the initial scene draw after reload.
  - Prone movement handling avoids duplicate updates and preserves the previous movement action when a token is already crawling.
  - GMs can right-click Falling to land harmlessly at the system's landing elevation and level, without a damage card. Left-click still plummets; harmless landing currently has no animation.
  - Added an optional setting to refresh linked actors' shared Falling status when a scene loads. The system's **Disable Falling** setting prevents these checks and related updates.

## v14.603.3

- Combined weapon Use, Attack and Damage rolls with their application trays in the originating use chat card, hiding the separate roll messages.
- Updated damage multipliers and effect application targets per attack outcome: missed targets receive no damage and are deselected for effects.
- Fixed damage restoration so APPLIED returns to APPLY after RESTORE, and added APPLY/APPLIED and REMOVE/REMOVED controls for effect application.
- Preserved Automated Conditions 5e roll attribution tooltips on BM5E reroll dice controls.
- Fixed chat target double-clicks to open the target actor sheet when permitted or its token image otherwise, and removed attacker-token hover and double-click behavior from empty roll summary areas.
- Renamed the Prone setting to **Implement Prone Mechanics**. Applying Prone selects Crawl; removing it restores each token's previous movement action or selects its fastest available action. Clicking the Prone icon still spends the required movement to stand.
- Fixed Status HUD Clear Effects to remove active status effects through the D&D5e v6 API.

## v14.603.2

- Added the **Automate Standing from Prone (RAW)** world setting. Interactive Prone status icons stand the token up only when it has enough movement remaining and record half its walking speed in combat movement history;
  - `flags.bm5e.standingCost` on an Actor can override the cost in grid spaces (for example, `2` costs 10 feet on a 5-foot grid).
- Fixed Status HUD exhaustion icons for the D&D5e v6 API.
- Made libWrapper a required dependency and removed obsolete optional fallback handling.

## v14.603.1

- Expanded BM5e Activation Triggers with Attacked and Movement events.
- Added independent trigger options to automatically target the triggering creature, bypass activity configuration, and automatically roll the activity.
- Triggered activities now create identifiable chat messages both during and outside combat, and can wait for user input before rolling.
- Limited the Activation Triggers editor to one window per activity.
- Preserved the triggering target across triggered Attack, Damage, Healing, Save, and Check activities.
- Exposed completed Movement-trigger distance, scene grid distance, and floored grid intervals traveled to roll formulas as `@bm5e.distanceTraveled`, `@bm5e.gridDistance`, and `@bm5e.gridDistanceTraveled`.
- Added Massive Damage as a standard damage automation. It applies only when no zero-HP mutable automation leaves the actor at 1 HP.
- Renamed the damage integration settings to Standard Damage Automations and Mutable Damage Automations and sorted their options by name.

## v14.602.1

- Updated BM5e for D&D5e v6.0 and dropped v5.x compatibility.
  - Updated chat-message, target, activity, damage, healing, enchantment, and overtime handling for the D&D5e 6 data model.
  - Updated Active Effect changes to use `effect.system.changes`, stable change IDs, and the new `EffectChangeConfig` application.
- Fixed hot-reload registration issues.
- Added roll controls to existing compact system chat messages:
  - Attack, save, and check rolls can be rerolled with Advantage, Normal, or Disadvantage.
  - Damage and healing rolls can be rerolled as Normal or Critical, including every damage part belonging to an activity.
  - Compact save summaries provide a reroll control for each target.
  - Rerolls update the existing message, retain the initial total and target DC, track reroll counts, and refresh success or failure.
- Added labels to compact chat-card Attack, Damage, Save, and Check controls.
- Added hit/miss coloring for attack controls and Advantage/Critical coloring for reroll options.
- Relinked configurable chat document double-click handling for actor names, target pills, item icons, activity icons, and effect icons, with image fallback when the user cannot open the document.
- Added a configurable chat document double-click handling for the chat message flavor text, with image fallback when the user cannot open the document.
- Added the BM5e Triggers activity activation type and editor for Damaged and Healed events, resulting HP percentage conditions, and damage or healing type filters. Triggered activities use identifiable turn-style chat messages in combat and execute directly outside combat.
- Added integrated mutable-damage automations for Death Ward, Undying Sentinel, and Undead Fortitude (select the ones you want in the module settings). When multiple protections are present, BM5e resolves Death Ward, then Undying Sentinel, then Undead Fortitude. Undying Sentinel triggers only while its item has uses available.
- Added an independent Integrated Damage Modifiers multiselect, currently offering Elemental Adept. Matching spell damage ignores resistance when the caster owns an `elemental-adept` item named with its damage type, such as `Elemental Adept (Fire)`.
- Updated the BM5e Active Effect value-editor controls to be compatible with the new system change editor, including direct access from BM5e change summary icons.
- Displayed the `flags.bm5e.overtime` attribute as `Overtime` and cleared that automatically populated key when another change type is selected.
- Matched the damage RESTORE button to the compact system APPLY button.
- Deferred save-based damage multipliers to the native system damage application tray.
- Kept detailed Attack and Damage roll results in button tooltips to avoid crowding compact chat cards.
- Deferred concentration and exhaustion condition management to the system and constrained the Status HUD palette to the viewport while preserving HUD scaling.
- Replaced BM5e prototype bookkeeping properties with private WeakMap state without changing libWrapper registrations or fallback method replacements.

- Undead Fortitude save rerolls update the save message but do not retroactively revise damage that has already been applied.

## v14.533.4

- Activities that trigger when their actor takes damage now create their card correctly during combat.
- The activity BM5E Editor now properly shows only when the activity cost is set to Overtime.
- Updated compatibility for Foundry VTT v14.366.

## v14.533.3

- Overtime activities can be marked magical; linked activities inherit their source Item's magical property and can toggle it per overtime activity.
  - To be properly identified by Automated Conditions 5e, make sure you are on v14.533.15 or later of that module.

## v14.533.2

- Assign Status Effects Sorter scaling is now optional
- Added missing packs

## v14.533.1

- Added configurable use-message pop-out defaults:
  - Configure item, activity, actor, and Extra Attack identifiers from the module settings.
  - Import, export, and restore the default identifier configuration.
  - Enable use-message pop-outs per activity from its Behavior settings.
- Added optional enchantment handling:
  - Enable BM5E enchantment behavior from the module settings.
  - Configure stackable enchantments and the maximum number of different enchanted items per activity.
  - Added safer authorization checks for self-enchant and targeted enchantment cards.
- Expanded overtime support:
  - Activities can use the BM5E Overtime activation cost and save their configuration directly on the activity.
  - Overtime attack activities now resolve success and failure outcomes from hit and miss results.
  - Standalone overtime activities can trigger from combat turn messages.
  - Linked Save and Check activities can preserve their source DC, including ability, spellcasting, class-source, custom-formula, bonus, and scaling data.
  - Overtime outcomes that apply Exhaustion now increase the target's exhaustion level, up to the configured D&D5e maximum.
- Added optional effect-application outcome handling to keep effect targets aligned with attack misses and save outcomes.
- Added optional damage-application restoration with APPLY/APPLIED and RESTORE/RESTORED controls.
- Added an optional temporary libWrapper override for mutable D&D 5e damage-calculation hooks.
- Fixed Status HUD layout when filtering is disabled.
- Added Status HUD scaling with canvas zoom compensation.
- Added a one-time repair for BM5E compendium folder assignments cached by Foundry.
- Updated the in-app README introduction and module-settings documentation.

## v13.533.4

- Expanded BM5e overtime activity generation:
  - Overtime feature items are now labeled per actor/token, for example `Randal Overtime Effects`.
  - Generated overtime activities add the `name=` entry to the activity chat flavor.
  - Multi-ability overtime saves/checks accept `ability=str||dex`, `ability=str || dex`, or `ability=str | dex | con`.
- Added separate overtime result counters for total and consecutive roll outcomes:
  - Total removals: `overallSuccesses=3; onSuccess=remove` or `overallFailures=3; onFailure=remove`.
  - Consecutive removals: `consecutiveSuccesses=3; onSuccess=remove` or `consecutiveFailures=3; onFailure=remove`.
  - Per-roll status actions: `onEachSuccess=prone` or `onEachFailure=prone`.
  - Compatibility aliases remain supported: `saveSuccesses`, `saveSuccess`, `successes`, `saveFailures`, `saveFails`, `failures`, `successiveSuccesses`, `successiveSaves`, `successiveFailures`, and `successiveFails`.
- Overtime chat cards now select the associated token before non-midi-qol rolls so follow-up roll and damage actions use the same token; this initial implementation intentionally leaves that token selected.
- Added Status HUD scaling with canvas zoom compensation.
- Added a Module Support settings menu with README, issue tracker, Discord, Ko-Fi, and Patreon links.
- Improved enchantment chat card rendering after reload by using the D&D5e chat render hook surface.
- Hardened enchantment target selection so clicks use the target tray from the rendered card that was clicked.

## v13.533.3

- Removed leftover overtime debug `console.log` calls from activity creation and roll handling.
- Fixed token HUD exhaustion interaction handling to prevent duplicate processing from rapid/secondary click events.
- Added `auxclick` handling for exhaustion status in the token HUD to avoid unintended right-button aux interactions.

## v13.533.2.1

- Fix for selected effects not being visibly marked.

## v13.533.2

- Reworked CSS when the Status Effect Sorter is enabled, to match the Foundry UI layout more closely.

## v13.533.1.1

- Added pt_BR translation by [Kharmans](https://github.com/Kharmans) ðŸ¤—

## v13.533.1

- Restrict hit detection to specific elements for double clicking on Chat images mechanics.
- Compatibility bump for v5.3.3

## v13.530.1

- Compatibility bump for D&D5e v5.3.0

## v13.525.3

- Status HUD filter keyboard flow improvements:
  - Opening the Assign Status panel now brings focus to the filter field for quicker keyboard use.
  - Press Enter to activate the first visible matching status effect and keep typing in the filter field.
  - Press Escape to clear the filter, and press Escape again on an empty filter to close the Assign Status panel.
  - While filtering, left/right clicking a status now restores filter focus after the HUD updates so keyboard flow continues smoothly.
  - The status filter now retains focus after toggling a status on/off, allowing for quick successive toggling without needing to re-focus the filter.
- Fixed dnd5e Exhaustion icon refresh when lowering Exhaustion back to 0 from the HUD.
- Improved Status HUD sorting consistency so status ordering is stable and predictable.
- Fixed an issue where the first Status HUD open after world load could show incorrect grid sizing until a setting was changed.
- Improved Assign Status Effects compatibility with modules that inject additional temporary/custom effects like CPR:
  - Added effects now follow the same click behavior as regular status rows (icon or label area).
  - Clear effects now also removes compatible module-added effects alongside regular statuses in one update.
- Improved Auto Popout item detection:
  - Matching is now more resilient across item names/identifiers (including slug-style names like `eldritch-blast`).
  - Detection now respects the expected item type (for example spells vs features) for more reliable behavior.
- Hardened overtime and damage-application handling to reduce edge-case failures during roll/message lifecycle updates (more to come in the next patch).

## v13.525.2.2

- Quick fix for damage rolls and shortcut keys.

## v13.525.2.1

- Quick fix for toggling status effects via the Clear all button of the sorter.

## v13.525.2

- Make sure that using keyboard shortcuts for attack roll advantageModes do not pass themselves on damage rolls when auto rolling damage.
- Adds an active GM warning notification when both Bugbear's Assign Status Effects Sorted and Bugbear's Mechanics 5e are enabled at the same time. Please use the BM5e status HUD sorter option instead.

## v13.525.1

- Assign Status Effects Sorter
  - Per user settings
  - Sorted statuses left to right (row) or top to bottom (column)
  - Status search field
  - Clear all statuses button
- Auto roll damage
  - For attack activities, auto-roll damage only applies on hit/crit (based on the attack result)
- Auto pop out chat cards for quick reuse of attack/damage buttons for a built-in list of items/features. Currently:
  - Extra attack feature (when the actor has an item with identifier `extra-attack`)
  - Eldritch Blast (character level 5+)
  - Guardian of Faith spell
  - Magic Missile spell
  - Scorching Ray
  - Spirit Guardians spell
  - Spiritual Weapon attacks
- Attack buttons show the attack total, outcome (critical/fumble/hit/miss), and reuse count when reusing the same chat card.
- Damage buttons show the damage total and the number of times the damage button has been reused (or replaced) from the same chat card.
- Double clicking in the chat log on Actor/Effect/Item icons will:
  - Open the document if you have permission.
  - Otherwise open the document's image.
  - Double clicking again will close the relevant opened sheet/popout.
- Verified for D&D5e 5.2.5.

## v13.524.2.1

- Reinstate damage application tray functionality for saves

## v13.524.2

- Refactor user permissions for overtimes

## v13.524.1

- Fix for damage overtimes not working
- System v5.2.4 compatibility bump

## v13.523.1

- First pass on Overtime effects
- System v5.2.3 compatibility bump

## v13.521.2

- Remove forgotten notification message.

## v13.521.1

- Initial release
- The system's damage application tray for save related damage rolls, will now always respect the Damage on Save options of the activity, selecting the correct multiplier based on whether the save is a success or not.
