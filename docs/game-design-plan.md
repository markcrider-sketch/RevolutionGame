# Revolution game design plan (v1)

Dec 20, 2026 · Mark · Live version: https://claude.ai/artifact/FB96KsvV4qw6UYS5Th4iRt

## Summary

You start in 1763, right after the French and Indian War, with the colonies still part of the British Empire. Playing the colonists, you push the Revolution meter up until the colonies break away and raise their own flag. Playing the British, you try to keep the colonies happy, and if they rebel anyway, you fight to win them back before the people at home give up. The campaign is turn-based, like Empire: Total War or Sid Meier’s Colonization. Battles on land and sea are real-time, in the style of Ultimate General and Ultimate Admiral, or can be auto-resolved.

**How to read this doc:** anything marked **(guess)** is my idea, not something you told me. Change it, delete it, or comment on it. Questions for you are at the bottom.

## Factions

Two playable sides, each with a different way to win. Other nations and groups are run by the computer.

| Faction | Playable | Strengths | Weaknesses | How they win |
| --- | --- | --- | --- | --- |
| American Patriots | Yes | Cheap militia, home ground, riflemen, can recruit anywhere friendly | Little money, short enlistments, few cannon, weak navy | Survive and keep the army alive until Britain gives up, or win a big victory that brings in France **(guess)** |
| British Crown | Yes | Professional regulars, strong navy, lots of money, Hessian hires | Long supply line from Britain, troops are expensive to replace, war gets unpopular at home | Crush the Continental Army and take back the colonies before patience in London runs out **(guess)** |
| France | No (ally) | Navy, money, regulars | Joins only after a big American win | Joins the Americans mid-war |
| Spain, Netherlands | No | Money, side fronts | Minor role | Join later, distract Britain **(guess)** |
| Loyalists | No | Local troops for Britain | Weak if Patriots hold the area | Fight with the British |
| Native nations (e.g. Iroquois) | No | Raids, scouting | Split between sides | Pick a side based on diplomacy **(guess)** |

The Americans start as loyal British colonies, allied with the Crown. They only become a separate faction once they declare independence (see the Revolution meter below).

## The Revolution meter

One meter, 0 to 100, shows how much the colonists back the Revolution. It drives the whole campaign for both sides.

**Before independence (both sides):**

- The meter rises from taxes, troops quartered in homes, closed ports, arrests, trade limits, and incidents like a Boston Massacre.
- It falls from lower taxes, good trade, fair courts, local self-rule, and bribes or favors to colonial leaders.
- **Playing the colonists:** push it up. Once it passes a set mark (for example 70 **(guess)**), you can declare independence. Your regions switch to the new American flag, and loyal regions may stay British.
- **Playing the British:** keep it low and the colonies happy and profitable. If it crosses the mark anyway, the colonies declare and the war starts.
- The meter is tracked per region as well as overall **(guess)**, so Massachusetts can be boiling while Georgia stays calm.

**After independence:**

- **Americans** must keep the meter high. It is the people backing the war. If it drops low in a region, that region can revolt and go back to the British.
- **British** now have a second meter, **Home Support**: how much the British public backs a long, costly war. Long wars, high losses, new taxes at home, and France joining push it down. If it hits zero, Parliament makes peace and the Americans win.
- So both sides end up fighting the same way: win battles, but also win hearts.

**Tools that move the meters (guess, to be balanced in testing):**

| Action | Who uses it | Effect |
| --- | --- | --- |
| Taxes and laws | British, later Congress | Money now, meter moves |
| Trade deals | Both | Money; good trade calms colonists |
| Smuggling | Colonists | Money, dodges British taxes, raises meter if caught |
| Piracy and privateers | Both | Raid enemy ships for money; hurts enemy trade |
| Sedition (pamphlets, Sons of Liberty, newspapers) | Colonists | Raises meter in a region |
| Propaganda and loyalist clubs | British | Lowers meter in a region |
| Sabotage | Both | Burn supply depots, spike cannons, blow up powder |
| Spies | Both | See enemy armies, steal plans, catch enemy agents |
| Arrests and martial law | British | Stops unrest fast, but raises the meter later |
| Diplomacy | Both | Win allies (France, Spain, Native nations) or keep them out |

