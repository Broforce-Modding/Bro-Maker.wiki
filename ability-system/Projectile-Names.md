> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

# Projectile Names

The `name` field inside an ability's [[projectile config|Projectile-Config]] accepts the values below. If you give it something that isn't one of these names, the ability falls back to the standard `Bullet` prefab. A value containing `:` isn't checked against these names. It's loaded directly as a game resource name, like `networkobjects:Bullet`.

The same names work for the `projectile` [[variable|Variables]] that sets a bro's primary fire.

## Supported names

| Name | Projectile |
|------|------------|
| `Bullet` | Standard bullet. |
| `Default` | (alias for `Bullet`) |
| `Rambro` | Rambro's rifle bullet. |
| `Rocket` | Standard rocket. |
| `DrunkRocket` | Brommando's wobbling barrage rocket. |
| `ShotgunAdjusted` | Shotgun pellet with an adjusted spread. |
| `ThrowingKnife` | Brade's thrown knife. |
| `ShockWave` | Brade's shockwave bullet. |
| `Turkey` | MacBrover's exploding turkey. |
| `SachelPack` | Satchel charge that sticks to what it hits. |
| `SachelPackSmall` | Smaller satchel charge. |
| `NoisyCricket` | Noisy Cricket blast. |
| `Plasma` | Plasma version of the Noisy Cricket blast. |
| `BroboCop` | Brobocop's Auto 9 bullet. |
| `RocketRemote` | Bro Dredd's steerable remote rocket. |
| `BulletSeeking` | Bro Dredd's seeking rifle bullet. |
| `IndianaBrones` | Indiana Brones's revolver bullet. |
| `Shotgun` | Ash Brolliams's shotgun pellet. |
| `ShotgunFlame` | Incendiary dragon's breath shotgun round. |
| `Machete` | Brochete's thrown machete. |
| `MacheteSpray` | Machete thrown by Brochete's flurry special. |
| `KnifeSpray` | Knife thrown by Lee Broxmas's spray special. |
| `TimeBro` | Time Bro Van Damme's bullet. |
| `BroniversalSoldier` | Broniversal Soldier's bullet. |
| `GrenadeSticky` | Bronnar Jensen's sticky grenade round. |
| `Sniper` | Dirty Brory's sniper bullet. |
| `Boomerang` | Bro Max's returning boomerang. |
| `Silence` | Double Bro Seven's silenced pistol bullet. |
| `PredabroCanon` | The Brodator's shoulder cannon bolt. |
| `Spear` | The Brodator's thrown spear. |
| `SpearCharged` | The Brodator's fully charged thrown spear. |
| `Vomit` | Brondle Fly's acid vomit. |
| `Sword` | Bro Heart's thrown sword. |
| `Arrow` | Scorpion Bro's arrow. |
| `Stake` | Broffy's thrown stake. |
| `DemolitionBomb` | Demolition Bro's bomb. |
| `RocketBig` | Tank Bro's tank rocket. |
| `RocketHuge` | Larger tank rocket. |
| `ShellHeavy` | Tank Bro's heavy tank shell. |
| `ShellMedium` | Mook artillery truck shell. |
| `ShellHeavyEvil` | Heavy enemy tank shell. |
| `Huge` | Armored mook's rifle bullet. |
| `MookMiniGun` | Mook minigun bullet. |
| `RocketSeeking` | Mook bazooka's seeking rocket. |
| `RocketSeekingBig` | Larger seeking rocket fired by tanks. |
| `Airstrike` | Rocket called down by an airstrike. |
| `BabyDog` | Hell dog egg that hatches on impact. |
| `SlimeVomit` | Falling slime drop. |
| `FireBall` | Satan's fireball. |
| `FireBallBombardment` | Fireball used in a bombardment attack. |
| `WarlockPortalGuided` | Homing projectile from a warlock's portal. |
| `FlameThrower1` | First flamethrower flame stage. |
| `FlameThrower2` | Second flamethrower flame stage. |
| `FlameThrower3` | Third flamethrower flame stage. |

Some abilities fire [[a projectile of one specific bro|Projectile-Config#fields]], which has no entry here, and their pages say so.
