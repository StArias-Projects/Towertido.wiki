# Towertido GDD
## Description

- **Genre**: Tower Defense
- **Game Modes**: Single Player
- **Platforms**: PC - Keyboard + Mouse
- **Programming Language**: JavaScript

Developed by ***GameLovers***

[Óscar Fernández Romano](https://github.com/OskarFreestyle)

[Stiven Arias Giraldo](https://github.com/starias)

## 0. Descripción

Towertido is a Tower Defense video game with a 2D side view. It has a warlike nature with a futuristic aesthetic, featuring war tanks, planes, ships, etc. The objective is to defend the towers that prevent enemy access to the military complex.

### 0.1. Versiones del documento (DD/MM/YYYY)
    v1.0. 28/09/2019
    v1.1. 06/10/2019
    v1.2.(Spanish) 18/12/2019
    v1.2.(English) 12/03/2025
    
## 1. Menus and Interface  
### 1.1. Start Menu  

The game's start menu consists of a screen displaying the following buttons:  
- **Play**: to go to the level selection menu.  
- **Controls**: shows the control settings.  
- **Credits**: displays a screen with the credits.  
- **Audio**: to enable or disable the audio. (It will be represented with an icon).  

#### 1.1.1. Controls Screen  
Displays an image with the controls.  

#### 1.1.2. Credits Screen  
Displays a list of the credits.  

In addition to the buttons, there is a background (both graphical and musical) consistent with the game's theme. 

### 1.2. Level Selection Menu  
Displays a list of available levels and the total levels in the game.  

### 1.3. Interface During *Gameplay*  

The on-screen HUD will consist of the following elements:  

1. *Health*: Indicates the remaining health of the tower.  
2. *Wave Number*: Displays the total waves, remaining waves, and the current wave.  
3. *Points*: Shows the amount of accumulated money.  
4. *Enemy Health*: Displays the remaining enemy health and will be visible when enemies appear on screen. Each enemy will have its own.  
5. *Timer*: Indicates the remaining time until the next wave arrives.  
6. *Builder Slot*: Indicates the positions where construction is possible. It will be visible when construction is allowed.  
7. *Builder List*: Displays the types of turrets that can be built. It will be visible when the player wants to check this information.  
8. *Mode*: Indicates whether the player is in *shooting mode* or *editing mode*.  

![HUD](https://i.imgur.com/tvf0qrx.jpg)

### 1.4. Pause Menu  
When the pause key is pressed during gameplay, the game freezes, and the following buttons appear:  
- **Resume**: Returns to the game.  
- **Restart**: Restarts the level from the beginning.  
- **Main Menu**: Returns to the main menu, losing all progress in the current level.  

## 2. Gameplay  
### 2.1. Mechanics  

- *Shoot/Build Key*: Shoots or builds/upgrades.  
- *Switch Key*: Toggles between shooting mode and editing mode.  

#### 2.1.2. Tower Characteristics and Properties  
- **Health**: Represents the tower's hit points. It loses health when taking enemy attacks.  
- <a name="build_void"></a>**Builder Slots**: Represents the available slots where turrets can be built.  
- <a name="tor_prin"></a>**Main Turret**: Represents the tower's main turret. It is player-controlled and cannot be changed, only upgraded.  
- <a name="tor_ad"></a>**Additional Turret**: Represents the tower's additional turret. It can be replaced, moved, and upgraded. It operates automatically when detecting enemies it can attack.  
- The tower will have a set number of floors depending on the level, as well as builder slots.  

#### 2.1.3. Modos de juego
El jugador tiene dos modos de juego que puede intercambiar libremente los cuales tienen funciones distintas.
- **Modo Disparo**: Permite al jugador controlar la torreta principal de la torre, con la que puede disparar a todo tipo de unidades enemigas.
- <a name="edit"></a>**Modo edición**: Permite al jugador construir en las posiciones disponibles torretas adicionales, destruir torretas construidas, cambiar la posición de una torreta adicional y mejorar todo tipo de torretas.

### 2.2. Dynamics  
#### 2.2.1. Objective  
The objective of the game is to defeat all enemy units before the tower's health reaches 0.  

#### 2.2.2. Losing  
When the tower's health reaches 0, the player returns to the level selection menu, losing all progress in the current level.  

#### 2.2.3. Winning  
The player wins when they have completed all the waves without the tower's health reaching 0. Afterward, they return to the *level selection screen* and the next level is unlocked.  

#### 2.2.4. Money for Turrets  
The player will earn money as they defeat enemy units. Once they have enough money, they can use it to build new turrets, change turret positions, or upgrade existing turrets.  
Additionally, the player has time between waves that allows them to edit without enemy threat, although they can also edit during combat.  

## 3. Content  
### 3.1. Characters  
#### 3.1.1. Defense Tower  
The <a name="tor_def"></a>*Defense Tower* is the tower responsible for defending the military complex. Several of these are placed throughout the area to cover vital points, as the fall of one could be catastrophic.  

The tower has a series of turrets placed strategically to defend it.  
- [**Main Turret**](#tor_prin): This is the turret controlled by the *Commander* of the tower and is unique for each existing tower. It has great power and range, so it must be placed at the top of the tower to attack all types of enemies.  
- [**Additional Turret**](#tor_ad): This turret is controlled by soldiers and can be placed on the sides of the tower. Depending on the type of turret, it can attack either air or ground units, with each having its own characteristics.  

See [Turret Characteristics Table](#tabla_ali).  
##### 3.1.1.1. Additional Turret - Types  
All turrets have a cost for placement and upgrades. If a turret is destroyed to be replaced by another, the player will receive part of the turret's total cost.  
Turrets will be unlocked throughout the levels. See [Unlock Table](#tabla).  

- <a name="norm_shoot"></a>**Normal Shoot Turret**: Shoots at both air and ground units with normal bullets at medium cadence.  

- <a name="granade"></a>**Grenade Launcher Turret**: Shoots grenades at ground units with a low cadence, but if air units cross the grenade's trajectory, they will also take damage. The grenade deals area damage on impact.  

- <a name="double"></a>**Double Shoot Turret**: Shoots at both air and ground units with normal bullets that deal double the damage and have twice the cadence of the normal shoot turret, but its cost is higher.  

- <a name="freeze"></a>**Slowing Turret**: Limited to one unit per side, affecting all units on the side where it is placed. Its shots slow down enemies, making them move slowly.  

- <a name="misil"></a>**Rocket Launcher Turret**: Shoots rockets at air units that explode upon impact, applying area damage with a medium cadence.  

Units that deal area damage will inflict the same amount of damage across the entire area.  

See [Turret Characteristics Table](#tabla_ali).  
##### 3.1.1.2. Turrets - Upgrade  
Turrets can be upgraded in [edit mode](#edit). All turrets receive an increase in both damage and cadence, except for the [Slowing Turret](#freeze), which upgrades the duration of the slow effect on enemies.  

#### 3.1.2. Enemies  
Enemies are varied and attack both by air and ground to destroy the [*Defense Towers*](#tor_def) in order to fully assault the military complex. Additionally, there is another special unit responsible for transporting other types of enemy units, the transport units.  

Enemies will appear throughout the levels. See [**Unlock Table**](#tabla).  

See [Enemy Characteristics Table](#tabla_enem).  
##### 3.1.2.1. Ground Enemies  
- <a name="infant"></a>**Infantry**: Armed with firearms, normal bullets, and low cadence. They attack the [*Defense Tower*](#tor_def) when they are very close to it.  

- <a name="c_infant"></a>**Infantry Truck**: A transport unit responsible for carrying infantry units inside.  

- <a name="tank"></a>**Tank**: Shoots a powerful shot through its cannon, dealing significant damage to the tower when it is at medium range.  

##### 3.1.2.2. Air Enemies  
- <a name="heli"></a>**Helicopter**: Shoots normal bullets with high cadence when at medium range from the tower.  

- <a name="heli_m"></a>**Missile Helicopter**: Shoots rockets that deal considerable damage to the tower with a medium cadence when at medium range.  

- <a name="ship"></a>**Ship**: Shoots laser beams with high cadence when at medium range from the tower.  

- <a name="m_ship"></a>**Mother Ship**: A transport unit responsible for carrying enemy ships inside.  

### 3.2. Playable Levels  
<a name="tabla"></a>There are a total of 9 levels. Each level includes new elements: floors of the [*Defense Tower*](#tor_def), [additional turrets](#tor_ad), or types of enemies.  

The total [builder slots](#build_void) are twice the number of floors the tower has, with the same number of slots on each side of the tower.  

The health of the [Defense Tower](#tor_def) increases depending on the levels passed: <font color = grey>Health = 1000 + 100*Current level number</font>  

|Level|Floors|Wave Number|Turret Type|Enemy Type|  
|-:|-:|-:|-:|-:|  
|1|2|5|[Normal Shoot](#norm_shoot)|[Infantry](#infant)/[Infantry Truck](#c_infant)|  
|2|2|7|[Grenade Launcher](#granade)|x|  
|3|3|9|x|[Tank](#tank)|  
|4|3|12|[Double Shoot](#double)|[Helicopter](#heli)|  
|5|4|15|x|[Missile Helicopter](#heli_m)|  
|6|4|18|[Slowing Shoot](#freeze)|x|  
|7|5|20|x|[Ship](#ship)|  
|8|5|23|[Rocket Launcher](#misil)|x|  
|9|5|25|x|[Mother Ship](#m_ship)|  

### 3.3. Characteristics Table  

#### 3.3.1. Turret Table  
<a name="tabla_ali"></a>  
The following table shows the technical characteristics of turrets based on the following parameters:  

- **Name**: Indicates the name of the turret.  
- **Base Damage**: Indicates the initial damage of the turret, measured in points per projectile.  
- **Base Cadence**: Indicates the initial cadence of the turret, measured in projectiles per second.  
- **Cost**: Indicates the price of building the turret, measured in $.  
- **Upgrade Cost**: Indicates the incremental cost of upgrading the turret. The upgrade cost increases based on the number of upgrades the turret has: <font color = grey>Upgrade total = Upgrade cost*Current upgrade level + 1</font>. Measured in $.  
- **Benefit**: Indicates the benefit provided by the turret when destroyed, measured in $.  
- **Damage Upgrade**: Indicates the increase in damage applied to the turret's current damage after upgrading: <font color = grey>Total Damage = Base Damage + Damage Upgrade*Current upgrade level</font>.  
- **Cadence Upgrade**: Indicates the increase in cadence applied to the turret's current cadence after upgrading: <font color = grey>Total Cadence = Base Cadence + Cadence Upgrade*Current upgrade level</font>.  

|Name|Base Damage|Base Cadence|Cost|Upgrade Cost| Benefit|Damage Upgrade|Cadence Upgrade|  
|-|-|-|-|-|-|-|-|  
|[Main Turret](#tor_prin)|200|2|x|100|x|+10|+0.2|  
|[Normal Shoot](#norm_shoot)|150|1|100|150|80|+20|+0.2|  
|[Grenade Launcher](#granade)|400|0.5|500|250|200|+50|+0.25|  
|[Double Shoot](#double)|300|2|300|250|200|+40|+1|  
|[Slowing Shoot](#freeze)|x|0.1|1500|800|500|x|+0.025|  
|[Rocket Launcher](#misil)|600|0.5|1250|750|400|+100|+0.2|  

The [Slowing Shoot](#freeze) does not deal damage, but instead slows down the enemy for 2 seconds, both with and without upgrades.  

#### 3.3.2. Enemy Table  
<a name="tabla_enem"></a>  
The following table shows the technical characteristics of enemies based on the following parameters:  

- **Name**: Indicates the name of the enemy.  
- **Health**: Indicates the total health of the enemy, measured in points.  
- **Damage**: Indicates the damage the enemy inflicts, measured in points per projectile.  
- **Cadence**: Indicates the enemy's cadence, measured in projectiles per second.  
- **Movement Speed**: Indicates the enemy's movement speed. The movement speed is measured on a scale from 1 to 5, where 1 is the slowest and 5 is the fastest.  
- **Benefit**: Indicates the benefit provided by the enemy when eliminated, measured in $.  

|Name|Health|Damage| Cadence|Movement Speed|Benefit|  
|-|-|-|-|-|-|  
|[Infantry](#infant)|400|100|0.5|7|10|  
|[Infantry Truck](#c_infant)|800|x|x|4|100|  
|[Tank](#tank)|1000|80|0.25|4|150|  
|[Helicopter](#heli)|400|30|2|7|30|  
|[Missile Helicopter](#heli_m)|400|80|0.5|6|60|  
|[Ship](#ship)|500|20|2|8|250|  
|[Mother Ship](#m_ship)|1300|x|x|4|300|  

The [Infantry Truck](#c_infant) does not deal damage, but transports 6 units of [Infantry](#infant). Once the truck unloads the units, it cannot be attacked and will return to its starting point until disappearing from the screen.  

The [Mother Ship](#m_ship) does not deal damage, but transports 3 units of [Ship](#ship). Once the ship units are unloaded, the Mother Ship cannot be attacked and will return to its starting point until disappearing from the screen.  

## 4. References  

*Plants vs Zombies*  
*Stark Tower Defense TD*  
*Pokemon Tower Defense*  

## 5. Bibliography  
Various free-license resources (images, sound effects, music, etc.) have been sourced from the following:  

www.youtube.com  
https://www.freepng.es/  
https://www.freepik.es/  
https://itch.io/game-assets/free  
https://opengameart.org/forums/2d-art  

