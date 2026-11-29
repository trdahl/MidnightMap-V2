✨ MidnightMap V2 – Navigation Edition

MidnightMap started as a simple project to clean up the default World of Warcraft minimap.

With Version 2.1.0, MidnightMap has grown into something much more than a traditional minimap replacement.

Underneath the interface is a modular runtime with dedicated systems for appearance, themes, movement, visibility, minimap elements, presets, zoom, calendar integration, addon-button management and now a fully integrated Midnight Navigation HUD.

The result is a lightweight, highly customizable minimap and navigation experience designed to feel like a natural part of World of Warcraft.

Your minimap. Your navigation. Your way.

🧭 Introducing the Midnight Navigation HUD

New in Version 2.1.0, MidnightMap introduces a fully integrated dynamic navigation compass designed to bring essential navigation information directly into your field of view.

Instead of constantly looking at your minimap, the Navigation HUD helps you stay focused on the world around your character.

The Navigation HUD is completely optional and can be positioned, customized and enabled independently of the minimap.

Dynamic Compass

The compass responds dynamically to your character's direction, providing a clear and intuitive overview of your surroundings.

Features include:

Dynamic heading updates
Cardinal and intermediate directions
Major and minor compass markings
Adjustable field of view
Customizable compass width and height
Adjustable opacity
Optional heading display
Independent positioning
Lock and unlock controls
Midnight theme integration

Create anything from a minimal navigation strip to a detailed information-rich compass.

🎯 Quest & Waypoint Navigation

Follow your destination directly from the Navigation HUD.

Supported navigation features include:

Quest objective navigation
Player-created waypoints
Directional destination markers
Distance indicators
Automatic destination updates
Destination prioritization
Customizable navigation markers

The Navigation HUD provides directional guidance without requiring you to constantly open the world map.

📍 Points of Interest

Discover useful locations around your character through the integrated POI system.

Supported points of interest include:

Rare encounters
Treasures
Flight points
World quests
Supported map points of interest

Customize how nearby locations are presented with:

Adjustable detection range
Maximum visible markers
Individual POI visibility controls
Distance indicators
Marker prioritization
Marker overlap handling
Interactive marker tooltips

The POI system uses cached information and controlled refresh intervals to avoid unnecessary map queries.

🎨 Navigation Appearance Studio

Make the Navigation HUD match the rest of your interface.

Customize supported visual elements with:

Compass colors
Marker colors
Marker sizes
Font selection
Font sizes
Font outlines
Background transparency
Border appearance
SharedMedia font support
Live visual feedback

Navigation markers use original Midnight graphics designed to complement the Midnight UI family.

✥ Navigation Layout Studio

The Navigation HUD includes its own visual layout editor.

Features include:

Independent HUD positioning
Drag-and-drop movement
Alignment grid
Optional snapping
Position controls
Live preview
Reset position
Saved layout settings

Position your compass wherever it feels most natural.

🎛️ Navigation Presets

Quickly change the presentation of your Navigation HUD using dedicated appearance presets.

Presets provide a starting point for customization without requiring you to configure every individual setting manually.

Choose a presentation, fine-tune the appearance and make it your own.

One minimap. One compass. Two independently configurable systems.

🎨 Complete Appearance Control

Build a minimap that actually matches your UI.

Circle or Square

Switch instantly between:

Classic Circle
Pixel-clean Square

Both shapes use the same V2 Appearance Engine, so your colors, borders, opacity and themes remain consistent when switching between them.

Custom Borders

Control:

Border thickness
Border opacity
Custom border color
Class-colored borders
Theme-controlled borders

Changes are applied live without requiring /reload.

Background Customization

Fine-tune the minimap background with:

Custom RGB colors
Transparency
Theme integration

Appearance updates use MidnightMap's targeted refresh system so changing one setting doesn't unnecessarily rebuild the entire minimap.

🌙 Midnight Theme Engine

MidnightMap includes its own theme system designed to integrate with the wider Midnight addon family.

Built-in themes include:

Midnight Razor
Midnight Dark
Midnight Classic

You can let MidnightMap use its own local theme or follow the active MidnightShared global theme for a consistent appearance across supported Midnight addons.

Theme Studio

The Theme Studio provides:

Visual theme presets
Global or local theme control
Live appearance updates
Theme-aware configuration UI
Live minimap preview
Custom appearance overrides

Choose a preset and then customize it to make the minimap your own.

🎨 Midnight Color Editor

MidnightMap doesn't rely on Blizzard's standard color-picker interface.

V2 includes a custom Midnight-styled color editor with:

RGB controls
HEX color input
Live color preview
Border transparency
Background transparency
Live minimap updates
Revert / Cancel controls
Movable color-picker window
Saved window positioning

See your changes as you make them.

No /reload.

🗺️ Minimap Controls

