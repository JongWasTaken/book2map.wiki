This page lists important information for Minecraft server owners.  
All configuration directories will be created automatically on first launch.  
  
## Regarding Fonts
Book2Map can use both installed system fonts and owner-added fonts. The server owner needs to install any wanted fonts themselves.  
Starting with Version 1.0.3, Monocraft is bundled with Book2Map and will be used as the default font. It does not need to be installed manually anymore.  
  
To install a font:  
- Download your desired monospaced TTF font.
- Move it to `config/book2map/fonts`.
- That's it!
  
**Any font can be installed this way, though you should make sure that all fonts are monospaced and in the TTF file format!**  
**While non-monospaced fonts will load, they WILL look ugly!**

## Setting up `background-texture` effect
Textures are expected to be PNG files, stored in `config/book2map/textures/`.  
  
As the server owner, it is your job to put the actual texture files there.  
However, there are no limits on _what exactly_ you put in that directory.  
My recommendation is to simply use vanilla resource-pack textures, but you could totally use 3rd-party resource-packs or even completely unrelated images.  
  
Assuming you want to use vanilla textures:
- Get a copy of the vanilla resource-pack. This can be done by extracting it from the actual client game files, or by finding it on the internet.
- Extract the contents of `assets/minecraft/textures/block` into `config/book2map/textures`.
- That's it!