## Units

Units follow a simple rock-paper-scissors. Line infantry beats militia in the open. Light troops and riflemen beat line infantry from cover. Cavalry beats anything caught out of formation. Artillery wrecks massed lines but dies if rushed.

| Unit | Side | Role | Notes |
| --- | --- | --- | --- |
| Militia / Minutemen | American | Cheap fodder, defense | Fast to raise, can break and run |
| Continental Line | American | Main battle line | Gets better as the war goes on (veterans, von Steuben drill) |
| Riflemen (Morgan’s) | American | Long-range sniping | Kill officers; slow reload, no bayonets |
| Light Dragoons | Both | Scouting, chasing | Small numbers in this war |
| British Regulars (Redcoats) | British | Main battle line | Best volley fire and bayonet charge |
| Grenadiers | British | Elite shock troops | Expensive |
| Light Infantry | British | Skirmish, flanking | Fights in loose order |
| Hessian Jägers | British | Rifles, scouting | Hired troops |
| Hessian Fusiliers | British | Line infantry | Hired, cost gold not men |
| Highlanders | British | Tough line infantry | Good morale **(guess)** |
| Loyalist Rangers | British | Raiding, local defense | Recruited in loyal regions |
| Native warriors | Either (ally) | Ambush, forests | Only through diplomacy |
| Field artillery (3, 6 pdr) | Both | Support | Needs a crew and horses |
| Siege guns, mortars | Both | Forts and towns | Very slow |
| French Regulars | American (ally) | Line infantry | Only after France joins |
| Ships (frigate, ship of the line) | Both | Campaign map and naval battles | Move armies, blockade ports, fight real-time sea battles **(guess)** |

Every unit has **morale** as well as health **(guess)**. Units that lose morale retreat or rout, like real battles of the time, so flanking and shock matter more than wiping units out.

## Generals

Every army needs a general. Each side has general slots, and more slots open as the war grows or your government grants higher ranks.

- **In the campaign:** appoint, promote, move, or dismiss generals from the campaign screen. Americans need Congress to approve top appointments; the British need London’s approval. Generals can be wounded, killed, captured, or traded in prisoner swaps.
- **In battle:** a general appears on the field. Units near him fight better, rally faster, and follow orders sooner. Losing him hurts the whole army’s morale.
- **In skirmish and historical battles:** pick from historical generals or make your own. Better generals cost more points.
- **Traits and skills:** each general has Command (how many units he leads well), Tactics, Logistics (supply and march speed), and Inspiration (morale), plus traits like “Aggressive”, “Cautious”, “Beloved by militia”, or “Feuds with Congress”. Generals gain experience and new traits from battles.

**Historical generals (first list):**

| American and allied | British and German |
| --- | --- |
| George Washington | Thomas Gage |
| Nathanael Greene | William Howe |
| Daniel Morgan | Henry Clinton |
| Henry Knox (artillery) | Charles Cornwallis |
| Benedict Arnold (can switch sides) | John Burgoyne |
| Horatio Gates | Guy Carleton |
| Anthony Wayne | Banastre Tarleton (cavalry) |
| Francis Marion (raids) | Wilhelm von Knyphausen (Hessian) |
| Marquis de Lafayette (French) | Friedrich von Riedesel (Brunswick) |
| Comte de Rochambeau (French) | Patrick Ferguson (rifles) |

## Unit experience

Units rank up as they fight and drill: **Recruit, Trained, Seasoned, Veteran, Elite**. Each rank raises their skills a little.

| Skill | What it changes |
| --- | --- |
| Aim | Chance to hit |
| Reload | Time between shots |
| Melee | Bayonet and hand-to-hand fighting |
| Discipline | Morale, holding formation under fire |
| Stamina | How long they march and fight before tiring |

- Units gain experience from battles, and also from drilling in camp over the winter (a von Steuben-style drill event can boost the whole Continental Army).
- Replacing losses with new recruits waters down a unit’s experience, so keeping veterans alive matters.
- Elite units can earn a battle honor (a ribbon on their flag) that gives a small permanent bonus **(guess)**.

