For patches, you can use the command **/rladvisor** in-game to get a suggestion on how to configure them.  

**Less Collisions**  
Allows some entities to ignore larger entity collisions, dramatically improving performance in packs with large entities.  
This is a configurable JSON located in the config/rltweaker folder. Defaults for vanilla and some mods have been provided.  
This is _highly recommended_ if you have a mod in your pack that changes the World.MAX_ENTITY_RADIUS setting.  
Notable examples include: Lycanites Mobs, Advanced Rocketry, Immersive Railroading  
This will cause a performance decrease in packs that do not change that setting, though, so check /rladvisor first.  
_Recommendation: Use /rladvisor and follow its instructions_

**Particle Threading**  
Prevents mods from adding particles incorrectly and breaking the particle system.  
_Recommendation: true_