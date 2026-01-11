# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the comma.ai hardware documentation and archive repository. It contains:
- Documentation and specifications for comma.ai hardware products
- Hardware schematics and wiring diagrams
- No software code to build or test

## Repository Structure

```
hardware/
├── comma_3X/        # Current flagship device (Snapdragon 8 Gen 3)
├── comma_three/     # Previous generation (codename: tici, Snapdragon 845)
├── comma_two/       # Legacy device (codename: tici)
├── comma_four/      # Next generation device
├── comma_zero/      # Entry-level device
├── eon/             # Original comma device (deprecated)
├── neo/             # Development platform
├── body/            # comma body robot
├── panda/           # CAN/USB car interfaces (red, black, grey, white variants)
├── giraffe/         # Car-specific adapters (honda, toyota, hyundai, subaru, fca, ford)
├── harness/         # Car harness connectors and wiring diagrams
├── pedal/           # comma pedal (gas interceptor)
├── tools/           # Hardware debugging tools (panda_debug, paw, key)
└── openspec/        # Spec-driven development configuration
```

## Hardware Naming Conventions

- **Devices**: comma 3X, comma three, comma two, eon
- **Interfaces**: pandas named by color (red, black, grey, white)
- **Codenames**: tici (comma three), used in firmware references

## Key External Resources

- [comma shop](https://comma.ai/shop) - Purchase hardware
- [flash.comma.ai](https://flash.comma.ai/) - Device firmware flashing
- [openpilot](https://github.com/commaai/openpilot) - Software that runs on these devices
- [panda firmware](https://github.com/commaai/panda) - CAN interface firmware

## When Adding Hardware Documentation

- Follow existing README.md structure with feature tables
- Include images from the repo (reference as `https://github.com/commaai/hardware/blob/master/...`)
- Document: release date, codename, cameras, SOC, connectivity, deprecation status

<!-- OPENSPEC:START -->
# OpenSpec Instructions

These instructions are for AI assistants working in this project.

Always open `@/openspec/AGENTS.md` when the request:
- Mentions planning or proposals (words like proposal, spec, change, plan)
- Introduces new capabilities, breaking changes, architecture shifts, or big performance/security work
- Sounds ambiguous and you need the authoritative spec before coding

Use `@/openspec/AGENTS.md` to learn:
- How to create and apply change proposals
- Spec format and conventions
- Project structure and guidelines

Keep this managed block so 'openspec update' can refresh the instructions.

<!-- OPENSPEC:END -->