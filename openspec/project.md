# Project Context

## Purpose
Documentation and archive repository for comma.ai hardware products. This repo serves as the central reference for hardware specifications, wiring diagrams, and product information for devices sold through the comma shop.

## Tech Stack
- Markdown documentation
- Hardware schematics (PDF, images)
- No software build system

## Project Conventions

### Documentation Style
- Each hardware product has its own directory with a README.md
- Use HTML tables for feature specifications (release date, SOC, connectivity, deprecation status)
- Reference images from the repo using full GitHub URLs: `https://github.com/commaai/hardware/blob/master/...`
- Keep documentation concise and focused on specifications

### Naming Conventions
- Directories: lowercase with underscores (e.g., `comma_three`, `comma_3X`)
- Device names in docs: proper case with spaces (e.g., "comma three", "comma 3X")
- Panda variants: named by color (red, black, grey, white)
- Codenames: used in firmware references (e.g., "tici" for comma three)

### Git Workflow (GitFlow)
- Production branch: `master`
- Integration branch: `develop`
- Feature branches: `feature/<name>` (branch from and merge to `develop`)
- Release branches: `release/<version>` (branch from `develop`, merge to both `master` and `develop`)
- Hotfix branches: `hotfix/<name>` (branch from `master`, merge to both `master` and `develop`)
- Commit messages: concise, descriptive of changes
- No CI/CD pipeline for this documentation repo

## Domain Context

### Hardware Product Lines
- **Devices**: comma 3X (current), comma three, comma two, comma four, eon (deprecated)
- **Interfaces**: panda (CAN/USB adapters), giraffe (car-specific adapters)
- **Accessories**: harness (car connectors), pedal (gas interceptor), comma power

### Related Projects
- [openpilot](https://github.com/commaai/openpilot) - Driver assistance software that runs on comma devices
- [panda firmware](https://github.com/commaai/panda) - Firmware for panda CAN interfaces
- [AGNOS](https://github.com/commaai/agnos) - Ubuntu-based OS for comma devices

### Key Concepts
- **CAN bus**: Controller Area Network, the communication protocol used in vehicles
- **OBD-C**: USB-C based connection standard for car interfaces
- **Harness box**: Adapter between car harness and comma device with relay control

## Important Constraints
- Hardware schematics should only be published for open-source products
- Deprecation status must be clearly documented for legacy hardware
- Links to comma shop should use `https://comma.ai/shop`

## External Dependencies
- [comma shop](https://comma.ai/shop) - Hardware sales
- [flash.comma.ai](https://flash.comma.ai/) - Device firmware flashing tool
- [comma.ai/jobs](https://comma.ai/jobs) - Hiring page referenced in README
