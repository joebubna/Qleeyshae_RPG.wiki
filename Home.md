Please see https://sites.google.com/site/mhccrpg/google-docs-scratch for the original (and better) formatted notes. What you see here is just a copy-paste.

##### Development Scratch Notes #####

/* NOTE: Let's face it, there's no way we are going to be able
to make the game as cool as we want it to be in the short time
left for this term, what we're most likely to end up with is a proof
of concept type game (for now) - Joe */

/*
I pasted the h/ cpp files from the sword class i made a few weeks ago at the
bottom of the page It has things like speed and accuracy that we won't use since 
I made it beforewe decided to make the game, but it's at least something to look 
at for now I'll mess with some more stuff tomorrow since it's my day off. and yes, 
the page formatting looks all wierd now due to some experimenting with find and replace.
good times. ~stu

I added a quick mock up of what the main screen could look like.
*/


//////////////////////////////////////////////////////////////////////////
/// NECESSARY Stuff to Make a Working Proof of Concept ///
//////////////////////////////////////////////////////////////////////////

CLASSES: ********************************************
//////////////////////////////////////////////////////////////////////////
// Simple World Objects
//////////////////////////////////////////////////////////////////////////
/* 
General Description of these objects:
All of these objects have health, and inventories (I E A river can
have gold hidden in it, a sword can have augments, etc)
*/

Character
Orc
Tree
River
Rock
Sword

//////////////////////////////////////////////////////////////////////////
// World objects which can be put into inventories
//////////////////////////////////////////////////////////////////////////
/* 
General Description of these objects:
All of these objects are indestructible (no health), and have no 
inventories They are simply collectible things 
*/

Gold
Silver
Rubies

//////////////////////////////////////////////////////////////////////////
// World objects which can be entered into
//////////////////////////////////////////////////////////////////////////
House
Cave


//////////////////////////////////////////////////////////////////////////
// Major Logic Sections /////////////////////////////////////
//////////////////////////////////////////////////////////////////////////
Battle 

Upon Entering a map square occupied by an enemy, you will recieve notification in the bottom half of the text window
(see mock up) and you will fight using the choices on the command bar. For this version, we should use a simple un-modified
1D20 ((rand()%20)+1) roll for attack hits vs. armor class (ac:10 + or - a tad), with weapon damage stats being the only
damage dealt, no modifiers. Monsters shouldn't use weapon items, and should have their own damage/to-hit for simplicity.
It's barebones as hell, but should serve us well. //my hobby is to say normal things in iambic pentameter.
Character: 
    to-hit: 1D20
    damage: 1D8 //gray longsword damage
    ac:     16 //this version shouldn't have armor items, so this number should be static, or based upon level.
Monster:
    to-hit: 1D20
    damage: 1D4 //this could be a kobold. an orc may have 1D6 for example.
    ac:     10
The character should always go first upon entering a combat situation. examples of commands:
[a]ttack:
    toHit = (rand()%20)+1;
        if( toHit > monsterAC && toHit < 20)
        {
            monsterHP = monsterHP - sword.dealDmg();
        }
        else if(toHit = 20)
        {
            monsterHP = monsterHP - (sword.dealDmg()) * 2; //crit on natural 20
        }

    then monster does the same thing. quick description will be in the combat window detailing hits or misses.
        A kobold is here.
        You attack the kobold with your grey longsword!
        You score a solid hit!   //if we have extra time, we can run a quick randomizer that gives you different messages
                                 //depending on how close your roll was to his ac, like, you barely hit vs. you completely 
                                 //miss and hit a rock.
    the monster's hp will stay updated, and as long as the object exists and the character is on the square with the monster,
    the battle will continue. When a monster's hp reaches 0, the object's inventory will be transferred to the inventory
    of the map square (good idea joe), and the map square's description will be updated to include a corpse. (a corpse object 
    may not be worth the trouble since the map square will have its own inventory and the description can be updated.
    the monster's exp value will also be added to the player's pool of exp.
I don't think we should do random encounters. It would probably be easiest to populate the world with monsters using the same methods
we will use to put in items and other etcs.


Terrain: enum{grass, mountain, trees, swamp, verticalRoad, horizontalRoad, river}

