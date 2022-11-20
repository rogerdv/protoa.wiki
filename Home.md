Welcome to the protoa wiki!

# character scene structure (player/NPC):

### Base scene: 
just the model geometry/materials+BoneAttachments

### Player/NPC template scene: 
Root node is CharacterBody3D, contains the entity script (gameplay data, logic, etc) and NavigationAgent3D.

The template scene should operate independently of the visual scene.