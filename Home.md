Welcome to the MageArenaFlagEditor wiki!

# Getting your custom flag

1. Download the `mage_arena_flag_editor.exe` and `palette.bmp` from the [latest release on GitHub Releases](https://github.com/SamJakob/MageArenaFlagEditor/releases/latest).

2. Place both files in the same folder (e.g., create `MageArena` in your Downloads folder and drag both files in).

3. Open Command Prompt or PowerShell (whichever you prefer) and switch to the folder. For example, if you place them in `MageArena` in your downloads folder, you can use the following command:

**Command Prompt:**
```batch
cd %userprofile%\Downloads\MageArena\
```

**PowerShell:**
```powershell
cd $env::USERPROFILE\Downloads\MageArena\
```

4. Read your current custom flag from the game settings (you'll need to have clicked "Save to Disk" in game first):
```powershell
.\mage_arena_flag_editor.exe read
```

5. This will export your flag as `flag.bmp`.

# Setting your custom flag

1. Create your flag...

 - You can either:
   - Create a custom bitmap image (`.bmp`) in a program of your choice
   - Save it as 100x66 resolution and specify 24-bit color depth.
   - Save it next to the program as `custom_flag.bmp`
 - **OR:**
   - Do [steps 1-5 in the above section](#getting-your-custom-flag) to get your existing custom flag,
   - Then just rename it to `custom_flag.bmp`.

2. Write it to the game settings...

```powershell
.\mage_arena_flag_editor.exe write
```

3. Profit! Just click "Load from Disk" in the in-game settings and you should see your custom flag.

You can also check that it's worked by doing `.\mage_arena_flag_editor.exe read` and checking that the `flag.bmp` is now the same as your `custom_flag.bmp`.