x(0-19)    y(0-19)    type(text)  passable(bool) desc(string)

Building: enum{cave, town, castle)

x(0-19) y(0-19) type    enterable(bool) levelEnterable(1 -?) desc(string)

Person: enum{kobold, orc, goblin, human, elf)

x    y    type    name    hp(-1 if default)    maxhp(same)    ac    dmg    weapon(name or just 'weapon')    aug(same)    armor    treasure

0 0 trees 1 "Western Forest"
1 0 trees 1 "Western Forest"
2 0 trees 1 "Western Forest"
14 0 mountains 0 
15 0 mountains 0
16 0 mountains 0
17 0 mountains 0
18 0 mountains 0
19 0 mountains 0
0 1 trees 1 "Western Forest"
1 1 trees 1 "Western Forest"
16 1 mountains 0
17 1 mountains 0
18 1 mountains 0
19 1 mountains 0
0 2 trees 1 "Western Forest"
1 2 trees 1 "Western Forest"
9 2 verticalRoad 0 "Path to the Castle"
16 2 mountains 0
18 2 mountains 0
19 2 mountains 0
0 3 river 0 
1 3 trees 1 "Western Forest"
9 3 verticalRoad 1 "Path to the castle"
17 3 verticalRoad 1 "Cave path"
18 3 mountains 0
19 3 mountains 0
0 4 river 0
1 4 river 0
9 4 verticalRoad 1 "Path to the Castle"
17 4 verticalRoad 1 "Cave path"
19 4 mountains 0
0 5 trees 1 "Western Forest"
1 5 river 0
9 5 verticalRoad 1 "Path to the Castle"
10 5 horizontalRoad 1 "Path to the Castle"
11 5 horizontalRoad 1 "Crossroads"
12 5 horizontalRoad 1 "Path to town"
13 5 horizontalRoad 1 "Path to town"
14 5 horizontalRoad 1 "Path to town"
15 5 horizontalRoad 1 "Path to town"
16 5 horizontalRoad 1 "Crossroads"
17 5 horizontalRoad 1 "Cave path"
19 5 mountains 0
0 6 trees 1 "Western Forest"
1 6 river 0
2 6 river 0
3 6 river 0
11 6 verticalRoad 1 "Path to the Castle"
16 6 verticalRoad 1 "Path to town"
19 6 mountains 0
0 7 trees 1 "Western Forest"
1 7 trees 1 "Western Forest"
2 7 trees 1 "Western Forest"
3 7 river 0
4 7 river 0
5 7 river 0
6 7 river 0
7 7 river 0
11 7 verticalRoad 1 "Path to the Castle"
16 7 verticalRoad 1 "Path to town"
0 8 trees 1 "Western Forest"
1 8 trees 1 "Western Forest"
2 8 trees 1 "Western Forest"
3 8 trees 1 "Western Forest"
7 8 river 0
8 8 river 0
9 8 river 0
11 8 verticalRoad 1 "Path to the Castle"
16 8 verticalRoad 1 "Path to town"
0 9 trees 1 "Western Forest"
1 9 trees 1 "Western Forest"
2 9 trees 1 "Western Forest"
3 9 trees 1 "Western Forest"
4 9 trees 1 "Western Forest"
9 9 river 0
10 9 river 0
11 9 verticalRoad 1 "Castle Bridge"
12 9 river 0
13 9 river 0
16 9 verticalRoad 1 "Path to town"
0 10 trees 1 "Western Forest"
1 10 trees 1 "Western Forest"
3 10 trees 1 "Western Forest"
4 10 trees 1 "Western Forest"
11 10 verticalRoad 1 "Farm path"
13 10 river 0
14 10 river 0
16 10 verticalRoad 1 "Path to town"
17 10 horizontalRoad 1 "Path to town"
0 11 trees 1 "Western Forest"
1 11 trees 1 "Western Forest"
2 11 trees 1 "Western Forest"
3 11 trees 1 "Western Forest"
4 11 trees 1 "Western Forest"
10 11 horizontalRoad 1 "Farm path"
11 11 verticalRoad 1 "Farm path"
14 11 river 0
17 11 verticalRoad 1 "Path to town"
0 12 trees 1 "Western Forest"
1 12 trees 1 "Western Forest"
2 12 trees 1 "Western Forest"
3 12 trees 1 "Western Forest"
4 12 trees 1 "Western Forest"
14 12 river 0
15 12 river 0
17 12 verticalRoad 1 "Path to town"
0 13 trees 1 "Western Forest"
1 13 trees 1 "Western Forest"
2 13 trees 1 "Western Forest"
3 13 trees 1 "Western Forest"
9 13 swamp 1 "Murky Swamp"
10 13 swamp 1 "Murky Swamp"
11 13 swamp 1 "Murky Swamp"
15 13 river 0
17 13 verticalRoad 1 "Path to town"
0 14 mountains 0
1 14 trees 1 "Western Forest"
2 14 trees 1 "Western Forest"
3 14 trees 1 "Western Forest"
8 14 swamp 1 "Murky Swamp"
9 14 swamp 1 "Murky Swamp"
11 14 swamp 1 "Murky Swamp"
15 14 river 0
0 15 mountains 0
1 15 mountains 0
2 15 trees 1 "Western Forest"
3 15 trees 1 "Western Forest"
9 15 swamp 1 "Murky Swamp"
10 15 swamp 1 "Murky Swamp"
11 15 swamp 1 "Murky Swamp"
12 15 swamp 1 "Murky Swamp"
15 15 river 0
16 15 river 0
18 15 river 0
19 15 river 0
0 16 mountains 0
1 16 mountains 0
3 16 mountains 0
4 16 mountains 0
10 16 swamp 1 "Murky Swamp"
11 16 swamp 1 "Murky Swamp"
12 16 swamp 1 "Murky Swamp"
16 16 river 0
17 16 river 0
18 16 river 0
19 16 trees 0
0 17 mountains 0
1 17 mountains 0
2 17 mountains 0
3 17 mountains 0
4 17 mountains 0
5 17 mountains 0
17 17 river 0
18 17 trees 0
19 17 trees 0
0 18 mountains 0
1 18 mountains 0
2 18 mountains 0
3 18 mountains 0
4 18 mountains 0
5 18 mountains 0
6 18 mountains 0
16 18 river 0
17 18 river 0
18 18 trees 0
19 18 trees 0
0 19 mountains 0
1 19 mountains 0
2 19 mountains 0
3 19 mountains 0
4 19 mountains 0
5 19 mountains 0
6 19 mountains 0
7 19 mountains 0
8 19 mountains 0
14 19 river 0
15 19 river 0
16 19 river 0
17 19 trees 0
18 19 trees 0
19 19 mountains 0


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~Outline~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Class
Default Class @dventurer
Basic Stats for the character 
Experience, Levels, Health
//A horribly large number of skills

