# Installation
No full release of 3.0 is out yet and available on Github. Alpha/beta versions of 3.0 are available on the [Thumper Discord in the #mod-tool-releases channel](https://discord.gg/CJuUvRw5FB).  
<img width="650" height="400" alt="image" src="https://github.com/user-attachments/assets/e78ff3a2-c989-440b-89de-576725400a8c" />

1. Once you have the .zip, extract the full thing. You should end up with a folder that looks like this, with these exact files  
<img width="660" height="207" alt="image" src="https://github.com/user-attachments/assets/c679b0b8-1e50-4a6d-aaba-761d351d3c2f" />  

2. There is no setup installer needed for TCLE. The entire program is portable and this folder of files can be placed anywhere across your computer.  
3. Run the Thumper Custom Level Editor .exe to get started.

# First Time In TCLE  
Upon opening Thumper Custom Level Editor (TCLE), you'll be greeted with this screen  
<img width="1278" height="681" alt="image" src="https://github.com/user-attachments/assets/d2a688ec-ad1d-4e9d-87c6-b5efadb76f6a" />  

Any project you would have recently worked on would appear in the Recent Levels list.  
### To get started with creating your first custom level  
Go to the File tab and choose "New Project"  
<img width="332" height="172" alt="image" src="https://github.com/user-attachments/assets/10bd0aa2-9227-49c3-b3c6-58a5ac5f07dd" />

Fill out the "Custom Level Details" window with really whatever you want.  
<img width="528" height="409" alt="image" src="https://github.com/user-attachments/assets/16ce972a-54f5-4b37-a5f7-44334b89b35d" />
1. The file path on the drive where the project will be stored.  
2. The custom level's name. When playing your level, this name will show in-game.  
3. The author's name. Self explanatory.  
4. Expected difficulty. Please click on the `blue question mark` to learn about difficulty ratings!  
5. Description. When loading custom levels into the mod loader, you'll be able to read the description there. This gives players some insight as to what to expect.  

Once you have the information filled out, click **Create** at the bottom.  
You'll now be taken into the Workspace view for your project.  
<img width="1280" height="682" alt="image" src="https://github.com/user-attachments/assets/c2fe7d71-058f-414e-8291-f934af6b8c68" />

How to utilize the editor and build your level is explained [in this pages (insert link here)]()

# Important Knowledge
### Understanding the File Hierarchy
There are a few different files that make up a custom level, and it is important to know how they all relate to each other.

|file type|icon|information|
|:---|:---:|:---|  
|$${\color{lightgreen}.Leaf}$$|![leaf](https://github.com/user-attachments/assets/ddd99306-c241-4e61-9be4-f67269f28511)|Leaf files are the building blocks of everything. They contain all the data of where objects will spawn and how the track moves and bends. You can think of them as a "pattern" or a "bar" in music. They are typically short, which enables them to be reused if you want the same pattern to show up multiple times throughout a level.|
|$${\color{green}.Lvl}$$|![lvl](https://github.com/user-attachments/assets/4f14992a-5faf-4a09-8e97-bf5f6d968159)|Lvl files combine multiple leafs into a single sequence, and are typically used to denote 1 single sublevel in-game. Lvl files are also where you can add tunnels, loop tracks, and do volume sequencing.|
|$${\color{orange}.Gate}$$|![gate](https://github.com/user-attachments/assets/1466b7b0-4cde-44a9-83ba-6bb9075459ab)|Gate files are boss levels. If you want to have a Crakhed fight in your level, you'd do that using a .gate. They take 4-5 lvls (Depending on the boss). Each lvl becomes 1 phase of the boss.|
|$${\color{purple}.Master}$$|![master](https://github.com/user-attachments/assets/c63a7dc4-d2c7-48cb-a884-1fa03fe1a315)|Master files are used to structure the entirety of the custom level. You add lvl and gate files here to setup your sublevels in order. The master is where you can the skybox, as well as checkpoint and rest lvls.|
|$${\color{lightblue}.Sample}$$|![sample](https://github.com/user-attachments/assets/e6f20d2f-6af6-4f5a-9867-e6b49c706a0a)|Sample files hold all of the samples/music/audio your custom level may reference. If it doesn't exist in a samp file, your level cannot play that sound. You can also add custom sounds/external audio through the Sample Editor panel. Additionally, there are preset sample packs you can pick from when creating your custom level. Each one comes from a different main game level and works at different BPMs to sound correct.|
|**.Spn** and **.Xfm**|<img width="311" height="50" alt="image" src="https://github.com/user-attachments/assets/3debe709-121a-4741-9a96-e3fe3354c483" />|These two file types are added by default into every project and SHOULD NOT be changed or deleted. They are required files and contain important data for constructing the level, but currently we don't have methods of changing/adding to the data in them. They exist however in case we figure that out.|

tl;dr  
Master contains Lvls and Gates. Gates contain Lvls. Lvls contain Leafs.

|Heirarchy|
|---|
|$${\color{purple}.Master}$$ ![master](https://github.com/user-attachments/assets/c63a7dc4-d2c7-48cb-a884-1fa03fe1a315)<table><tbody><tr><td>$${\color{orange}.Gate}$$ ![gate](https://github.com/user-attachments/assets/1466b7b0-4cde-44a9-83ba-6bb9075459ab)<table><tbody><tr><td>$${\color{green}.Lvl}$$ ![lvl](https://github.com/user-attachments/assets/4f14992a-5faf-4a09-8e97-bf5f6d968159)<br>$${\color{green}.Lvl}$$ ![lvl](https://github.com/user-attachments/assets/4f14992a-5faf-4a09-8e97-bf5f6d968159)<br>$${\color{green}.Lvl}$$ ![lvl](https://github.com/user-attachments/assets/4f14992a-5faf-4a09-8e97-bf5f6d968159)<br>$${\color{green}.Lvl}$$ ![lvl](https://github.com/user-attachments/assets/4f14992a-5faf-4a09-8e97-bf5f6d968159)</td></tr></tbody></table></td><td>$${\color{green}.Lvl}$$ ![lvl](https://github.com/user-attachments/assets/4f14992a-5faf-4a09-8e97-bf5f6d968159)<br>$${\color{green}.Lvl}$$ ![lvl](https://github.com/user-attachments/assets/4f14992a-5faf-4a09-8e97-bf5f6d968159)<br>$${\color{green}.Lvl}$$ ![lvl](https://github.com/user-attachments/assets/4f14992a-5faf-4a09-8e97-bf5f6d968159)<table><tbody><tr><td>$${\color{lightgreen}.Leaf}$$ ![leaf](https://github.com/user-attachments/assets/ddd99306-c241-4e61-9be4-f67269f28511)<br>$${\color{lightgreen}.Leaf}$$ ![leaf](https://github.com/user-attachments/assets/ddd99306-c241-4e61-9be4-f67269f28511)<br>$${\color{lightgreen}.Leaf}$$ ![leaf](https://github.com/user-attachments/assets/ddd99306-c241-4e61-9be4-f67269f28511)<br>$${\color{lightgreen}.Leaf}$$ ![leaf](https://github.com/user-attachments/assets/ddd99306-c241-4e61-9be4-f67269f28511)</td></tr></tbody></table></td></tr></tbody></table>|

### Beeble  
<img width="263" height="209" alt="image" src="https://github.com/user-attachments/assets/24f56cc3-a85a-491e-ba91-3492cbf131a9" />

Beeble is just a fun little guy that will hang out around your project and emote whenever you perform an action. You can also click on it for fun effects!