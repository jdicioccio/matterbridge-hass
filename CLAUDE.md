# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

matterbridge-hass is a Matterbridge plugin that bridges Home Assistant devices to the Matter protocol. It's a TypeScript ESM module that converts HA entities (lights, switches, sensors, etc.) into Matter-compatible devices for Apple Home, Google Home, Alexa, and other Matter controllers.

## Build & Development Commands

```bash
npm run build              # TypeScript compile (dev, with source maps)
npm run buildProduction    # Production build (minified, no maps)
npm run clean              # Remove dist/ and build info
npm run watch              # TypeScript watch mode

npm run test               # Jest (primary test runner, 100% coverage enforced)
npm run test:watch         # Jest watch mode
npm run test:coverage      # Jest with coverage report

npm run lint               # ESLint (strict, 0 warnings allowed)
npm run lint:fix           # ESLint auto-fix
npm run format             # Prettier write
npm run format:check       # Prettier check

npm run reset              # Full clean + install + link matterbridge + build
npm run softReset          # Install + link matterbridge + build
```

Run a single test file:
```bash
cross-env NODE_OPTIONS="--experimental-vm-modules --no-warnings" jest --maxWorkers=100% src/converters.test.ts
```

The `--experimental-vm-modules` flag is required because the project uses ESM modules with ts-jest.

## Architecture

### Data Flow

```
Home Assistant  ←WebSocket→  HomeAssistant class  ←Events→  HomeAssistantPlatform  →  MutableDevice  →  Matter Endpoints
                              (homeAssistant.ts)              (module.ts)              (mutableDevice.ts)   (Matterbridge)
```

Bidirectional sync: HA state changes propagate to Matter attributes; Matter commands translate to HA service calls.

### Core Files (src/)

- **module.ts** — `HomeAssistantPlatform` extends `MatterbridgeDynamicPlatform`. Entry point exported as default function `initializePlugin()`. Manages HA connection lifecycle, device discovery, filtering pipeline, state subscriptions, and command routing.
- **homeAssistant.ts** — `HomeAssistant` class (EventEmitter). WebSocket connection to HA with auto-reconnect. REST API for initial state fetch. Defines all HA interfaces (`HassDevice`, `HassEntity`, `HassState`, `HassConfig`, `HassArea`, `HassLabel`).
- **mutableDevice.ts** — `MutableDevice` builder pattern. Accumulates device types, clusters, command handlers, and subscribe handlers, then creates the Matter endpoint on demand. Central abstraction for deferred endpoint creation.
- **converters.ts** — Arrays of converter definitions mapping HA domains/states to Matter device types/clusters and vice versa. Also contains unit conversion functions (mireds↔kelvin, temperature, pressure).

### Entity Handlers (decorator pattern, each configures a MutableDevice)

- **control.entity.ts** — Controllable devices: switch, light, lock, fan, cover, climate, valve, vacuum
- **sensor.entity.ts** — Sensors: temperature, humidity, pressure, illuminance, power, energy, etc.
- **binary_sensor.entity.ts** — Binary sensors: contact, motion/occupancy, leak, smoke, CO, battery
- **event.entity.ts** — Events: automation, scene, script (as triggerable outlets)

### Key Patterns

- **Converter arrays**: `hassCommandConverter`, `hassUpdateStateConverter`, `hassUpdateAttributeConverter`, `hassDomainSensorsConverter`, `hassDomainBinarySensorsConverter`, `hassDomainEventConverter` — each is an array of objects with matching criteria and conversion logic.
- **Filtering pipeline** in module.ts: disabled/hidden → area → label → whitelist → blacklist → entity blacklist → device entity blacklist → split entities.
- **Builder pattern** (MutableDevice): call `addDeviceType()`, `addClusterServer()`, `addCommandHandler()`, `addSubscribeHandler()` progressively, then `createEndpoint()` materializes everything.

## Testing

- **Jest** is the primary test runner. Tests are colocated (`*.test.ts` next to source files).
- **100% coverage** is enforced (lines, functions, branches, statements).
- Mock data lives in `src/mock/homeassistant.json` (comprehensive HA state snapshot).
- Tests use Matterbridge's jestutils: `setupTest`, `createMatterbridgeEnvironment`, `destroyMatterbridgeEnvironment`.
- Vitest is also configured (`.spec.ts` files, `vitest run`) but Jest is the primary runner.

## Code Style

- **Print width**: 180 characters (Prettier)
- **Single quotes**, trailing commas everywhere
- **Node protocol required** for builtins (e.g., `import fs from 'node:fs'`)
- **Unused variables**: prefix with `_` to suppress lint errors
- ESLint uses flat config format (eslint.config.js)

## CI

GitHub Actions tests across Node 20, 22, 24 on Ubuntu, Windows, and macOS. CI clones and links matterbridge locally before running build → lint → test.