Battle System 
Turn based on your class and the monster's stats (room to expand)

Inventory System
Includes all items and a way to navigate around it 
Linked to battle system 

Mapping system
Local Map 20x 20
Global Map(Later)
Navigation
Overland Features
City Features 
Encounters with monsters
decide random vs planned encounters
//Effective method of displaying it with the legend 

Quest Log
Objectives, Destination, Goal, Reward 

Monsters
Compendium of monsters
(Monster Creator) 

NPCs
Hirelings, Store Keepers, Civilians, Quest Givers(Maybe) 

Items and Equiptment
Gold
Items (purpose, how many)
Equipment(type, modifiers) 


/*Save and Load System
Keeps Track of Items, Exp and Current Health */
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
+=============================Quick Classes=======================================+
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

//weapon class
#ifndef WEAPON_H
#define WEAPON_H
#include <string>

class weapon{
    public:   
        Weapon();
        //overloaded constructor
        Weapon( string, int minDam, int maxDam, int type)
        /*
        getters, setters and trivial stuff in here
        */
    private:
        string descript;
        enum type{ longsword, greatsword, spear, lute, chickenleg, dagger};
        //0 = longsword
        //1 = greatsword
        int damage_;
}

#endif

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

//file CharacterClass.h
// character class meant to be primarily a group of statistics
#ifndef CHARACTERCLASS_H
#define CHARACTERCLASS_H
include <string>
class CharacterClass{
    public:   
        
