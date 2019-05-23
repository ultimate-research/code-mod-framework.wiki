# Where is it all?

We can consider the code as being divided into three general filetypes, each for their own purposes.

## Main code

In the `exefs` folder, the `main` file is an NSO that controls the game at the lowest possible level. This file controls loading files from the `data.arc` into memory, setting everything up for other agents to take over, and most importantly for us, exporting functions for all these other agents to use. Reading this executable can be done with GHIDRA or other disassembler/decompilers.

SaltyNX allows us to interface directly with this file at runtime in memory, including the ability to read symbols from the `main` and perform `memcpy`s on it; this ends up making up the base for the majority of what this framework does.

## Character code

Now in the `romfs/data.arc`, we can find all the character files as precompiled binaries in `root/prebuilt:/nro/release/`, of the format `lua2cpp_[character].nro`, and the common file that all characters import from `lua2cpp_common.nro`. Reading this executable can be done with GHIDRA or other disassembler/decompilers. There's a lot going on with these files.

Originally, Nintendo wrote these character files in Lua, had them transpiled into C++ using a program called `lua2cpp`, and finally compiled them down into ARM code that the Switch can use in the NRO format. The Lua transpilation step provides a tremendous amount of obfuscation to what used to be quite simple code, but it is still readable once the conventions are learned. 

### Where's the script for Mario's up smash?
A character's NRO file is simple in terms of organization. It communicates where all its script are using its exported functions, which include:

Name | Functions
--- | ---
Status scripts | `lua2cpp::create_agent_fighter_status_script_[character]`
AnimCMD scripts | <ul> <li> `lua2cpp::create_agent_fighter_animcmd_effect_[character]` </li> <li> `lua2cpp::create_agent_fighter_animcmd_effect_share_[character]` </li> <li> `lua2cpp::create_agent_fighter_animcmd_expression_[character]` </li> <li> `lua2cpp::create_agent_fighter_animcmd_expression_share_[character]` </li> <li> `lua2cpp::create_agent_fighter_animcmd_game_[character]` </li> <li> `lua2cpp::create_agent_fighter_animcmd_game_share_[character]`</li> <li> `lua2cpp::create_agent_fighter_animcmd_sound_[character]` </li> <li> `lua2cpp::create_agent_fighter_animcmd_sound_share_[character]` </li> </ul>
AI scripts | `lua2cpp::create_agent_fighter_ai_action_[character]`

[TODO] Descriptions.

## Menu/Item code
[TODO] `.lc` files, man.


