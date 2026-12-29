---
title: Meerkat (Parts & Repairs)
tableOfContents:
  minHeadingLevel: 2
  maxHeadingLevel: 2
---

Several components in your Meerkat can be upgraded or replaced as necessary. Power the machine off and unplug all peripherals before working with any internal components.

There are minor differences in the chassis and components based on your Meerkat's exact model:

- **meer11-c:** Core model
- **meer11-cu:** Core Ultra (also known as just Ultra) models
    - Additional differences between the Core Ultra 5 and Core Ultra 7 variants

General component locations are the same between models unless otherwise specified.

## Opening the bottom panel:

The bottom panel can be opened to access the internal components.

**Tools required:** Cross-head (Phillips) screwdriver  
**Time estimate:** 1 minute  
**Difficulty:** Easy <span style="color:green;">●</span>  

### Steps to open the bottom panel:

1. Place the machine lid-side down.
    - Use a soft surface (such as a towel) to avoid scratches.
2. Pull up on the rectangular latch.

![Bottom panel latch](./img/bottom-latch.avif)

3. Flip the bottom panel open.
    - The side opposite the latch is hinged, and will not come away from the chassis.

## Replacing an M.2 drive:

The Meerkat 11's storage capacity depends on the model.

- meer11-c (Intel Core 3 processor): 1 slot total (supports PCIe NVMe Gen 4).
- meer11-cu (Intel Core Ultra 5 or Core Ultra 7 processor): two slots total.
    - Primary slot supports PCIe NVMe Gen 5.
    - Secondary slot supports PCIe NVMe Gen 4.

**Tools required:** Cross-head (Phillips) screwdriver  
**Time estimate:** 5 minutes  
**Difficulty:** Easy <span style="color:green;">●</span>  

### Steps to replace an M.2 drive:

1. Follow the steps above to [open the bottom panel](#opening-the-bottom-panel).
2. Free the drive from its retaining mechanism.
    - **meer11-c:** pull the black retaining pin out of the mounting hole.
    - **meer11-cu:** rotate the blue clip clockwise until it's no longer overlapping the drive.

![M.2 storage drives](./img/m2-slots.avif)

3. Remove the old drive from the slot and insert the new drive into the slot.
4. While holding the end of the new drive down, secure the new drive in place as necessary.
    - **meer11-c:** reinstall the black retaining pin into the mounting hole.
    - **meer11-cu:** rotate the blue clip counter-clockwise until it overlaps the drive.

## Replacing the RAM:

The Meerkat 11 Core supports up to a 48GB (1x48GB) DDR5 SO-DIMM running at 5600MHz, while the Meerkat 11 Ultra supports up to 96GB (2x48GB). If you've purchased new RAM, need to replace your RAM, or are reseating your RAM, follow these steps.

**Tools required:** Cross-head (Phillips) screwdriver  
**Time estimate:** 5 minutes  
**Difficulty:** Easy <span style="color:green;">●</span>  

### Steps to replace the RAM:

1. Follow the steps above to [open the bottom panel](#opening-the-bottom-panel).
2. Pull the small tabs on both sides of the RAM away from the RAM stick simultaneously. The RAM should spring up to an angle.
    - On the Ultra (meer11-cu) models, a second slot is located below the first one; remove the top RAM stick to access the bottom one.

![RAM latches](./img/ram-slots.avif)

3. Remove the RAM from the slot.
4. Insert the new RAM (or reseat the existing RAM) by placing it in the keyed slot and pressing down until it clicks into place.

## Replacing the wireless card:

Your Meerkat's WiFi and Bluetooth are both handled by the same module. It is a standard M.2 2230 slot with PCIe and USB interfaces (E-key).

**Part numbers:**
- Preinstalled wireless card: Intel `BE211`

**Tools required:** Cross-head (Phillips) screwdriver, 5.0 mm hex socket  
**Time estimate:** 15 minutes  
**Difficulty:** Medium <span style="color:orange;">●</span>  

### Steps to replace the WiFi/Bluetooth module:

1. Follow the steps above to [open the bottom panel](#opening-the-bottom-panel) and (for Ultra models) [remove the M.2 drive from Slot 2](#replacing-an-m2-drive), if installed.
2. Remove any clear tape securing the antennas.
3. Gently remove the two antennas (highlighted yellow below) by pulling them up and away from the wireless card.

![Wireless card](./img/wireless-card.avif)

4. Remove the wireless card screw.
5. The wireless card will pop up at an angle. Remove the card from the M.2 slot.
6. Insert the new wireless card into the M.2 slot at an angle.
7. Replace the retaining screw (including the nut underneath and the plastic clip and spring, if the pieces separated while removing them).
8. Attach the two antennas by aligning the circular fittings and pressing onto the wireless card. The connectors will snap into place.
    - The white wire (on the Core model) or wire with a white stripe (on Ultra models) connects to the `1` header, while the solid black wire connects to the `2` header.
    - Use caution when attaching the connectors; the pins can bend, break, or snap.
9. Optionally replace any clear tape securing the antennas.
10. Reinstall the M.2 drive into Slot 2 (if necessary) and close the bottom panel.

## Removing the top cover:

The black plastic top cover of the Meerkat (which includes a System76 logo sticker by default) can be removed from the rest of the chassis.

**Tools required:** None   
**Time estimate:** 1 minute  
**Difficulty:** Easy <span style="color:green;">●</span>  

### Steps to remove the top cover:

1. Pull the top cover off of the chassis, starting at the gap in the back.

![Top cover removal](./img/top-cover-removal.avif)

## Replacing the bottom fan:

The Core Ultra 7 model contains an additional fan at the bottom of the chassis, which can be removed to clean or to replace.

**Part numbers:**
- Bottom fan: FCN `DFS5K12304363W`

**Tools required:** Cross-head (Phillips) screwdriver  
**Time estimate:** 25 minutes  
**Difficulty:** High <span style="color:red;">●</span>  

### Steps to replace the bottom fan:

1. Follow the steps above to [open the bottom panel](#opening-the-bottom-panel).
2. Unscrew the two fan screws.

![Bottom fan screws & connector](./img/fan-bottom.avif)

3. Unplug the fan connector.
4. Lift the fan off of the bottom panel.
5. Screw in the new fan (or reinstall the existing fan).
    - The silver side of the fan casing should be visible, and the rounded side of the casing sits below the M.2 heatsink plate.
6. Plug the new fan into the `FAN` header on the motherboard.
7. Close the bottom panel.

## Removing the motherboard:

Removing the motherboard is necessary for replacing the CMOS battery, cooling fan, and thermal paste.

**Tools required:** Cross-head (Phillips) screwdriver  
**Time estimate:** 20 minutes  
**Difficulty:** High <span style="color:red;">●</span>  

### Steps to remove the motherboard:

1. Follow the steps above to [open the bottom panel](#opening-the-bottom-panel), [remove the SSD from slot 2 fixme](#replacing-an-ssd) (if present), [disconnect the antenna wires from the wireless card](#replacing-the-wireless-card), and [disconnect the bottom fan](#replacing-the-bottom-fan) (if present).
2. Carefully pull the antenna wires out from the cutout at the side of the motherboard (for the Core model) or the white channels attached to the motherboard (for the Ultra models).

![Wireless card antenna wire channels](./img/wireless-card-antenna-wires.avif)

3. **For the Ultra models only:** Unscrew the four screws holding the bottom panel's hinge onto the rest of the chassis.

![Bottom panel screws](./img/bottom-panel-screws.avif)

4. **For the Ultra models only:** Unhook the bottom panel and pull it off of the chassis.
5. Unscrew the four motherboard screws.

![Motherboard screws](./img/motherboard-screws.avif)

6. Pull the motherboard out of the chassis.
    - For the Core model, pull the side with the power button out first, then pull the back ports away from the chassis before removing the motherboard. It may be necessary to flex the front of the chassis outward to provide clearance for the front ports.
    - For the Ultra models, it may be necessary to flex the front and/or back side of the chassis outwards to provide clearance for the ports.
7. If you're replacing the motherboard, move any desired components (such as RAM or SSDs) from the old motherboard to the new one.
8. Place the motherboard back into the chassis.
    - Ensure the wireless antenna wires are clear of the motherboard when placing it into the chassis.
    - For the Core model, 
    - For the Ultra models, it may be necessary to flex one or both long sides of the chassis outwards to provide clearance for the ports.
9. Reinstall the four motherboard screws.
10. Reinstall the four bottom panel screws (if necessary).
11. Reconnect the antenna wires to the wireless card and reroute it through the appropriate channel(s) in the motherboard.
12. Reinstall the SSD into Slot 2 (if necessary).

## Replacing the top fan:

The main cooling fan can be removed to clean dust out of the cooling system, or to access components underneath it, like the CPU heatsink or the CMOS battery. The fan can also be replaced if it's failed or become excessively noisy.

**Part numbers:**
- Core model top fan: AVC `BAZC0810R5HY013`
- Ultra model top fan: FCN `DFSS5M22S15K87V`
    - The Core Ultra 7 model includes an additional heatsink attachment that the Core Ultra 5 model doesn't have, but uses the same fan model.

**Tools required:** Cross-head (Phillips) screwdriver  
**Time estimate:** 25 minutes  
**Difficulty:** High <span style="color:red;">●</span>  

### Steps to replace the top fan:

1. Follow the steps above to 
2. Unscrew the two fan screws.
    - **Ultra models only:** The fan screws are held captive, and will not come away from the fan when fully loosened.

![Top fan screws & connectors](./img/fan-top.avif)

3. Unplug the fan connector.
4. Pull the fan away from the heatsink.
    - **Core model only:** The black tape holding the fan onto the heatsink can be peeled away with the fan.

## Replacing the heatsink and thermal paste:

Thermal paste helps facilitate heat transfer between the CPU and the cooling equipment. Depending on your climate and the age of the machine, replacing the thermal paste between the CPU and the heatsink may help the system run cooler.

**Tools required:** Cross-head (Phillips) screwdriver  
**Time estimate:** 30 minutes  
**Difficulty:** High <span style="color:red;">●</span>  

### Steps to replace the heatsink and thermal paste:

1. Follow the steps above to 
2. Loosen the four heatsink screws.
    - The screws are held captive and will not completely separate from the heatsink.
    - **Core model:** Loosen the screws in diagonal pairs.
    - **Ultra models:** Loosen the screws in the order of the stamped numbers (starting with #1, then #2, and continuing until #4).

![Heatsink screws](./img/heatsink-screws.avif)

3. Gently lift the heatsink off of the motherboard. It may take some pressure to break the seal of the thermal paste.
4. Using a paper towel, clean the old thermal paste off of the heatsink and CPU. You may also use a small amount of rubbing alcohol if the old paste is dried or difficult to remove.

![Heatsinks and motherboards, before & after cleaning](./img/thermal-paste-removal.avif)

5. Apply a small line of thermal paste directly onto each of the CPU chips.<!--! [Thermal paste applied to CPU](./img/thermal-paste-application.webp)-->
6. Replace the heatsink and tighten the four screws in the order of the stamped numbers (starting with #1, then #2, and continuing until #4).
    - For easier installation, partially tighten each screw first, then fully tighten them in the same numbered order.
7. Reinstall the fan, reinstall the motherboard, reconnect the wireless card, reinstall the M.2 drive in Slot 1 (if necessary), reinstall the expansion slot (or placeholder), close the bottom panel, and reinstall the top cover.

<!--## Replacing the CMOS battery:

The CMOS battery supplies power to the system's CMOS chip, where UEFI settings and the computer's hardware clock are stored. If your clock is constantly resetting, your CMOS battery may need to be replaced.

You can also temporarily disconnect the CMOS battery to reset the system's CMOS. Due to the position of the CMOS connector, it's easiest to remove the CMOS battery in order to do this.

**Warning (ingestion hazard):** Keep batteries out of reach of children. Death or serious injury can occur if ingested. If a battery is suspected to be swallowed or inserted inside any part of the body, seek immediate medical attention. In the US, you can also call the National Battery Ingestion Hotline for guidance: [+1 (800) 498-8666](tel:18004988666)

**Part numbers:**
- The CMOS battery is a standard 3V KTS CR2032 battery.

**Tools required:** Cross-head (Phillips) screwdriver  
**Time estimate:** 28 minutes  
**Difficulty:** High <span style="color:red;">●</span>  

### Steps to replace the CMOS battery:

1. Follow the steps above to [remove the top cover](#removing-the-top-cover), [open the bottom panel](#opening-the-bottom-panel), [remove the back expansion slot (or placeholder)](#replacing-an-expansion-card), [remove the M.2 drive from Slot 1](#replacing-an-m2-drive), [unplug the wireless card](#replacing-the-wireless-card), [remove the motherboard](#removing-the-motherboard), and [remove the fan](#replacing-the-fan).
2. Slowly pull the CMOS battery away from where it's adhered to the motherboard.

! [CMOS battery](./img/cmos-battery.webp)

3. Unplug the CMOS battery connector on the reverse side of the motherboard.
    - Black tape may be bridged between the two USB Type-A ports on the motherboard's front edge; in order to free the CMOS battery's cable, peel the black tape off one of the USB Type-A ports.

! [CMOS battery connector](./img/cmos-battery-connector.webp)

4. If you're resetting the CMOS, hold down the motherboard's power button for a few seconds to discharge any residual energy.
5. Stick the new CMOS battery onto the motherboard, then plug the new CMOS battery in and reinstall the fan, reinstall the motherboard, reconnect the wireless card, reinstall the M.2 drive in Slot 1 (if necessary), reinstall the expansion slot (or placeholder), close the bottom panel, and reinstall the top cover.

## Installing the cable keeper:

Your Meerkat comes with an optional cable organizer to help hold cables in place.

**Tools required:** Cross-head (Phillips) screwdriver (optional)  
**Time estimate:** 1 minute  
**Difficulty:** Easy <span style="color:green;">●</span>

#### Steps to install the cable keeper:

1. Screw the Phillips thumbscrew on the cable keeper into the back of the Meerkat.

! [Cable keeper](./img/cable-keeper.webp)

## Mounting with the VESA adapter:

Your Meerkat comes with a VESA mount adapter, which allows it to be mounted on the back of a display. This allows operation as an all-in-one, taking up no additional desk space.

Because the Meerkat mounts to the display's VESA mount, this will only work on displays which aren't already mounted via the VESA mount.

**Tools required:** Cross-head (Phillips) screwdriver  
**Time estimate:** 10 minutes  
**Difficulty:** Easy <span style="color:green;">●</span>  

### Steps to mount with the VESA adapter:

1. Insert the two shoulder screws into the bottom of the Meerkat.

! [VESA mount screws in Meerkat](./img/vesa-screws-meerkat.webp)

2. Use the remaining four screws to attach the VESA mounting plate to the display, using the arrow to guide the orientation.

! [VESA mounting plate on display](./img/vesa-screws-display.webp)

3. Insert the two shoulder screws in the Meerkat into the two holes in the mounting plate (highlighted cyan above), then set the Meerkat down so it hangs on the mounting plate.
    - The Meerkat hangs sideways and can be mounted in either direction.

! [Meerkat on display](./img/vesa-mounted-meerkat.webp)
-->