    CharacterClass();
    int getHP();
    void setHP( int );
    /*
    int getDefense();
    void setDefense( int );
    int attack();
    */  
    private:
    int level_;
    int exp_;
    int hp_;
    int AC_;
    string ClassName;
    //will need mutators and setters for each
    /*
    int attack;
    int strength;
    int dexterity;
    int constitution;
    int intelligence; 
    int wisdom;
    int charisma;
    */
};
#endif




~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The bottom right corner there will be where all the text is. The first paragraph will describe the square you're
standing in. the second paragraph will be an event driven text box. Combat, specific e[x]amine feedback, and
conversations will be appear down here. with the command line prompt, characters will be displayed then executed 
when enter is pressed, while movement commands with the numpad will not be displayed and move the character immediately 
without prompt.
Legend:
    # - mountains. unpassable
    . - grassland, normal ground.
    _ - horizontal road
    | - vertical road
    * - place of interest that can be entered. caves, towns, etc.
    + - town. unpassable, simple dressing to surround the *.
    T - trees.
    ; - swampland.
    ~ - river.
                            
T T T . . . . . + + + . . . # # # # # #     K'vorath
T T . . . . . . + * + . . . . . # # # #     Lv. 3 Adventurer
T T . . * . . . . | . . . . . . # * # #     
~ T . . . . . . . | . . . . . . . | # #     HP:     14/30
~ ~ . . . . . . . | . . . . . . . | . #     AC:     18
T ~ . . . . . . . |________________ . #     Exp:    768/1000
T ~ ~ ~ . . . . . . . | . . . . | . . #     
T T T ~ ~ ~ ~ ~ . . . | . . . . | . . .     The Riverbank of Q'leeyshae
T T T T . . . @ ~ ~ . | . . . . | . . .     You are standing on the bank of the river Q'leeyshae. The water is
T T T T T . . . . ~ ~ ~ ~ ~ . . | . . .     clear and trickling slowly from the east. Though too cold to comfortably 
T T * T T . . . . . . | . ~ ~ . |__ . .     bathe in, it is a clean source of drinking water. Here, the river
T T T T T . . . . * __| . . ~ . . | . .     bends north, and along the bend is a hollowed out tree stump.  
T T T T T . . . . . . . . . ~ ~ . | . .     
T T T T . . . . . ; ; ; . . . ~ . | . .     There is a kobold here.                                         
# T T T . . . . ; ; * ; . . . ~ + * + .                                          
# # T T . . . . . ; ; ; ; . . ~ ~ + ~ ~                                                    
# # * # # . . . . . ; ; ; . . . ~ ~ ~ T                                                          
# # # # # # . . . . . . . . . . . ~ T T                                                                         
# # # # # # # . . . . . . . . . ~ ~ T T     
# # # # # # # # # . . . . . ~ ~ ~ T T #                                                

[i]nventory    e[x]amine    [t]ake    [a]ttack    [f]lee combat  [c]hat   

>a


-------------------------------------------------------------------------------------------------------------------


T T T . . . . . + + + . . . # # # # # #     K'vorath
T T . . . . . . + * + . . . . . # # # #     Lv. 3 Adventurer
T T . . * . . . . | . . . . . . # * # #     
~ T . . . . . . . | . . . . . . . | # #     HP:     12/30
~ ~ . . . . . . . | . . . . . . . | . #     AC:     18
T ~ . . . . . . . |________________ . #     Exp:    768/1000
T ~ ~ ~ . . . . . . . | . . . . | . . #     
T T T ~ ~ ~ ~ ~ . . . | . . . . | . . .     The Riverbank of Q'leeyshae
T T T T . . . @ ~ ~ . | . . . . | . . .     You are standing on the bank of the river Q'leeyshae. The water is
T T T T T . . . . ~ ~ ~ ~ ~ . . | . . .     clear and trickling slowly from the east. Though too cold to comfortably 
T T * T T . . . . . . | . ~ ~ . |__ . .     bathe in, it is a clean source of drinking water. Here, the river
T T T T T . . . . * __| . . ~ . . | . .     bends north, and along the bend is a hollowed out tree stump.  
T T T T T . . . . . . . . . ~ ~ . | . .     
T T T T . . . . . ; ; ; . . . ~ . | . .     There is a kobold here.                                         
# T T T . . . . ; ; * ; . . . ~ + * + .                                          
# # T T . . . . . ; ; ; ; . . ~ ~ + ~ ~     You attack with your Grey Longsword!                                             
# # * # # . . . . . ; ; ; . . . ~ ~ ~ T     You hit for 3 damage!                                                     
# # # # # # . . . . . . . . . . . ~ T T                                                                         
# # # # # # # . . . . . . . . . ~ ~ T T     The kobold attacks!
# # # # # # # # # . . . . . ~ ~ ~ T T #     He hits for 2 damage!                                           

