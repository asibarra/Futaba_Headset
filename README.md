# Futaba Headset Lighting System  
**Rinzler_builds**

## Project Description  
Developed a custom lighting system for Futaba’s headset from *Persona 5 Royal*.  
- 16-pixel NeoPixel LED ring mounted in helmet  
- Controlled by an Adafruit ItsyBitsy microcontroller  
- Push-button to toggle different lighting animations  
- Modified headset base CAD (original by @DangerousLadies) to integrate electronics  

## Key Features  
- CAD design modifications to include LED bezel & wiring channel  
- Circuit schematic + code for multiple lighting modes  
- Exported STL & STEP files for 3D printing and further customization  

## Challenges & Solutions  
- Challenge: Integrating LED ring into curved helmet surface with minimal wiring exposure  
  - Solution: Modeled internal wiring channel in Fusion 360 and anchored microcontroller placement  
- Challenge: Ensuring push-button switch was reliable and accessible while preserving helmet aesthetics  
  - Solution: Created custom mount in CAD and used low-profile microswitch  

## Files Included  
- `futaba_headset_mod.f3d` — Full Fusion 360 design file  
- `exports/` — STEP & STL exports for printing  
- `code/` — Microcontroller code for LED modes  
- `images/` — Photos of build, wiring, helmet on  

## License  
Model & design files: Creative Commons CC-BY-SA 4.0  
Code: MIT License  
