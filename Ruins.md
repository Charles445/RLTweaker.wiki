**Chunk Logger Cleanup**  
Cleans up Ruins' chunk logger regularly.  
This will help performance a bit for particularly large worlds.  
This may cause rare structure collisions.  
_Recommendation: true_  

**Chunk Logger Threshold**  
How many chunks must generate before the cleanup is run.  
The default value should handle most cases well.  
If you are very worried about structure collisions, you can raise this number.  
_Recommendation: 20000_  