[i]nventory    e[x]amine    [t]ake    [a]ttack    [f]lee combat 

>a


-------------------------------------------------------------------------------------------------------------------

T T T . . . . . + + + . . . # # # # # #     K'vorath
T T . . . . . . + * + . . . . . # # # #     Lv. 3 Adventurer
T T . . * . . . . | . . . . . . # * # #     
~ T . . . . . . . | . . . . . . . | # #     HP:     8/30
~ ~ . . . . . . . | . . . . . . . | . #     AC:     18
T ~ . . . . . . . |________________ . #     Exp:    768/1000
T ~ ~ ~ . . . . . . . | . . . . | . . #     
T T T ~ ~ ~ ~ ~ . . . | . . . . | . . .     The Riverbank of Q'leeyshae
T T T T . . . @ ~ ~ . | . . . . | . . .     You are standing on the bank of the river Q'leeyshae. The water is
T T T T T . . . . ~ ~ ~ ~ ~ . . | . . .     clear and trickling slowly from the east. Though too cold to comfortably 
T T * T T . . . . . . | . ~ ~ . |__ . .     bathe in, it is a clean source of drinking water. Here, the river
T T T T T . . . . * __| . . ~ . . | . .     bends north, and along the bend is a hollowed out tree stump.  
T T T T T . . . . . . . . . ~ ~ . | . .     
T T T T . . . . . ; ; ; . . . ~ . | . .     There is a kobold here.                                         
# T T T . . . . ; ; * ; . . . ~ + * + .                                          
# # T T . . . . . ; ; ; ; . . ~ ~ + ~ ~     You attack with your Grey Longsword!                                               
# # * # # . . . . . ; ; ; . . . ~ ~ ~ T     You miss!                                                     
# # # # # # . . . . . . . . . . . ~ T T                                                                         
# # # # # # # . . . . . . . . . ~ ~ T T     The kobold attacks!
# # # # # # # # # . . . . . ~ ~ ~ T T #     He hits for 4 damage!                                           

[i]nventory    e[x]amine    [t]ake    [a]ttack    [f]lee combat 

>a


-------------------------------------------------------------------------------------------------------------------

T T T . . . . . + + + . . . # # # # # #     K'vorath
T T . . . . . . + * + . . . . . # # # #     Lv. 3 Adventurer
T T . . * . . . . | . . . . . . # * # #     
~ T . . . . . . . | . . . . . . . | # #     HP:     8/30
~ ~ . . . . . . . | . . . . . . . | . #     AC:     18
T ~ . . . . . . . |________________ . #     Exp:    850/1000
T ~ ~ ~ . . . . . . . | . . . . | . . #     
T T T ~ ~ ~ ~ ~ . . . | . . . . | . . .     The Riverbank of Q'leeyshae
T T T T . . . @ ~ ~ . | . . . . | . . .     You are standing on the bank of the river Q'leeyshae. The water is
T T T T T . . . . ~ ~ ~ ~ ~ . . | . . .     clear and trickling slowly from the east. Though too cold to comfortably 
T T * T T . . . . . . | . ~ ~ . |__ . .     bathe in, it is a clean source of drinking water. Here, the river
T T T T T . . . . * __| . . ~ . . | . .     bends north, and along the bend is a hollowed out tree stump.  
T T T T T . . . . . . . . . ~ ~ . | . .     
T T T T . . . . . ; ; ; . . . ~ . | . .     There is a kobold here.                                         
# T T T . . . . ; ; * ; . . . ~ + * + .                                          
# # T T . . . . . ; ; ; ; . . ~ ~ + ~ ~     You attack with your Grey Longsword!                                               
# # * # # . . . . . ; ; ; . . . ~ ~ ~ T     You hit for 7 damage!                                                     
# # # # # # . . . . . . . . . . . ~ T T     You have defeated the kobold!                                                                    
# # # # # # # . . . . . . . . . ~ ~ T T     
# # # # # # # # # . . . . . ~ ~ ~ T T #                                                