## Weapons

The weapon a unit carries sets its range, accuracy, reload time, and melee strength. Real numbers come from historical sources, then get scaled for play. **Game rule (guess):** keep the real ratios between weapons (a rifle out-ranges a musket about 2.5 to 1, a musket reloads about 3 times faster than a rifle), but shrink distances to about 2/3 so battles fit on screen.

**Small arms (real figures approximate):**

| Weapon | Used by | Real effective range | Real rate of fire | Bayonet | In-game role |
| --- | --- | --- | --- | --- | --- |
| Brown Bess musket (.75) | British, early Americans | \~80–100 yd | 3–4 shots/min (drilled troops) | Yes | Standard line infantry |
| Charleville musket (.69) | French, Americans (imported) | 80–150 yd | 2–3 shots/min | Yes | Line infantry, a bit more accurate |
| Colonial-made muskets | American militia, Continentals | \~80 yd | 2–3 shots/min | Sometimes | Cheaper, uneven quality |
| Fowling piece (hunting gun) | Militia | \~50–80 yd | 2 shots/min | No | Cheap, weak in melee |
| Pennsylvania long rifle (\~.45) | American riflemen | \~200–300 yd | \~1 shot/min | No | Sniper: picks off officers and gun crews |
| Jäger rifle (\~.60) | Hessian Jägers | \~200 yd | \~1 shot/min | Short sword | Sniper and scout |
| Pattern 1776 rifle (.62) | British light companies | \~200 yd | \~1 shot/min | Yes | Rare skirmisher rifle |
| Ferguson rifle (breech-loader) | Ferguson’s corps | \~100–200 yd | 4–6 shots/min | Yes | Very rare elite skirmisher |
| Cavalry carbine | Dragoons | \~50 yd | 2 shots/min | No | Dismounted fire |
| Pistol | Officers, cavalry | \~20 yd | 1 shot, then melee | No | Close defense |
| Sabre, sword, spontoon, tomahawk | Cavalry, officers, sergeants, Native warriors | Melee | — | — | Charges, hand-to-hand |

**Artillery (real figures approximate):**

| Gun | Real effective range | Ammunition | In-game role |
| --- | --- | --- | --- |
| 3-pounder (“grasshopper”) | \~800 yd | Round shot, canister | Light, keeps up with infantry |
| 6-pounder field gun | \~1,000 yd | Round shot, canister | Main field gun |
| 12-pounder | \~1,000+ yd | Round shot, canister | Heavy field gun, slow |
| Howitzer (5.5–8 in) | \~750 yd | Exploding shell, canister | Fires over walls and hills |
| Mortar (8–13 in) | \~750 yd | Exploding shell | Sieges only |
| 18- and 24-pounder siege guns | \~1,000 yd | Round shot, hot shot | Breaking forts, firing at ships |

Canister (a can of musket balls, like a giant shotgun) is used at short range, roughly the last 300–400 yards **(guess)**.