Clean up the Blizzard minimap while keeping the functionality you need.

Control the visibility of:

Blizzard minimap artwork
Zone text
Clock
Tracking button
Addon compartment
Top border
Calendar indicator
Mail indicator
Instance / difficulty information

The minimap itself can also be freely positioned and locked when you're finished.

The Navigation HUD remains independently configurable, allowing you to customize both systems without forcing them into a fixed layout.

📍 Minimap Elements V2

MidnightMap can add useful information directly around your minimap while keeping each element independently configurable.

Available elements include:

Coordinates
Zone Text
Zone + Subzone
Clock
Mail Indicator
Instance / Difficulty Information

Each supported element can be enabled or disabled independently.

Typography Studio

Customize supported text elements with:

Font selection
Font size
Font outline
Global typography
Per-element typography
SharedMedia font support
Live preview

Create a consistent visual experience across your minimap and Navigation HUD.

✥ Edit Layout Mode

MidnightMap includes a visual layout editor for supported minimap elements.

Enter Edit Layout mode to reposition elements directly around the minimap.

Features include:

Independent element positioning
Drag-and-drop movement
Optional snapping
Saved positions
Reset Positions
Immediate visual feedback

Once everything is where you want it, leave Edit Mode and MidnightMap remembers the layout.

🎛️ Presentation Presets

V2 includes complete presentation presets for quickly changing the overall minimap setup.

Built-in presets include:

Midnight
Minimal
Compact
Streamer
Information

Presets are deliberately scoped so they don't unnecessarily overwrite unrelated customization.

Resolution / Layout Presets

Quick layout presets are also available for:

1080p
1440p
4K

MidnightMap creates restore information when applying presets so you can return to your previous setup.

🔍 Mousewheel Zoom

Use the mouse wheel directly over the minimap to zoom in and out.

Auto Zoom Reset

Optionally let MidnightMap automatically restore your normal zoom level after a configurable delay.

No more accidentally leaving the minimap zoomed all the way in.

📅 Smart Calendar

MidnightMap can keep the Calendar button hidden during normal gameplay while automatically making it available when you have a pending calendar invitation.

Clean when you don't need it.

Visible when you do.

🧩 Button Manager V2

MidnightMap includes a dedicated system for managing third-party addon minimap buttons.

Instead of leaving dozens of addon icons scattered around your minimap, supported buttons can be collected into a separate Midnight-styled Button Box.

The Button Manager can:

Discover supported addon minimap buttons
Detect LibDBIcon launchers
Detect supported late-created addon buttons
Collect buttons into a dedicated Button Box
Reposition the Button Box
Change addon icon size
Choose the default bar side
Lock the Button Box
Auto-hide the Button Box
Manually rescan for buttons
Exclude selected buttons
Prevent duplicate collection

Compatibility handling is included for addons such as:

Hindsight
All The Things
HandyNotes
LibDBIcon-based addons

Blizzard minimap controls such as Tracking, Calendar, Mail, Queue and Difficulty controls are protected from Button Manager capture.

The compatibility layer also avoids taking ownership of protected or forbidden frames.

🔤 SharedMedia Integration

MidnightMap supports LibSharedMedia, allowing compatible fonts from your installed media libraries to be used throughout supported minimap and navigation elements.

Customize the typography of your interface without being restricted to a single predefined font.

SharedMedia support includes:

Minimap coordinates
Zone and subzone text
Clock
Supported minimap information elements
Navigation compass typography
Navigation distance indicators
Use your favorite fonts to create a consistent appearance across your entire interface.
⚡ Lightweight & Responsive

MidnightMap V2 isn't built around repeatedly rebuilding the entire minimap whenever something changes.

Its targeted refresh architecture allows individual systems to update independently.

For example:

Scale changes update scaling
Border changes update border visuals
Theme changes update theme visuals
Element changes update elements
Layout changes update layout
Button changes update Button Manager
Navigation changes update the relevant HUD components

This helps keep configuration changes, sliders, themes and presets responsive without unnecessary work.

Button discovery uses bounded scans rather than permanent polling, while the Navigation HUD uses controlled update intervals, cached map information and reusable visual elements.

The Navigation HUD is designed to avoid unnecessary background processing when disabled.

More functionality doesn't have to mean more unnecessary work.

📊 Performance Diagnostics V2

MidnightMap includes an integrated performance diagnostics system designed to help identify potential performance problems and provide measurable information about addon activity.

The improved V2.1.0 profiler includes:

Function call counters
Total execution time
Average execution time
Maximum execution time
Navigation HUD profiling
POI system profiling
Minimap element profiling
Event processing diagnostics
Accurate measurement duration
Automatic profiler cleanup after recording

Available commands:

/mmperf start – Start recording
/mmperf stop – Stop recording
/mmperf report – Display recorded results
/mmperf reset – Clear performance counters