[i]nventory    e[x]amine    [t]ake    [a]ttack    [f]lee combat 

>x //examining will display the 'inventory' of the map square, though it would be even cooler to have the 'x' command
list avaliable objects to examine, and then choosing one of those would show that object's inventory.


-------------------------------------------------------------------------------------------------------------------

T T T . . . . . + + + . . . # # # # # #     K'vorath
T T . . . . . . + * + . . . . . # # # #     Lv. 3 Adventurer
T T . . * . . . . | . . . . . . # * # #     
~ T . . . . . . . | . . . . . . . | # #     HP:     8/30
~ ~ . . . . . . . | . . . . . . . | . #     AC:     18
T ~ . . . . . . . |________________ . #     Exp:    850/1000
T ~ ~ ~ . . . . . . . | . . . . | . . #     
T T T ~ ~ ~ ~ ~ . . . | . . . . | . . .     The Riverbank of Q'leeyshae
T T T T . . . @ ~ ~ . | . . . . | . . .     You are standing on the bank of the river Q'leeyshae. The water is
T T T T T . . . . ~ ~ ~ ~ ~ . . | . . .     clear and trickling slowly from the east. Though too cold to comfortably 
T T * T T . . . . . . | . ~ ~ . |__ . .     bathe in, it is a clean source of drinking water. Here, the river
T T T T T . . . . * __| . . ~ . . | . .     bends north, and along the bend is a hollowed out tree stump. 
T T T T T . . . . . . . . . ~ ~ . | . .     There is a kobold's corpse here.
T T T T . . . . . ; ; ; . . . ~ . | . .                                              
# T T T . . . . ; ; * ; . . . ~ + * + .                                          
# # T T . . . . . ; ; ; ; . . ~ ~ + ~ ~     Upon examining the area, you have found 8 gold pieces, a small opal gem,                               
# # * # # . . . . . ; ; ; . . . ~ ~ ~ T     and a small piece of parchment, with illegible writing in kobold. The parchment                                
# # # # # # . . . . . . . . . . . ~ T T     reeks of the smell of the swamp.                                                                    
# # # # # # # . . . . . . . . . ~ ~ T T     
# # # # # # # # # . . . . . ~ ~ ~ T T #                                                

[i]nventory    e[x]amine    [t]ake    [a]ttack    [f]lee combat 

>t


-------------------------------------------------------------------------------------------------------------------



T T T . . . . . + + + . . . # # # # # #     K'vorath
T T . . . . . . + * + . . . . . # # # #     Lv. 3 Adventurer
T T . . * . . . . | . . . . . . # * # #     
~ T . . . . . . . | . . . . . . . | # #     HP:     8/30
~ ~ . . . . . . . | . . . . . . . | . #     AC:     18
T ~ . . . . . . . |________________ . #     Exp:    850/1000
T ~ ~ ~ . . . . . . . | . . . . | . . #     
T T T ~ ~ ~ ~ ~ . . . | . . . . | . . .     The Riverbank of Q'leeyshae
T T T T . . . @ ~ ~ . | . . . . | . . .     You are standing on the bank of the river Q'leeyshae. The water is
T T T T T . . . . ~ ~ ~ ~ ~ . . | . . .     clear and trickling slowly from the east. Though too cold to comfortably 
T T * T T . . . . . . | . ~ ~ . |__ . .     bathe in, it is a clean source of drinking water. Here, the river
T T T T T . . . . * __| . . ~ . . | . .     bends north, and along the bend is a hollowed out tree stump.  
T T T T T . . . . . . . . . ~ ~ . | . .     There is a kobold's corpse here.
T T T T . . . . . ; ; ; . . . ~ . | . .                                              
# T T T . . . . ; ; * ; . . . ~ + * + .     Take Items:                                     
# # T T . . . . . ; ; ; ; . . ~ ~ + ~ ~     a) 8 gold pieces                                               
# # * # # . . . . . ; ; ; . . . ~ ~ ~ T     b) small opal gem                                    
# # # # # # . . . . . . . . . . . ~ T T     c) parchment                                                                    
# # # # # # # . . . . . . . . . ~ ~ T T     z) Exit [t]ake items
# # # # # # # # # . . . . . ~ ~ ~ T T #                                                



>c


-------------------------------------------------------------------------------------------------------------------

T T T . . . . . + + + . . . # # # # # #     K'vorath
T T . . . . . . + * + . . . . . # # # #     Lv. 3 Adventurer
T T . . * . . . . | . . . . . . # * # #     
~ T . . . . . . . | . . . . . . . | # #     HP:     8/30
~ ~ . . . . . . . | . . . . . . . | . #     AC:     18
T ~ . . . . . . . |________________ . #     Exp:    850/1000
T ~ ~ ~ . . . . . . . | . . . . | . . #     
T T T ~ ~ ~ ~ ~ . . . | . . . . | . . .     The Riverbank of Q'leeyshae
T T T T . . . @ ~ ~ . | . . . . | . . .     You are standing on the bank of the river Q'leeyshae. The water is
T T T T T . . . . ~ ~ ~ ~ ~ . . | . . .     clear and trickling slowly from the east. Though too cold to comfortably 
T T * T T . . . . . . | . ~ ~ . |__ . .     bathe in, it is a clean source of drinking water. Here, the river
T T T T T . . . . * __| . . ~ . . | . .     bends north, and along the bend is a hollowed out tree stump.  
T T T T T . . . . . . . . . ~ ~ . | . .     There is a kobold's corpse here.
T T T T . . . . . ; ; ; . . . ~ . | . .                                              
# T T T . . . . ; ; * ; . . . ~ + * + .     Take Items:                                     
# # T T . . . . . ; ; ; ; . . ~ ~ + ~ ~     a) small opal gem                                              
# # * # # . . . . . ; ; ; . . . ~ ~ ~ T     b) parchment                                    
# # # # # # . . . . . . . . . . . ~ T T     z) Exit [t]ake items                                                                    
# # # # # # # . . . . . . . . . ~ ~ T T     
# # # # # # # # # . . . . . ~ ~ ~ T T #     You took the parchment.                                           



>z


------------------------------------------------------------------------------------------------------------------

T T T . . . . . + + + . . . # # # # # #     K'vorath
T T . . . . . . + * + . . . . . # # # #     Lv. 3 Adventurer
T T . . * . . . . | . . . . . . # * # #     
~ T . . . . . . . | . . . . . . . | # #     HP:     8/30
~ ~ . . . . . . . | . . . . . . . | . #     AC:     18
T ~ . . . . . . . |________________ . #     Exp:    850/1000
T ~ ~ ~ . . . . . . . | . . . . | . . #     
T T T ~ ~ ~ ~ ~ . . . | . . . . | . . .     The Riverbank of Q'leeyshae
T T T T . . . @ ~ ~ . | . . . . | . . .     You are standing on the bank of the river Q'leeyshae. The water is
T T T T T . . . . ~ ~ ~ ~ ~ . . | . . .     clear and trickling slowly from the east. Though too cold to comfortably 
T T * T T . . . . . . | . ~ ~ . |__ . .     bathe in, it is a clean source of drinking water. Here, the river
T T T T T . . . . * __| . . ~ . . | . .     bends north, and along the bend is a hollowed out tree stump. 
T T T T T . . . . . . . . . ~ ~ . | . .     There is a kobold's corpse here.
T T T T . . . . . ; ; ; . . . ~ . | . .                                              
# T T T . . . . ; ; * ; . . . ~ + * + .                                          
# # T T . . . . . ; ; ; ; . . ~ ~ + ~ ~     Upon examining the area, you have found 8 gold pieces,and a small opal gem.                                               
# # * # # . . . . . ; ; ; . . . ~ ~ ~ T                                         
# # # # # # . . . . . . . . . . . ~ T T                                                                         
# # # # # # # . . . . . . . . . ~ ~ T T     
# # # # # # # # # . . . . . ~ ~ ~ T T #                                                

