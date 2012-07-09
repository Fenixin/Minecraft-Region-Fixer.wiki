* **What does Minecraft Region-Fixer do?** It mainly scans Minecraft worlds for erros in the region file structure and also scans for other problems.

* **Does it fix worlds unredable by Minecraft vanilla because a mod inserted strange blocks, etc?** No.

* **Then what can it detect?** It can detect problems in the region file: header problems, chunk header problems, chunk data corrupted problems (wrong CRC) and wrong located chunks. Also, it can checks if a chunk has an unusual amount of entities (zombies, spiders, primed TNT, etc...), this happens sometimes and makes the server to take 100% CPU and hang.

* **Can it fix these problems?** Well, yes, more or less... If the data of a chunk is corrupted then this chunk is lost. Region-Fixer can use a backup of the map to replace it or just delete it, Minecraft will regenerate that chunk when needed and the map will look seamless. Wrong located chunks can be fixed in the same way, replacing it using back-up or by deleting them. And with entities problems it can delete all of them in the problematic chunks.