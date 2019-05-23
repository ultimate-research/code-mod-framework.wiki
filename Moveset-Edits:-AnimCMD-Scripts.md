# Replacing AnimCMD functions
AnimCMD controls how each of a character's animations work, and it is split into four categories: `game`, `effect`, `expression`, and `sound`. AnimCMD is frame-based, and takes care of a lot of the scripting required to make up what we consider a character's moveset. For example, almost all normal hitboxes are defined in a character's `game` AnimCMD scripts. From here on, "ACMD" and "AnimCMD" will be used interchangeably.

## Using this framework to replace AnimCMD functions
We'll be working in `script_replacement.hpp`, specifically `replace_scripts()`. Notice how the code is already laid out:
```CPP
void replace_scripts(L2CAgent* l2c_agent, u8 category, int kind) {
    // fighter
    if (category == BATTLE_OBJECT_CATEGORY_FIGHTER) {
        // fox
        if (kind == FIGHTER_KIND_FOX) {
          l2c_agent->sv_set_function_hash(&shine_replace, hash40("game_speciallwstart"));
          l2c_agent->sv_set_function_hash(&shine_replace, hash40("game_specialairlwstart"));
        }

        // ivysaur
        if (kind == FIGHTER_KIND_PFUSHIGISOU) {
          l2c_agent->sv_set_function_hash(&ivy_upsmash, hash40("game_attackhi4"));
        }

        // squirtle
        if (kind == FIGHTER_KIND_PZENIGAME) {
          l2c_agent->sv_set_function_hash(&squirtle_utilt, hash40("game_attackhi3"));
        }
    }
}
```

In order to specify which character (or weapon, or ...) we would like to replace an ACMD function for, we can use the BATTLE_OBJECT_CATEGORY and KIND of the battle_object associated to the current L2CAgent. Finding which categories correspond to what type of object and which "KIND"s are associated to which characters, search for "BATTLE_OBJECT_CATEGORY" and "FIGHTER_KIND" [here](https://gist.github.com/BenHall-7/4fbe4ae7a466271a24d75fd7589bdaf2). That link tells you what the actual values of the constants are in-game, but since they are also defined in `const_value_table.h` we can use them freely.

So we can see that the syntax 
```CPP
l2c_agent->sv_set_function_hash(&shine_replace, hash40("game_speciallwstart"));
```
simply has arguments of our replacement function's address and the hash40 of the animation name. Notice it is prepended by the ACMD type (the others being `"effect_", "expression_", and "sound_").

## Writing AnimCMD functions
ACMD functions are completely controlled by frames, so the most important functions are related to frames.
In [our replacement of Fox's shine](source/script_replacement.hpp#L47), we can see the first method of declaring which frame we are working on:
```C
// Frame 1
acmd.frame(1);
if (acmd.is_excute()) { ... }
```

Another method that is frequently used is `wait(x)`, which means the frame `x` frames after the previous frame timer. This can be seen in our [replacement of Squirtle's uptilt](source/script_replacement.hpp#L65).
```C
// This wait occurred after the previous frame(5)
// Frame 7
acmd.wait(2);
if (acmd.is_excute()) { ... }
``` 

[TODO: Explain types of functions we can use in ACMD: lua_State, lua_bind]