[i]nventory    e[x]amine    [t]ake    [a]ttack    [f]lee combat 

>i


-------------------------------------------------------------------------------------------------------------------


T T T . . . . . + + + . . . # # # # # #                         INVENTORY
T T . . . . . . + * + . . . . . # # # #     EQUIPPED                                GOLD: 2054
T T . . * . . . . | . . . . . . # * # #     
~ T . . . . . . . | . . . . . . . | # #     Grey Longsword
~ ~ . . . . . . . | . . . . . . . | . #     
T ~ . . . . . . . |________________ . #     CARRIED
T ~ ~ ~ . . . . . . . | . . . . | . . #     
T T T ~ ~ ~ ~ ~ . . . | . . . . | . . .     Parchment
T T T T . . . @ ~ ~ . | . . . . | . . .     Clothes
T T T T T . . . . ~ ~ ~ ~ ~ . . | . . .     3 Grey Longswords
T T * T T . . . . . . | . ~ ~ . |__ . .     Grey Longsword receipts
T T T T T . . . . * __| . . ~ . . | . .      
T T T T T . . . . . . . . . ~ ~ . | . .     
T T T T . . . . . ; ; ; . . . ~ . | . .                                            
# T T T . . . . ; ; * ; . . . ~ + * + .                                          
# # T T . . . . . ; ; ; ; . . ~ ~ + ~ ~                                                    
# # * # # . . . . . ; ; ; . . . ~ ~ ~ T                                                       
# # # # # # . . . . . . . . . . . ~ T T                                                                      
# # # # # # # . . . . . . . . . ~ ~ T T     
# # # # # # # # # . . . . . ~ ~ ~ T T #     z) Exit [i]nventory                                          



>_

-------------------------------------------------------------------------------------------------------------------


Architecture
 
 Game call character class to check map square to depend movement and passability through character
 object.

 

Display

 map.mapsquare[i][j].theTerrain.set(p1)
      .theBldg.set(p2)
      .thePerson(p3)

  


Classes

 Collectable
  weapons 
  augments //stub
  armor    //stub
  treasure
  quests
 Game
  call character object to check map square for movement.
 Map
 
 Map Square
  enum { grass, mountains, trees, swamp, verticalRoad, horizontalRoad, river }
   grass         = .
   mountain       = #
   trees          = T
   swamp          = ;
   verticalRoad   = |
   horizontalRoad = _
   river        = ~

  x(0-19)    y(0-19)    type(text)   desc(string)

  enum { cave, town, castle }
   all represented by *
  
  x(0-19) y(0-19) type    enterable(bool) levelEnterable(1 -?) desc(string)

  enum { human, dwarf, elf, kobold, orc, goblin }
   not represented graphically.

  x    y    type    name    hp(-1 if default)    maxhp(same)    ac    dmg    
  weapon(enum value or just 'weapon' if default)    aug(same)    armor    treasure
  

  


Rules

The game will feature a 20x20 grid displaying a map of the game world.
The map is a fixed view with a character represented by an @ symbol.
By pressing keys on the numpad, the player will be able to move in 8 directions, one space at a time.
the player will have access to 5 commands that will be displayed on the bottom of the screen GUI
 [a]ttack
  this will call the battle system routines to use your weapon damage and subtract that from
  the creature's hp. the enemy will immediately counter attack.
 [i]nventory
  will bring up an inventory screen, where you can e[x]amine items or [z]exit
 e[x]amine
  this will bring up a menu of items listed like:
  a) item1
  b) etc
  c)
  z) exit
  
  In the main screen this will examine the map square's inventory, in the inventory screen
  it will examine your inventory. this will bring up the description function from
 [t]ake
  similar to the inventory screen, but only works from the main screen, and instead of calling
  the description function from the item's object. 
  
 [c]hat
  will call creature object's chat line string. 
 [q]uests
  will bring up the quest objects carried as collectables.