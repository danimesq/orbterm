# Redox ARMv7 OrbTerm porting notes

This document tracks validation of OrbTerm, the Orbital terminal, on Redox
ARMv7-A / AArch32. The initial target is the Allwinner H3 / Cortex-A7 Orange
Pi One, with QEMU used for early testing.

## Project scope

OrbTerm is a graphical terminal for the Orbital desktop. Its ARMv7 readiness
depends on the Redox system-call and event interfaces, OrbClient rendering,
font/resource availability, and the desktop input path.

## Porting and validation checklist

- Compile OrbTerm and its dependencies for the Redox ARMv7 target.
- Verify the Redox event, terminal, process, and syscall interfaces on AArch32.
- Exercise text rendering, scrolling, selection, keyboard input, resize events,
  window focus, and terminal process lifecycle.
- Check fonts and other resources are available in the ARMv7 system image.
- Validate startup and interaction in QEMU before recording Orange Pi One
  hardware results.

## Status

**Not yet validated for Redox ARMv7.** Host SDL2 behavior, where available,
does not establish that the Orbital/Redox backend is ready on AArch32.
