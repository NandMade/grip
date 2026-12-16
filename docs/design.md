# Grip: Game Design Document

This document collects Grip's mechanics as they are described. It records design intent only; anything not yet decided goes under **Open questions** rather than being filled in.

## Overview

Grip is a 4X civilization simulator whose mechanics aim to be hyper-realistic. It deliberately bucks the conventions of the genre, primarily those of Sid Meier's *Civilization* franchise and *Humankind*.

The game is **turn-based**. One turn is one month.

## Mechanics

### Meme Tree

The traditional "tech tree" is replaced with a radial **meme tree**.

A **meme** is a piece of knowledge. It could be as simple as how to build a fire, or as advanced as knitting or rocketry. (Fire is only an illustration of scope; the simulation will not be *that* detailed.)

#### Memes are local, not global

- Instead of technologies being global, abstract knowledge, memes arise in specific settlements and have to spread from there.
- Because memes are localized, another settlement can only benefit from a meme once it has spread there.
- Capturing a settlement therefore gives you more than control over its resources: it also gives you access to its knowledge.

#### How memes arise

Memes do not arrive through a simple choice by the player. Whether a meme arises in a given place depends on factors such as:

- the settlement's environment
- available raw materials
- other existing memes (some memes are prerequisites for others)
- the sorts of economic and cultural activity in the settlement

- **Leisure time** determines the rate at which *philosophical* and *basic research* memes arise (not all types of memes). Leisure time is a byproduct of productivity: a settlement with a comfortable resource surplus implicitly supplies leisure time to some segment of its population.
- **Other memes** arise based on the kinds of economic, military and other activity in your polity, and the kinds of actions you take as leader. For example, aggressive military campaigns increase the generation rate of military memes.

**Root meme:** *Tribalism* is the root meme and is automatically present in every starting settlement.

#### How memes spread

- Memes travel between settlements through **trade** (organic or state-run). Later in the game they also spread through **broadcast communication**.
- Each meme has an **intrinsic spread strength** that depends on its complexity. *General relativity* spreads very slowly compared to *abolitionism*.
- The intrinsic spread rate is modified by:
  - the **language barrier** (see below)
  - **quarantines**
  - the **amount of trade** going back and forth
  - **mass media** infrastructure
  - the presence of **armies** carrying those memes in the neighborhood
  - **government policies** toward the meme
  - an **attractiveness factor per class** (usually 1, but certain memes spread more easily within certain classes)
  - **player actions**

- **Within a settlement**, adoption changes the same way memes spread between settlements, but without the lag and bottlenecks of infrastructure or language barriers.
- **Favored memes:** memes the government favors spread more strongly, as people who want to be part of the ruling class adopt them.
- **Buildings that spread memes:**
  - **Public schools** are one of the most powerful ways to indoctrinate your population toward government-favored memes. **Public universities** do so to a lesser extent. **Academies** are an early form of university.
  - A **Public Forum** increases the rate at which existing antagonistic memes shift percentages within a settlement, and the rate at which existing non-antagonistic memes are adopted within it.
  - **Print and broadcast media** facilities also affect meme spread.

##### Language barrier

- Spread is slower between settlements with different languages, by as much as 50%, depending on how similar the languages are.
- The barrier goes down with memes like *lingua franca*, *printing press* and *movable type* (representing the one-and-done nature of translating a treatise).
- If your national language becomes a lingua franca because your civilization dominates a large territory, settlements outside your polity start speaking your language, completely eliminating the language barrier penalty.

#### Adoption and antagonistic memes

- Antagonistic memes are represented as the percentage of each class (and of the total population) of a settlement or army that holds each one.
- Each meme's share of the pie changes based on intrinsic spread, class affinity, buildings that encourage the exchange of ideas (like a Forum), government policies and favored memes.

#### Meme loss

A settlement can lose a meme if the meme is held by only a small portion of the population and either:

- a depopulation event happens, or
- an antagonistic meme finally squelches it.

#### Capturing knowledge

When you capture a settlement, its memes still have to spread to your other settlements, unless you transfer population through slavery or forced relocation (see Player actions).

#### Meme visibility

How much you know about which memes exist where depends on:

- the memes you've chosen to favor
- language barriers
- traffic between settlements
- army presence
- communication routes
- infrastructure such as telephone networks, radio stations and spy networks