Performance diagnostics are intended for testing and troubleshooting and do not need to be enabled during normal gameplay.

Release Quality Assurance

MidnightMap V2.1.0 has completed 25/25 public release acceptance tests, covering minimap functionality, navigation, configuration, persistence, compatibility and performance.

During release testing:

No Lua errors were reported
No taint or blocked actions were reported
No noticeable FPS regressions were reported
Navigation and minimap functionality passed the release checklist

Performance and stability remain central priorities throughout MidnightMap development.

⚡ Built for Midnight

MidnightMap V2 has been reorganized around a modular architecture rather than one large minimap script.

Dedicated systems handle:

Appearance
Shape
Themes
Movement
Visibility
Elements
Typography
Layout editing
Presets
Zoom
Calendar
Launcher
Button management
Compatibility
Refresh handling
Dynamic compass
Quest navigation
Waypoint navigation
POI intelligence
Navigation appearance
Performance diagnostics

This allows individual parts of MidnightMap to update without unnecessarily rebuilding everything else.

The goal is simple:

Keep MidnightMap responsive, maintainable and lightweight as it grows.

⚙️ Configuration

Open MidnightMap with:

/mm

The V2 configuration interface contains dedicated pages for:

General
Appearance
Theme
Elements
Presets
Buttons
Navigation
Advanced
About

The configuration window adapts to the content of each page, providing access to both essential settings and more advanced customization options.

Most appearance, layout, theme and element changes happen immediately.

No reload required for most visual changes.

🛡️ WoW 12.1 Ready

MidnightMap V2.1.0 – Navigation Edition is designed for:

World of Warcraft Retail: Midnight

Supported client versions:

Retail 12.1.0
Retail 12.1.5

The V2 runtime includes compatibility safeguards for modern WoW APIs, protected frames, forbidden frames and third-party minimap interactions.

Special compatibility handling is also included for Leatrix Plus minimap modifications.

MidnightMap is developed with stability, compatibility and performance as core priorities.

🌌 Part of the Midnight UI Family

MidnightMap is being developed as part of the broader Midnight addon ecosystem, with a shared visual language and architecture across supported Midnight addons.

The Midnight addon family includes:

MidnightMap – Minimap & Navigation HUD
MidnightUnitFrames – Customizable unit frames
MidnightNameplates – Modern nameplate replacement
MidnightObjective – Objective tracking
MidnightCombat – Combat information and cooldown tracking
MidnightChat – Modern chat experience
MidnightZone – Zone information
MidnightXP – Experience and progression tracking
MidnightMuter – Sound management

When MidnightShared is available, MidnightMap can participate in the shared Midnight theme system.

Every Midnight addon is designed to remain independently usable, allowing you to build your interface around the features you actually want.

The long-term goal is simple:

One design language. One consistent experience. Multiple independent addons.

Use only the Midnight addons you want while keeping a cohesive interface.

🚀 What's New in V2.1.0?

The Navigation Edition represents the next major step in MidnightMap development.

Highlights include:

Integrated Midnight Navigation HUD
Dynamic directional compass
Quest and waypoint navigation
Points of interest
Rare encounter and treasure markers
Customizable navigation appearance
Original Midnight navigation graphics
Navigation Layout Studio
Navigation presentation presets
SharedMedia typography integration
Improved performance diagnostics
Improved profiler accuracy
Modular navigation architecture

All the familiar minimap customization features from MidnightMap V2 remain available.

The Navigation HUD is an addition to the MidnightMap experience, not a replacement for the minimap you already know.

Keep your minimap. Add a compass. Customize both.

❤️ About MidnightMap

MidnightMap is a personal project I've wanted to create since I started playing World of Warcraft nearly 21 years ago.

What began as an idea for a cleaner minimap has gradually turned into one of my favorite projects to work on.

V2 represented the direction I always wanted for it: lightweight underneath, deeply customizable when you want it, and designed to feel like a natural part of World of Warcraft.

With the Navigation Edition, that vision has grown even further.

I wanted to create a navigation experience that complements the game rather than distracting from it. Something that gives you useful information while allowing you to spend more time looking at the world around your character.

MidnightMap will continue to evolve, but its original philosophy remains unchanged.

Clean visuals. Meaningful customization. Responsive performance.

Thank you to everyone who downloads, tests, reports issues and supports the continued development of MidnightMap and the Midnight addon family.

🛠️ Support & Feedback

Found a bug, compatibility problem or have an idea for MidnightMap?

Feedback is always welcome.

When reporting an issue, please include your MidnightMap version, World of Warcraft version and any relevant Lua errors or performance diagnostics.

GitHub – MidnightMap V2

Developed by Arrakeen @ Bronzebeard (EU)

Copyright © 2026