Sources: [List of infantry weapons in the American Revolution](https://en.wikipedia.org/wiki/List_of_infantry_weapons_in_the_American_Revolution), [Revolutionary War Artillery (National Park Service)](https://www.nps.gov/york/learn/historyculture/revolutionary-war-artillery.htm). Some figures are from general knowledge and will be checked before balancing.

## Unit costs

Every unit costs a different amount, based on its men, weapons, and training.

- **Skirmish and historical battles:** you get a point budget and buy units. Upgrades (better weapons, higher rank, a famous general) cost extra points.
- **Campaign:** a unit costs money and manpower to raise, weapons from your armory to equip, time to train, and money every month to keep (upkeep).

**Example skirmish prices (guess, to be balanced):**

| Unit | Points |
| --- | --- |
| Militia (fowling pieces) | 150 |
| Continental line (muskets) | 400 |
| British regulars (Brown Bess) | 450 |
| Hessian fusiliers | 425 |
| Light infantry | 450 |
| Grenadiers | 600 |
| Riflemen / Jägers | 500 |
| Light dragoons | 550 |
| 6-pounder gun and crew | 500 |
| Each rank up | +15% |
| Famous general | 300–800 |

## Arms, economy, and supply

The goal: you feel in charge of a wartime economy, but you never count muskets one by one. Big decisions are yours; routine work is automatic unless you want to step in.

**Raising an army in the campaign, in four steps:**

1. **Recruit** men: costs money and manpower. Choose volunteers (cheaper, better morale, slow), enlistment bounties (faster, costs more money), or conscription/draft (fast, but lowers the Revolution meter or Home Support).
2. **Arm** them from your **Armory**, which holds stocks of muskets, rifles, cannon, and gunpowder. If the right weapons aren’t in stock, the unit waits or gets lesser weapons (militia with fowling pieces instead of muskets).
3. **Train** them in a camp for a set number of months to reach Trained rank. Rushing them out leaves them as Recruits.
4. **Keep** them: every unit costs money and supplies each month (upkeep).

**Getting weapons into the Armory:**

| Source | Who | How it works |
| --- | --- | --- |
| Build them | Both | Regions with gunsmiths, foundries, and powder mills make a steady trickle each month. Upgrade the buildings for more. |
| Buy them | Both | Order from Europe. Arrives after a few turns by ship; can be lost to blockades and raids. |
| Smuggle them | Americans | Cheaper secret buys (e.g. through French and Dutch islands in the Caribbean), with a risk of being caught. |
| Capture them | Both | Win battles, raid depots, or seize forts (like Fort Ticonderoga’s cannon). |
| Foreign aid | Americans | France and Spain send arms and money as diplomacy improves, even before they openly join. |

**Supply:**

- Armies draw supplies from friendly regions, depots, and wagon trains. A supply line shows on the map.
- Out of supply, armies lose men to hunger and desertion, and morale drops each month. Winter makes it worse.
- Cutting the enemy’s supply lines (raids, blockades, burning depots) is a real way to win.
- Ammunition used in battle comes back out of the army’s supply. An army low on powder fights worse.

**Keeping it fun, not a chore:**

- **Unit templates:** set up “Continental Line regiment” once and the game recruits, arms, and trains it in one click.
- **Auto-replenish:** units refill losses and ammo by themselves when in supply (can be turned off).
- **Advisors** warn you about problems (“Washington’s army runs out of powder in 2 months”) and suggest fixes.
- **One economy screen** shows income, spending, and armory stocks at a glance, with simple sliders for taxes and spending.
- Most of the time a turn should take a couple of minutes, with deeper menus there for players who want them.

## Core game loop

All turns happen on the campaign map, like a turn in Empire: Total War or Colonization. You do everything you want, press End Turn, then the computer sides take theirs. **One turn is one month**, so 1763 to 1783 is about 240 turns.

**Travel time feels real, but shorter.** Armies and ships take as many turns to get somewhere as the real trip would, cut down for gameplay **(guess at the numbers)**:

| Trip | Real life (approx.) | In game |
| --- | --- | --- |
| Army, Boston to New York by road (about 210 miles) | 2 to 3 weeks | 1 turn |
| Army, New York to Philadelphia (about 95 miles) | 1 week | 1 turn, with moves left over |
| Army, Philadelphia to Charleston (about 650 miles) | 6 to 8 weeks | 3 turns |
| Army through wilderness, e.g. to Quebec | Months | 3 to 5 turns, with losses |
| Ship, Boston to Charleston | 1 to 2 weeks | 1 turn |
| Ship, Britain to America | 6 to 10 weeks | 2 to 3 turns |

Roads, rivers, mud season, and winter change speed. Cavalry is faster, artillery and supply wagons slower.

Each turn:

1. **Start of turn:** collect money, recruits, and supplies. Read reports and any historical events that fire.
2. **Govern:** set taxes, pass laws, build, recruit, appoint generals.
3. **Politics and covert work:** diplomacy, trade deals, spies, sabotage, sedition, privateers.
4. **Move:** march armies and sail fleets. Moving into an enemy army or fleet starts a battle.
5. **Battle:** choose “Fight it myself” (real-time) or “Auto-resolve”. Results return to the map right away.
6. **End turn:** the Revolution meter and Home Support update, then the other sides move.

Winter is special **(guess)**: armies outside towns lose men to cold and desertion, like Valley Forge. Most fighting happens spring to fall.

## Campaign map

A 3D map of eastern North America, Quebec down to Georgia, plus small off-map boxes for Britain, France, and the Caribbean **(guess)**. It is split into about 40 regions **(guess)** (for example Massachusetts Bay, New York City, the Hudson Valley, Philadelphia, Charleston).

**Regions.** Each region has a town or city, a loyalty level (Patriot, Neutral, Loyalist), and buildings. Loyalty affects taxes, recruits, and revolts. Holding a region with the wrong loyalty costs troops to keep order.

**Resources (guess):**

| Resource | What it does | Where it comes from |
| --- | --- | --- |
| Money | Pays for troops and buildings | Taxes, trade, foreign loans |
| Manpower | Recruits for new units | Population of friendly regions |
| Supplies | Keeps armies fed and armed | Farms, ports, captured depots |
| Gunpowder | Needed for artillery and big battles | Imports, mills, captured stores |
| War Support | Win or lose meter | Battles, events, choices |

**Government.** Americans manage the Continental Congress: pass resolutions, pick generals, and argue with the states for money. British manage Parliament and the King’s ministers: ask for more troops and money, but each request costs War Support **(guess)**. Generals are characters with traits (Washington, Greene, Howe, Cornwallis, Burgoyne).

**Diplomacy.** Like Civilization: a screen with each nation and Native nation, their attitude toward you, and deal options (alliance, trade, loans, raids, peace). France, Spain, and the Netherlands only join after certain triggers, like a big victory **(guess)**.

**Navy.** Fleets move troops along the coast, blockade ports, escort trade, and hunt privateers. Whoever controls the sea near a port gets supplies through. When fleets meet you can fight the sea battle yourself (see Naval battles) or auto-resolve it.

## Land battles

Land battles play like Ultimate General: Civil War and Gettysburg: a 3D overhead view of a big, real-looking battlefield, where you command brigades and regiments, not single soldiers. You give a unit a goal and it carries it out on its own.

- **Camera:** free overhead camera you can pan, zoom from map view down to the troops, and rotate. A clean map-style view when zoomed far out.
- **Control:** drag to set where a unit goes and which way it faces. Units march, form line, and fire by themselves. You choose when to charge, hold, retreat, or fall back to cover. Generals give nearby units a morale and command bonus; units far from a general act slower.
- **Fog of war:** you only see enemies your units can see. Scouts and cavalry reveal more. Last-known enemy positions show as faded markers.
- **Line of sight and terrain:** hills block sight and give a firing and morale bonus. Woods give cover but break formations. Stone walls, fences, farms, and redoubts are strong points. Rivers slow units; bridges and fords are key spots.
- **Unit stats:** men, morale, condition (tiredness), ammo, and experience. Units that run low on ammo or get tired fight worse. Morale breaks cause retreats and routs.
- **Battlefield detail:** musket smoke that hangs and blocks sight, cannon fire with solid shot and canister, flags, drums and fifes, officer shouts, wounded, and destroyed terrain.
- **Win by:** holding key points when time runs out, or breaking the enemy army. Big battles can run over more than one phase or day.
- **Back to the map:** losses, captured guns, and veteran gains carry over to the campaign.

## Naval battles

Sea battles play like Ultimate Admiral: Age of Sail: a 3D view of sailing ships where wind direction matters.

- **Control:** give each ship or squadron a course and target; the crew handles the sails and guns.
- **Wind:** ships are fast with the wind behind them and slow or stuck sailing into it. Getting the weather gauge (upwind) is a big advantage.
- **Firing:** broadsides from the side of the ship. Choose round shot (hull), chain shot (sails), or grape (crew).
- **Damage:** hull, sails, masts, crew, and fires. Ships can sink, strike their colors, or be boarded and captured.
- **Fog of war and weather:** smoke, rain, and night limit what you can see **(guess)**.
- **Ship types:** sloops, brigs, frigates, ships of the line, privateers, plus coastal forts and gunboats.

## Historical events

Real events are queued on a timeline (Stamp Act, Boston Massacre, Boston Tea Party, Lexington and Concord, Declaration of Independence, Saratoga, French alliance, Valley Forge, Yorktown, and more). Each event checks the state of the game before it fires.

- Events can fire early, late, change, or not happen at all, based on what the player has done. For example, if the British keep taxes low, the Tea Party may never happen. If the Americans lose at Saratoga, France may not join.
- Many events give a choice with different results. Each choice can unlock or cancel later events, so the story branches.
- Historical generals and leaders appear around their real dates, but can die, be captured, or be replaced.

## Auto-resolve

Auto-resolve gives a quick result using a simple score, with a bit of luck. Before you choose, the game shows the odds (for example “Likely victory, 70%”).

Each side’s strength **(guess)** = troop numbers × unit quality × general’s skill × terrain bonus (defender on a hill or in a fort gets more) × supply level, plus a random roll of about 20%.

The winner loses fewer men; the loser retreats and may lose guns and flags. Auto-resolve should be slightly worse than a good player fighting it, so playing battles yourself is rewarded **(guess)**.

## Game modes

| Mode | What it is |
| --- | --- |
| American Campaign | Start in 1763, after the French and Indian War, as loyal colonies. Build the Revolution meter, declare independence, then win the war. Loosely historical: real events show up, but you can change what happens. |
| British Campaign | Same start. Keep the colonies happy, or if they rebel, win them back before Home Support runs out. |
| Historical Battles | Play famous battles on their own with the real armies: Bunker Hill, Long Island, Trenton, Saratoga, Cowpens, Guilford Courthouse, Yorktown **(guess at the list)**. |
| Skirmish | Pick a map, sides, army size, and fight. Good for practice. |

Multiplayer is planned for later, after single player works. We’ll keep it in mind while building so it’s easier to add.

## First prototype

The first goal is a tiny, rough version that proves the two halves work together: **Boston 1775**. Ugly placeholder art is fine. Everything is built in Blueprints, no C++ **(guess)**.

**What’s in it:**

- A small campaign map of eastern Massachusetts with 5 regions: Boston, Charlestown, Cambridge, Lexington, Concord.
- Play as either side. One money resource only. 4 unit types: militia, Continental line, British regulars, one cannon.
- Turns: move armies between regions, recruit, end turn. Simple computer opponent that attacks or defends.
- One real-time battle map (a hill with a redoubt, like Bunker Hill), roughly 6 units per side, with move, volley, charge, and morale.
- Auto-resolve button that uses the formula above.
- Starts in April 1775 with the Revolution meter already past the mark, so the war begins on turn 1. Win by holding Boston after 8 turns.

**Build order:**

- [ ] 1\. Battle first: one soldier model moving and firing on a flat map
- [ ] 2\. Groups of soldiers in formation, select and order them like Sudden Strike
- [ ] 3\. Musket volleys, damage, morale, retreat
- [ ] 4\. The Bunker Hill-style battle map
- [ ] 5\. Campaign map with 5 regions, armies, turns
- [ ] 6\. Link them: armies meeting on the map open the battle, results come back
- [ ] 7\. Auto-resolve
- [ ] 8\. Simple computer opponent

Battle first because it is the hardest and most fun part, so we find problems early **(guess)**.

## Tools

| Tool | Used for |
| --- | --- |
| Unreal Engine 5.9 (Blueprints) | The game itself: maps, battles, menus |
| Tripo | Quick 3D models: soldiers, cannons, buildings, trees **(needs API credits, currently 0)** |
| Blender | Clean up Tripo models, set up skeletons for animation |
| ElevenLabs | Voices (officer orders, narrator), musket and cannon sounds |
| GitHub (RevolutionGame repo) | Saves the project and its history |

**All our own art.** We make every model, animation, and sound ourselves with Tripo, Blender, and ElevenLabs, not from stores. Early on we may use plain blocks or simple shapes as stand-ins while the real models are being made.

## Questions for Mark

All first-round questions are answered (Dec 20). Decisions: turns on the campaign map, one month per turn with realistic travel time, campaign starts 1763, the Revolution and Home Support meters, Ultimate General-style battles, branching historical events, Boston 1775 prototype, all our own art, multiplayer later. New questions will be added here as they come up.