#### Meme branches

Broad topics form **branches** of the radial tree. Moving further away from the central node gives more sophisticated options, and a branch can split in different directions.

> Example: the *military engineering* branch is an extremely broad topic. Further from the central node it allows more sophisticated siege equipment, fortifications and logistics options, and it branches in different directions (e.g. sapping vs. siege engines vs. infrastructure).

#### Language memes

- Languages are just another meme, but one that exists from the very beginning of the game and belongs to each polity.
- Language memes spread like any other meme, reflecting trade and interactions between neighboring settlements.
- Like other memes, a language can be encouraged or discouraged, except that your culture's native language can't be discouraged.
- Languages don't split or diverge into new languages (at least in the first iteration of the design).

#### Political and religious memes

- Some memes represent **political ideals**. Having a government that is in alignment with your population's political ideals decreases dissidence.
- Some memes represent **religious ideas**. Having policies consistent with those religious ideals decreases dissidence.

### Government (Grip)

This may be the most defining mechanic of the entire game, and it is where the name comes from.

Most civilization and grand strategy games treat government as a global parameter that gives a global stat boost or unlocks certain policies, and treat external threats as the main challenge to expansion and survival. In Grip, the biggest challenge is simply **maintaining control over your empire** and getting your populations to do the things you need them to do in order to succeed.

#### Dissidence

**Dissidence** is subversive activity resulting from low satisfaction. When satisfaction is low:

- rebellion is more likely,
- subversive memes (contrary to government policy) spread, and
- economic productivity takes a hit.

Settlements don't have morale. **Morale** applies only to armies and army units (see Combat).

#### Internal threats

- Internal factions are always a threat to your rule. Settlements can splinter off and form their own kingdom, empire, republic, or other polity.
- A **faction** is just another polity.
- **Splitting** happens when satisfaction is low, legitimacy is low, and the dissatisfied population is large enough for a split to have a plausible chance of success (the new polity would have enough manpower and military equipment to put up a fight).

#### Legitimacy

Legitimacy combines:

- how well government-favored memes align with the population's favored memes, and
- how effective your rule is (your **leadership competence**): military victories, and a superior economy, health and public safety compared to neighboring polities.

How much neighboring polities' relative prosperity, health and public safety affect your legitimacy depends on communication and trade infrastructure. Early on, only immediate neighbors have an effect.
- Even in territory that technically "belongs" to you, bandits, dissidents and independent-minded people can gather and form settlements that you may initially know nothing about.

#### Imperfect obedience and information

- Your population (settlements, armies) does not just do whatever you tell it to do.
- **Non-compliance** can mean ignoring an order completely or fulfilling it only partially, such as marching a shorter distance than ordered, or carrying out an army action less effectively or more slowly.
- You do not always have perfect, real-time knowledge of what is going on in far-flung or deeply rural regions of your domain. Information travels along trade, supply and communication routes at the speed of the available infrastructure (see Establish communication route).

#### Compliance and dissatisfaction

Political memes and a population's **confidence in secession** (how likely a settlement or group of settlements thinks a successful secession would be) determine how compliant it is with particular decrees and orders you issue, and how dissatisfied those orders make it.

**Obedience** is a function of power structure, relevant memes and satisfaction. At high satisfaction, people may do what you say simply because they like you, not because they are obliged to.

> Example: a population where communist political memes have taken hold and confidence in secession is low will comply with almost anything you command, and its dissatisfaction will rise less than the same command issued to a population with republican memes and high confidence in secession.

#### Antagonistic memes

Some memes are antagonistic. Feudalism and other power-structure/political memes are generally antagonistic to one another. A meme like "cottage industry" might reach 95% adoption in a settlement, but memes like "collective ownership" and "private property rights" (and other mutually antagonistic memes) compete with each other for adoption in any given settlement.

#### Power structures and policies

- What other games call government forms are better described as **power structures**: autocratic, oligarchic, monarchic, constitutional monarchic, theocratic, republican and democratic.
- On top of a power structure, the player selects **policies** (such as a tax policy or a redistributionist policy).
- The power structure dictates:
  - the number of memes in a particular category that you can favor,
  - the likelihood that your actions will be resisted,
  - satisfaction, and
  - economic productivity.
