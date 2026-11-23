[English](Getting-Started-en) | [简体中文](Getting-Started)

# Getting started

Create a JIV plugin in your NeoForge mod and display a demonstration recipe that turns cobblestone into stone, with a crafting-station entry and ingredient information.

This example adds **display and lookup data only**. It does not register a Minecraft recipe, add a machine, or change crafting rules. Replace the fixed data with your own client-side recipe data when integrating a real mod.

## 1. Add the dependency

JIV **0.0.1-alpha-7** is published to [Eaker Maven](https://maven.eaker.xyz/releases). In a mod project using NeoForge ModDevGradle, add this to `build.gradle.kts`:
