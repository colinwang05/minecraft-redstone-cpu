# Minecraft Redstone CPU

A fully functional CPU built in Minecraft using redstone logic, including instruction execution, control flow, and basic computation.

---

## Demo Video
`https://www.youtube.com/watch?v=mW6D5sMiiXM`

## Zipped World File
`https://drive.google.com/file/d/17KJZZvsku2bN37rMfrWQAP1VndvQ-t6A/view?usp=sharing`

---

## Report
See `Minecraft Redstone Documentation.pdf` for a detailed explanation of the architecture, components, and design decisions.

---

## How to Load the World in Minecraft

### 1. Unzip the world
- Download `redstone_world.zip`
- Extract it  
- You should get a folder containing files like:
  - `level.dat`
  - `region/`
  - `playerdata/`

---

### 2. Move the folder to your Minecraft saves directory

#### On macOS:
1. Press `Cmd + Shift + G` in Finder  
2. Paste: `~/Library/Application Support/minecraft/saves/`
3. Drag the extracted world folder into `saves`

#### On Windows:
1. Press `Win + R`
2. Type: `%appdata%.minecraft\saves\`

3. Drag the extracted world folder into `saves`

---

### 3. Launch Minecraft
- Open **Minecraft Java Edition**
- Click **Singleplayer**
- Select the world
- Click **Play**

---

## Running Programs

Once you enter the world, there are signs that indicate what to click to run each program.

- Make sure to **right click** when interacting with buttons/controls.
- Incorrect interactions may modify the build.

---

## Recommended: Increase Tick Rate

This CPU is designed to run faster than default Minecraft speed.

1. Open the world
2. Press `/` to open chat
3. Run: `/gamerule randomTickSpeed 100`