- **Suppression policies** such as *censorship*, *martial law* and *political imprisonment* are how you discourage a specific meme. All of them lower satisfaction and productivity, and some may not be available depending on your power structure.
- In general, the more economic activity a set of power structures and policies provides, the less direct control you have over your polity.

#### What limits your actions

Your officially adopted form of government, plus the distribution of memes across your domain, plus the satisfaction of your populace, practically limit the kinds of actions you can take and how you can take them.

### Control

Grip is all about maintaining control over an increasingly unwieldy empire. Outright conquest is just one way of asserting control over neighboring polities.

#### Ways to gain control over neighbors

- **Intimidation:** a neighboring polity might be cowed into submission simply because you have a vastly larger military.
- **Client states:** acquired by offering protection, or some other incentive, such as the spread of valuable memes or valuable resources.
- **Defection:** settlements with similar political and religious memes and similar languages resonate. Sympathetic settlements might simply defect to your polity if your leadership is competent, or away from it if your leadership is incompetent.
  - **Leadership competence** comes from military victories (successful defense or offense), economic prosperity and population satisfaction. It is the same thing as the effectiveness-of-rule part of legitimacy (see Government).
  - Competence is judged for the polity as a whole. The bigger the contrast in competence between the polities of neighboring settlements, the more likely one of those settlements is to defect.
- **Hostages:** you can take hostages from a defeated foe to encourage compliance without having to babysit them militarily.

#### Visibility through sympathy

Sympathetic settlements (sharing a language, religious memes or political memes) give you some visibility into what's going on in neighboring polities.

#### Levels of control over your own settlements

- A settlement can be under a **military government** while it is being assimilated, and then a **civilian government** after assimilation.
- A settlement can be granted **citizenship**: increased meme spread from that settlement, and increased satisfaction, productivity and legitimacy, at the expense of control and obedience.
  - Lower-class people who hold the *citizenship* meme and have been granted citizenship are called **plebeians**.

### Resources and logistics

- Goods and resources are **not global**. Using them to build, make or supply anything requires transporting them to where they're needed. For example, to pay a professional army you have to move the gold, salt, etc. to it.
- Because resources are local, a settlement can keep growing with no local farming at all, for example by importing food from another part of your domain.
- This happens automatically as your people find opportunities for enrichment. Your people create their own trade routes, including with other polities if at peace and not blockaded, which increases their wealth and lets you extract more taxes from them.
- Government routes can be one-way, to subsidize the growth of a settlement.
- **Transport methods** range from walking with a backpack, to pushing or pulling a hand cart, to driving an animal-powered cart, and on up from there. Each method's prerequisite memes affect the speed and/or volume of goods a given trade route can move in a given amount of time.
- **Currency is local** too, until the *electronic banking* meme is unlocked.
- Some resources are perishable.

### Natural resources

- Raw natural resources are realistically distributed on the map.
- **Climate and crops:** climate dictates which crops can be grown until the *greenhouse* meme is unlocked. Greenhouses allow crops to be grown in inhospitable climates, at significantly reduced productivity.
- **Mineral deposits** come in different types and qualities. The lower the quality of a deposit, one or both of these happen:
  - the deposit is unexploitable unless certain memes are present in the settlement (representing the mechanical, chemical and electrical techniques required to exploit certain kinds of ore), or
  - it is exploitable, but at a lower yield.
- **Size and depletion:** deposits come in different sizes and deplete more or less slowly.
- **Discovery:** deposits have to be discovered first. *Prospecting* memes unlock the ability to locate certain kinds of deposits.
- **Rarity:** deposit frequency reflects real-world rarity. In the early game, tin is hard to come by, and copper less so.
- **Transport capabilities depend on memes:** transporting liquids at all requires *pottery* at minimum. *Barrels* and *crates* make resource pickup and delivery more efficient.
- **Substitution:** certain resources are substitutable. Clothing can be made from any plant or animal fiber resource, and some structures can be built with either wood or stone.
  - Substitutes differ in quality, and may differ in other ways too. For example, cotton and linen clothing are more of a luxury, whereas wool clothing is more insulating.
  - Stone structures are significantly more durable and flame resistant than wood. For non-defensive structures in settlements, this is mainly reflected in maintenance costs.
  - Armies can suffer terrible attrition if they aren't properly equipped for the weather or climate. An army is equipped for cold climates if it has warm clothes protecting the whole body and extremities. Warm clothing can come from wool or fur, and in the modern era *synthetic fibers* unlock synthetic cold-weather gear. That is essentially the only climate/weather equipment requirement.

### Seasons, weather, agriculture and food preservation

- **Weather model (kept simple):**
  - The further from the equator, the more extreme the temperature swings across the year.
  - Nearby bodies of water reduce seasonal fluctuation.
  - On top of that, temperature follows a pseudo-random walk, with limits on how far it can move in a month (it can't swing from +80 to -10 in a single month).
- **Crop failure** can be caused by late frost in the spring, less often by early frost in the fall, and by pests and diseases.
- Not all crops are produced in every season, and not every crop will succeed (crop failure).
- At temperate latitudes, a polity has to produce a surplus of non-perishable or preserved foods to make it to the next harvest.
- There is a whole **food preservation** meme subtree and a whole **agriculture** meme subtree.
- Soils can become depleted. Various agricultural memes unlock soil remediation techniques and sustainable horticulture methods.
- **Starvation (kept simple):** people start to starve when a settlement's food runs out. (Rationing and gradual malnutrition are deliberately not modeled.)
- Once food runs out, deaths rise exponentially until the two-month mark (two turns), by which point pretty much everyone is dead.
- How people respond to starvation depends on its cause:
  - **Siege:** people can't escape, and unrest wouldn't change anything.
  - **Mismanagement or crop failure:** people start to migrate and may agitate.
    - Migrants go to neighboring settlements that have food. If no neighboring settlement has food either, they die.
- Trade routes and supply routes can compensate for crop failure, provided the food being transported is stable enough to survive the journey.

### Player actions

Most of these actions come in different flavors depending on government policies and memes.

#### Memes

- **Patronize/subsidize a meme:** allot any resource or collection of resources as an ongoing subsidy for a particular meme in a particular settlement. The meme then spreads significantly faster than normal. This is the lever for encouraging a specific, arbitrary meme to spread from one settlement to another.
- **Suppression policies:** to discourage a specific meme, adopt suppression policies (see Power structures and policies).
- **Offer economic incentives to relocate:** encourage people to move, including to found a new settlement (see Founding settlements).
- **Forced relocation:** move population between settlements (carrying their memes). Can be performed at any time, provided you have the right power structure, sufficient obedience and the required meme.
- **Attract talent:** increases the spread of a meme or meme category from neighboring polities, if borders are open.

#### Construction

- **Construct infrastructure/buildings within settlements:** options depend on local memes.
- **Construct infrastructure between settlements:** requires the *civil service* meme if you don't want to use an army to build roads. Depending on infrastructure type, requires the *canals*, *railroads*, *highways* or *electricity* meme.

#### Raising forces

- **Raise warbands:** requires the *tribalism* meme (the root meme, automatically present in every starting settlement). Warbands are completely unpaid and automatically dissolve if loot is not forthcoming.
- **Raise levies:** requires the *feudalism* meme in that settlement. Feudalism is an alternative to warbands: once it takes hold, levies must be raised instead of warbands. Levies don't depend on successful looting, but can only be in the field unpaid for six months (a simplification), beyond which they have to be paid. Unpaid levies past that point automatically disband.
- **Raise professional armies:** requires the *professional armies* meme in that settlement.
- **Hire mercenaries:** mercenaries can only be paid in precious metals, currency or plunder. They cause trouble when they aren't employed, so you either have to keep employing them or crush them.
  - **Sources:** mercenaries can be hired from neighboring polities, arise from the disbanding of professional soldiers, or assemble organically during hard economic times.
  - **Trouble:** unemployed mercenaries cause dissatisfaction in their neighborhood, representing their bad and sometimes rapacious behavior. If they smell blood in the water (your rule is weak: your army is small and your coffers are well endowed), they might even take over a settlement. A settlement captured by mercenaries becomes an independent polity.

#### Resources and economy

- **Move polity resources:** transport goods to where they're used (see Resources and logistics).
- **Establish supply/trade route:** like moving resources, but happens automatically on a recurring basis. A single route can carry goods in both directions. Unlike the trade routes your people create on their own, a government trade route lets you directly increase government resources (if it makes enough to pay the traders involved) and keep your armies supplied.
- **Establish communication route:** trade and supply routes automatically carry information at the speed of the available infrastructure (or lack of it). When you need information without spending resources on an otherwise empty trade or supply route, or you want more speed, a communication route is the go-to.
  - A communication route originating from an army or army unit is called a **scouting party**.
- **Raise one-time tax**
- **Establish recurring tax**
- **Liberate slaves:** see Slavery.
- **Distribute government resources:** transfer government resources to private citizens to reward loyalty or satiate discontent.
- **Seize private resources:** a less legitimate form of taxation that causes more dissatisfaction.

#### Army orders

- **March to location**
- **Encamp:** requires the *encampment* meme.
- **Dig in:** requires the *earthwork* meme. For taking a defensive position in an engagement, not for permanent or semi-permanent encampment.
- **Garrison a settlement**
- **Build road:** requires the *stone roads* meme or the *marsh roads* meme, depending on terrain. Roads increase the speed of army and trade travel, and slightly increase trade route volume.
- **Build fort:** requires the *fortification* meme.
- **Repress dissidents:** select certain religious or political memes and shift their balance in a settlement, at the cost of increased dissatisfaction.
- **Disband:** increases satisfaction for warbands and levies; decreases satisfaction for professional armies.
- **Toggle raiding/foraging posture:** when on, the army collects resources but is more vulnerable when defending. When off, there is no defense penalty.
- **Train:** increases veterancy over time, up to a point, but the army is more vulnerable defensively while training. Training can never replace real combat experience.
- **Bombard/sap:** bombarding requires siege engines, which require memes further along the siege engines direction of the *military engineering* branch to construct. Sapping requires progress along the sapping direction of the *military engineering* branch.
- **Besiege:** cut off all routes to and from the settlement. Causes attrition on both sides unless the besieging army is well supplied.
- **Create detachment:** break off a chunk of an army into a smaller army.
- **Absorb detachment:** the opposite of creating a detachment.
- **Purge:** armies have their own political and religious memes, which can make them disobedient depending on the memes officially adopted by the government. Purging addresses this but reduces veterancy dramatically.

#### How actions are carried out

- Taxes and expenditures can be **in kind**, not just in currency (but beware: some resources are perishable).
- You can use **pure force** to make your people work on projects, although they still need to be fed, clothed and housed.
- If you have enough good will from high satisfaction, some people will **volunteer**.

### Administration and direct control

- **Moving the administration:** you can move your administration around the polity to temporarily gain more direct control over settlements in a region.
- **Reach-extending memes:** certain memes, like *absolutism*, exist purely to extend the reach of your direct control.
- **Democratic and free-market memes:** the more democratic and free-market memes take root in your polity, the more prosperous it becomes, but settlements also become more resistant to your interference. Adopting those memes as official government policy disables certain player actions in exchange for an additional prosperity boost.
- **Democratic and republican memes are high risk, high reward:** significant increases in satisfaction and prosperity come with the risk of being voted out of office. That makes you a **minority leader**, which further limits the actions you can take.

#### Elections

- Elections occur periodically, involving multiple parties that represent the different competing political and religious memes present throughout your polity.
- **Election frequency** can be adjusted. More frequent elections raise satisfaction but force you to defend your seat more often.
- Even in a democracy or republic, **enfranchisement** can differ: upper class only, upper and middle class, or all three classes.
- You win elections by adopting the most popular memes as official government policy. This is sometimes bad, because those memes might have bad consequences (e.g. *collective ownership*).

- **Regaining office:** you get back into office when the majority party becomes unpopular. That can happen without you doing anything, as memes spread to align more with your party's platform, or because you sabotage the current administration.
  - Voters blame the party in power for everything, even what it isn't responsible for. So a minority leader's job is to sabotage the administration as much as possible, without causing so much damage that the country is ruined by the time they regain power.

#### Multiculturalism

- The *multiculturalism* meme increases satisfaction and decreases conflict between and within settlements that have a lot of conflicting memes, but it also nerfs your ability to promote or discourage meme spread.
- So you could essentially become hostage to your own population's preferred memes.

### Founding settlements

#### Organic founding

Settlements spring up automatically when:

- your people seek opportunities to shape their own destiny,
- existing settlements become overcrowded relative to their infrastructure, or
- resources in a settlement become scarce.

For this reason, early-game growth is mostly horizontal.

#### Steering settlement creation

The player can steer, and even force, the creation of a settlement:

- **Forced population transfer:** potentially a very large hit to satisfaction, especially if the origin settlement was well supplied (see Forced relocation under Player actions).
- **Economic incentives to relocate:** incentives can take the form of any resource.
- **Organic growth of strategic nodes:**
  - A **permanent fort** can turn into a fortified settlement the longer it's garrisoned, as people make a living serving the soldiers stationed there.
  - **Inns and mount-changing stations** can be added to a road to speed up messengers and trade routes. One of those stations can grow into a settlement as more and more weary travelers use it as a way station.
  - **Resource extraction operations** can attract people looking to serve and supply miners, oil rig workers, etc.
  - Each turn, a strategic node has a small but non-zero chance of becoming a settlement, reduced by the proximity of existing settlements.

### Characters

**Generals** and **governors** exist as characters in the game. Spies can assassinate them (see Espionage). (Other politicians are axed for now; they don't add anything.)

The player assigns generals to any army and governors to any settlement.

#### Generals

- Generals buff their army's morale, defense, attack and **maneuver** (how quickly the army adapts to changing battlefield conditions; essentially, formation-dependent units perform better).
- **Origin:** a general appears when you raise an army and your officer pool has no generals, or comes from a **military academy**.
- **Quality** is a function of overall army veterancy. Military academies ensure a minimum level of competence, and veterancy boosts it from there.
- **Loyalty:** generals have their own loyalty. A poorly cared for army can become more loyal to its general than to its nation, which lets the general go rogue.

#### Governors

- Governors buff or debuff a settlement's building construction, infrastructure construction (by civil servants), taxation, the spread of certain memes, and defensive posture.
- **Origin:** a governor appears when a settlement reaches 5,000 people, or comes from a **civil service academy**.
- **Quality:** civil service academies ensure a certain degree of competence, boosted by certain memes.
- **Loyalty:** governors have loyalty, but it only affects whether they surrender earlier or later in a siege.

### Espionage

#### Recruiting spies

- Spies don't require a particular building, although a **spy agency** can later improve their effectiveness.
- Memes don't unlock spies, but they unlock certain **spy actions**.

#### Spy networks

- Spies don't start relaying information instantly. It takes time to build up a **network**.
- The more currency you budget for a network, the faster it's built. Local sympathy with your government's favored memes also speeds it up.
- You specify a spy's **goals**. The more goals, the larger the network needed, and the larger the network, the more likely the spy is to get caught.

#### Counter-espionage

- Enemy spies can be caught, and a caught spy has a chance of turning against their owner.
- You can assign a spy to **counter-espionage**. You choose which areas to focus on (for example, protecting valuable scientific memes). The more areas, the more expensive it is.

#### Spy actions

Spies can:

- cause **technological memes** to spread from any distance back to a settlement you designate
- **steal** highly valuable resources
- **blackmail** rival leaders (if the rival is a democracy)
- **assassinate** important people like governors and generals
- later on, make extremely rare memes (like *nuclear physics*) disappear from a settlement through assassination
- **encourage dissident memes** and **raise guerrilla units**

Once their network is built, spies also automatically report:

- the locations of armies in their neighborhood
- the memes present in the settlement they are assigned to
- the buildings in that settlement

### Equipping armies

Equipping armies is one of the big logistics problems in the game.

- **Warbands and levies** (under tribalism and feudalism) equip themselves with arms and armor of varying quality from privately held stocks. You can always supply them with better equipment, which returns to the state/polity when they disband.
- **Mercenaries** work similarly (see Hire mercenaries under Player actions).
- **Professional soldiers**, recruited from the civilian population, get all of their equipment from the state.
- Upgrading equipment means seeing to its manufacture and its transportation to the units that need it.

### Combat

#### Map

The map is continuous rather than divided into hexes.

#### Veterancy

- Units have a veterancy level that has a big impact on their offensive and defensive combat performance and on their morale.
- Green troops are more likely to break and suffer catastrophic losses.

#### Morale

Morale exists only for armies and army units. It is a function of the outcome of past battles, veterancy, confidence in your overall leadership, and the progress of the current battle.

#### Equipment, formations and tactics

Equipment is even more consequential than veterancy.

- Weapons come with memes and unlock formations. For example, the *sarissa* comes with the *phalanx* meme, and troops equipped with it can maneuver as a phalanx.
- Veterancy has a big impact on the efficacy of formation-dependent tactics.
- The direction a unit is facing matters for formation-dependent tactics.
- Other examples of formation-based tactics: maniples, shield walls, pike walls and ranked firing.
- **Mixed equipment** within a unit can also unlock tactics:
  - Bows/slings and non-directional weapons can unlock the **box formation**, whose efficacy also depends on veterancy.
  - Early firearms and pikes unlock **pike and shot** formations.

#### Weapons

- Besides unlocking formations and tactics, weapons determine a unit's **attack value** and **range**.
- Melee has range zero. Everything else is some kind of missile weapon, small arms, siege engine, tank or artillery piece.
- Weapons whose attack values are similar to the opponent's armor defense values result in slow losses and drawn-out battles.

#### Armor and mounts

- The quality and type of armor affect casualties and mobility during battle rounds.
- Mounts increase mobility, but mounted troops require four times the food supplies when pasture is unavailable.

### Classes

- Classes are the economic strata: **lower class**, **middle class** and **upper class**.
- Different classes favor different memes and have different levels of satisfaction and loyalty.
- Your practical available manpower for military recruitment depends on how loyal each class is.
- Keeping plebeians (lower-class citizens) happy makes them trustworthy soldiers, but earning their loyalty could drain the treasury.

### Slavery

Slavery is a big part of the game, modeled as part of the historical simulation.

- **Legality:** slavery is allowed by default, and only disallowed once the *equality* and *abolitionism* memes reach critical mass in your polity.
- **Acquisition:** slaves are bought through trade or captured in war. This gives an immediate manpower boost at the cost of additional resource consumption (just like population).
- **Productivity and satisfaction:** slaves are inherently more discontent and less productive than free members of your population.
- **Movement:** slaves can be moved around like other resources, even though they count toward your population.
- **Memes that affect slaves:**
  - *Jubilee* (a Hebrew religious meme) converts slave resources into members of your population who operate at full productivity.
  - *Slave protections* (a Hebrew religious meme) makes slaves more content but lowers their productivity.
- **Effect on your population's satisfaction:** slaves have the largest impact on your population's satisfaction until abolition comes along, at which point that dynamic inverts.
  - Before abolition, the presence of slaves *increases* the satisfaction of free people.
  - The larger the proportion of your population that holds the *abolitionism* meme, the more discontent slave presence makes them.
- **Liberate slaves (player action):** can be done before abolition takes hold. It instantly converts slave resources into regular, more productive members of your population, but causes a massive, immediate hit to satisfaction in the settlement.

### Infrastructure and waterways

#### Infrastructure types

Infrastructure types include stone roads, canals, railroads, high-speed rail and highways (each unlocked by its own meme; see Player actions).

#### Waterways

- Waterways are absolutely critical for most of the game.
- Rivers, lakes, inland seas and oceans allow early bulk transportation of goods.
- Rivers also provide hydro power for mills and electric dams.

### Victory conditions

Victory is defined by the proportion of the world's population, wealth and military force your polity represents:

| Goal | Share | Game length |
| --- | --- | --- |
| Hegemon | 20% | Shorter game |
| Global superpower | 40% | Longer game |
| Global Empire | 60% | Really long game |
| World domination | 100% | A real challenge |

### Losing all settlements (exile)

Losing control of all your settlements doesn't end the game. You become an **exiled** prince, king or president, and must appeal to other polities for support in reclaiming or liberating your territory. That's impossible if it isn't in the interest of any of those polities.

### Proposed mechanics (not yet decided)

These follow from the pattern in the mechanics above: nothing in Grip is global or instant. Knowledge, goods, loyalty and information all live in specific places and have to travel, and every order is filtered through what the local population believes. Daniel liked these as proposals; their details are not decided.

- **Disease and plague:** diseases spread along trade routes like memes. Medicine and sanitation memes form a subtree, and famine weakens resistance.
- **Migration as a general system:** people move not only from starvation but for prosperity, persecution and war, carrying their language and religious memes with them.
- **Succession crises:** the death of a ruler is a natural moment of weakness when factions test your grip.
- **Taxation as logistics:** wealth is local and has to be moved, so collecting tax is itself a logistics job, and heavy extraction costs satisfaction.

## Open questions

These are gaps in the current description, listed so they can be decided later. None of them are decisions.

### Meme Tree

- **Radial layout:** Distance from the central node means sophistication within a branch. Which top-level branches exist, and can branches connect or share prerequisites across each other?

### Government (Grip)

- **Splintering:** Can the player see a split coming, and can a split-off polity be won back other than by conquest?
- **Hidden settlements:** How are bandit and dissident settlements discovered, and what can the player do about them once found?
- **Armies:** Armies carry their own political and religious memes and have morale. Do they also have loyalty separate from their home settlements, and how do their memes change over time?

### Resources and logistics

- **Transport risk:** Can goods in transit be intercepted, raided or lost?
- **Perishability:** Which resources perish, and how fast?
- **Private vs. government resources:** How are the two pools tracked, and where do government resources physically sit?

### Player actions

- **Attract talent:** What counts as "open borders", and is it a diplomatic agreement or a policy?
- **Force vs. volunteers:** How does the game pick between taxed, forced and volunteer labor? Is it a per-project choice?

### Seasons, weather, agriculture and food preservation

- **Precipitation:** Does the weather model include rainfall or drought, or only temperature?
- **Latitude:** How do seasons and growing periods differ outside temperate latitudes (tropical, arid, polar)?
- **Storage:** Do preserved foods still decay slowly, and do they need storage buildings or other infrastructure?
- **Soil depletion:** How fast does soil deplete, and is depletion visible to the player?

### Control

- **Language memes:** How do multiple languages coexist in one settlement?
- **Leadership competence:** How quickly does competence change after a victory, defeat or economic shift?
- **Client states:** What do client states owe you (tribute, troops, meme alignment), and how can the relationship end?
- **Intimidation:** Is submission through military size automatic, a diplomatic action, or a choice made by the other polity's simulation?
- **Hostages:** Who are hostages (rulers' family, notables), what happens if the foe breaks compliance, and do hostages carry memes?
- **Assimilation:** What drives assimilation and how long does it take? What changes under military vs. civilian government?
- **Citizenship:** Does granting citizenship require the *citizenship* meme in the settlement, and are there other prerequisites?

### Administration, direct control and exile

- **Moving the administration:** What does moving it cost, how long does it take, and what happens to regions it moves away from?
- **Disabled actions:** Which player actions does each democratic or free-market policy disable?
- **Sabotage:** What concrete actions does a minority leader have to sabotage the administration?
- **Exile:** What can an exiled leader still do besides appealing to other polities, and what do those polities get in return for helping?

### Infrastructure and waterways

- **Infrastructure:** What does each infrastructure type do differently (speed, capacity, cost, terrain)? Do waterways need memes (boats, ships) to use?

### Equipping armies and classes

- **Equipment quality:** How is equipment quality modeled (tiers, per-item stats), and how does it affect combat?
- **Private stocks:** How are privately held arms tracked, and can the state seize or buy them?
- **Classes:** Can a settlement contain all three classes at once, and what moves people between classes?
- **Loyalty and manpower:** How does a class's loyalty translate into available recruits, and what happens if you recruit from a disloyal class?

### Combat

- **Battle resolution:** Battles happen in rounds. How long is a round? Leaning toward automatic resolution to keep the focus on grand strategy and logistics, with manual battles possibly in a later iteration (not decided).
- **Continuous map:** How are movement, positioning, facing and terrain represented without hexes?
- **Attack vs. armor:** What happens when attack is much higher or much lower than armor (fast losses, no damage at all)?
- **Formations:** Does a formation have to be chosen by the player, or does a unit use the best formation it has unlocked automatically?
- **Veterancy:** How many veterancy levels are there, and how does combat experience raise veterancy beyond what training allows?
- **Weapon memes:** Do weapons always come with a meme (as the sarissa comes with *phalanx*), or can a settlement produce a weapon it lacks the meme to use well?

### Slavery

- **Critical mass:** What adoption level of *equality* and *abolitionism* counts as critical mass, and what happens to existing slaves when slavery becomes disallowed?
- **Unrest:** Can slaves revolt or flee, and do they carry their own memes and language?

### Espionage


### Founding settlements

- **Relocation incentives:** Can incentives target a specific location, such as a strategic node?
- **Way stations:** Are inns and mount-changing stations a separate construction action, and which memes do they require?
