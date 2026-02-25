# @thatopen/components — Implementation Guide

> **Purpose**: This document is a comprehensive reference for AI agents and developers integrating the `@thatopen/components` and `@thatopen/components-front` npm packages into a **Three.js + React + Firebase** application. It explains every major feature, the architecture behind the library, and provides copy-paste-ready code for each use case.

---

## Table of Contents

1. [Overview & Architecture](#1-overview--architecture)
2. [Installation](#2-installation)
3. [Peer Dependencies & Version Compatibility](#3-peer-dependencies--version-compatibility)
4. [Core Concepts](#4-core-concepts)
   - 4.1 [The `Components` Singleton](#41-the-components-singleton)
   - 4.2 [Worlds (Scene + Camera + Renderer)](#42-worlds-scene--camera--renderer)
   - 4.3 [The Component Pattern (UUID-based singletons)](#43-the-component-pattern-uuid-based-singletons)
   - 4.4 [Event System](#44-event-system)
   - 4.5 [Interfaces (Disposable, Updateable, Configurable, etc.)](#45-interfaces)
5. [Setting Up in React](#5-setting-up-in-react)
6. [FragmentsManager — Loading 3D Models](#6-fragmentsmanager--loading-3d-models)
   - 6.1 [Initializing the Worker](#61-initializing-the-worker)
   - 6.2 [Loading `.frag` Files (Pre-converted)](#62-loading-frag-files-pre-converted)
   - 6.3 [Loading IFC Files (On-the-fly Conversion)](#63-loading-ifc-files-on-the-fly-conversion)
   - 6.4 [Model Events & Scene Integration](#64-model-events--scene-integration)
   - 6.5 [Exporting Fragments for Firebase Storage](#65-exporting-fragments-for-firebase-storage)
7. [IfcLoader — IFC to Fragments Conversion](#7-ifcloader--ifc-to-fragments-conversion)
8. [Classifier — Grouping & Filtering Items](#8-classifier--grouping--filtering-items)
9. [Hider — Visibility Control](#9-hider--visibility-control)
10. [Raycasters — Picking & Selection](#10-raycasters--picking--selection)
11. [Clipper — Clipping Planes](#11-clipper--clipping-planes)
12. [Grids — Reference Grids](#12-grids--reference-grids)
13. [Viewpoints — BCF Viewpoints](#13-viewpoints--bcf-viewpoints)
14. [OrthoPerspectiveCamera — Advanced Camera Modes](#14-orthoperspectivecamera--advanced-camera-modes)
15. [Front-End Only Components (`@thatopen/components-front`)](#15-front-end-only-components)
    - 15.1 [PostproductionRenderer](#151-postproductionrenderer)
    - 15.2 [Highlighter — Selection & Highlighting](#152-highlighter--selection--highlighting)
    - 15.3 [Outliner — Outline Effects](#153-outliner--outline-effects)
    - 15.4 [Hoverer — Hover Effects](#154-hoverer--hover-effects)
    - 15.5 [Marker — 2D Labels & Clustering](#155-marker--2d-labels--clustering)
    - 15.6 [Measurement Tools](#156-measurement-tools)
    - 15.7 [ClipStyler — Styled Clipping](#157-clipstyler--styled-clipping)
    - 15.8 [Civil Engineering Tools](#158-civil-engineering-tools)
16. [Additional Core Components](#16-additional-core-components)
    - 16.1 [Views — 2D Section Management](#161-views--2d-section-management)
    - 16.2 [ShadowedScene — Efficient Shadows](#162-shadowedscene--efficient-shadows)
    - 16.3 [FastModelPickers — GPU-Based Picking](#163-fastmodelpickers--gpu-based-picking)
    - 16.4 [ConfigManager — Centralized Configuration](#164-configmanager--centralized-configuration)
    - 16.5 [Disposer — Safe Memory Cleanup](#165-disposer--safe-memory-cleanup)
    - 16.6 [BoundingBoxer — Bounding Box Utilities](#166-boundingboxer--bounding-box-utilities)
    - 16.7 [ItemsFinder — Query-Based Item Search](#167-itemsfinder--query-based-item-search)
    - 16.8 [MeasurementUtils — Measurement Helpers](#168-measurementutils--measurement-helpers)
    - 16.9 [BCFTopics — BIM Collaboration Format](#169-bcftopics--bim-collaboration-format)
    - 16.10 [IDSSpecifications — Information Delivery Specs](#1610-idsspecifications--information-delivery-specs)
17. [Integrating with Firebase](#17-integrating-with-firebase)
18. [Disposing & Memory Management](#18-disposing--memory-management)
19. [Updating to Future Versions](#19-updating-to-future-versions)
20. [Troubleshooting & Common Pitfalls](#20-troubleshooting--common-pitfalls)
21. [Complete Component Catalog](#21-complete-component-catalog)

---

## 1. Overview & Architecture

This library is **That Open Company's** open-source BIM toolkit built on top of [Three.js](https://threejs.org/). It is a monorepo containing two publishable npm packages:

| Package | npm name | Environment | Description |
|---------|----------|-------------|-------------|
| **Core** | `@thatopen/components` | Browser + Node.js | Scene management, IFC loading, fragments, classification, clipping, raycasting, viewpoints, etc. |
| **Front** | `@thatopen/components-front` | Browser only | Post-processing, highlighting, outlining, hover effects, markers, measurements, civil tools. |

**Key architectural principles:**

- **Singleton components**: Every component is a singleton identified by a static `uuid`. You never instantiate components directly — you access them through `components.get(ComponentClass)`.
- **World-based**: A `World` encapsulates a Three.js scene, camera, and renderer. You can have multiple worlds for multiple viewports.
- **Event-driven**: Components communicate through a typed `Event<T>` system. You subscribe with `.add()` and unsubscribe with `.remove()`.
- **Fragments-based**: 3D BIM data uses the [Fragments](https://github.com/ThatOpen/engine_fragment) binary format (built on Flatbuffers), which is highly optimized for large BIM models.
- **Worker-based rendering**: FragmentsModels uses a Web Worker for rendering, requiring a worker URL for initialization.

---

## 2. Installation

```bash
npm install @thatopen/components @thatopen/components-front
```

You also need peer dependencies:

```bash
npm install three web-ifc @thatopen/fragments
```

Optional (for UI panels):

```bash
npm install @thatopen/ui @thatopen/ui-obc
```

---

## 3. Peer Dependencies & Version Compatibility

The library has strict peer dependency requirements. Always check `package.json` for the exact versions:

| Dependency | Required Version (v3.3.x) | Notes |
|-----------|---------------------------|-------|
| `three` | `>=0.175.0` | Three.js — the 3D rendering engine |
| `web-ifc` | `>=0.0.74` | WASM-based IFC parser |
| `@thatopen/fragments` | `~3.3.0` | Fragments binary format library |

**Important**: The `~` (tilde) on `@thatopen/fragments` means patch-level updates only. Always match the minor version of `@thatopen/fragments` with `@thatopen/components`.

Additional runtime dependencies (bundled automatically):
- `camera-controls` — Camera manipulation
- `three-mesh-bvh` — Accelerated raycasting via BVH
- `jszip` — ZIP file handling
- `fast-xml-parser` — XML parsing (for BCF/IDS)
- `earcut` — Triangulation (front package only)

---

## 4. Core Concepts

### 4.1 The `Components` Singleton

`Components` is the **main entry point** of the library. It manages the lifecycle of all components, runs the animation loop, and handles disposal.

```typescript
import * as OBC from "@thatopen/components";

const components = new OBC.Components();

// Access any component (auto-creates if not yet instantiated)
const worlds = components.get(OBC.Worlds);

// Initialize the animation loop
components.init();

// When done (e.g., React unmount), dispose everything
components.dispose();
```

**Key properties and methods:**

| Member | Description |
|--------|-------------|
| `components.get(ComponentClass)` | Retrieves or creates a component instance |
| `components.init()` | Starts the animation loop and enables all components |
| `components.dispose()` | Disposes all components, stops the loop, frees memory |
| `components.enabled` | Boolean — whether the animation loop is running |
| `components.onInit` | Event fired after `init()` completes |
| `components.onDisposed` | Event fired after `dispose()` completes |
| `components.list` | `DataMap<string, Component>` of all registered components |
| `Components.release` | Static string with the current version number |

### 4.2 Worlds (Scene + Camera + Renderer)

A **World** is a self-contained 3D environment consisting of a scene, a camera, and optionally a renderer.

```typescript
import * as OBC from "@thatopen/components";
import * as THREE from "three";

const components = new OBC.Components();
const worlds = components.get(OBC.Worlds);

// Create a typed world
const world = worlds.create<
  OBC.SimpleScene,
  OBC.SimpleCamera,
  OBC.SimpleRenderer
>();

// Set its parts (order matters: renderer should come before camera)
const container = document.getElementById("viewer-container")!;
world.scene = new OBC.SimpleScene(components);
world.renderer = new OBC.SimpleRenderer(components, container);
world.camera = new OBC.SimpleCamera(components);

// Start rendering
components.init();

// Optional: set up default lighting
world.scene.setup();
```

**World types available:**

| Class | Package | Description |
|-------|---------|-------------|
| `SimpleScene` | core | Basic Three.js scene with configurable lighting |
| `SimpleCamera` | core | Camera with `camera-controls` for orbit navigation |
| `OrthoPerspectiveCamera` | core | Extends SimpleCamera with ortho/perspective toggle, first-person, plan modes |
| `SimpleRenderer` | core | Basic WebGL renderer |
| `PostproductionRenderer` | front | Extends renderer with post-processing (outlines, AO, gloss) |

**World events:**

| Event | Description |
|-------|-------------|
| `world.onBeforeUpdate` | Fires before each frame update |
| `world.onAfterUpdate` | Fires after each frame update |
| `world.onDisposed` | Fires when the world is disposed |
| `world.onCameraChanged` | Fires when the camera instance changes |

### 4.3 The Component Pattern (UUID-based singletons)

Every component extends the abstract `Component` class and must declare a static `uuid`:

```typescript
export class MyComponent extends Component {
  static readonly uuid = "unique-uuid-here" as const;
  enabled = true;

  constructor(components: Components) {
    super(components);
    this.components.add(MyComponent.uuid, this);
  }
}
```

You retrieve components via `components.get()`:

```typescript
const myComponent = components.get(MyComponent);
```

If the component hasn't been created yet, `components.get()` will automatically instantiate it and register it in `components.list`.

### 4.4 Event System

The library uses a custom `Event<T>` class for pub/sub communication:

```typescript
import { Event } from "@thatopen/components";

const myEvent = new Event<string>();

// Subscribe
const handler = (data: string) => console.log(data);
myEvent.add(handler);

// Trigger
myEvent.trigger("Hello!");

// Unsubscribe
myEvent.remove(handler);

// Clear all subscribers
myEvent.reset();

// Disable/enable
myEvent.enabled = false;
```

There is also `AsyncEvent<T>` for handlers that return promises — handlers are awaited sequentially.

### 4.5 Interfaces

Components can implement various interfaces to declare capabilities:

| Interface | Methods/Properties | Description |
|-----------|-------------------|-------------|
| `Disposable` | `dispose()`, `onDisposed` | Can be destroyed to free memory |
| `Updateable` | `update(delta?)`, `onBeforeUpdate`, `onAfterUpdate` | Updated each frame by the animation loop |
| `Hideable` | `visible` | Geometric representation can be shown/hidden |
| `Resizeable` | `resize(size?)`, `getSize()`, `onResize` | Can be resized (e.g., renderer resolution) |
| `Createable` | `create(data)`, `delete(data)`, `endCreation?`, `cancelCreation?` | Creates/deletes instances (e.g., clipping planes, dimensions) |
| `Configurable<T, U>` | `setup(config?)`, `config`, `isSetup`, `onSetup` | Supports configuration |
| `Serializable<D, S>` | `import(result)`, `export()` | Can be serialized/deserialized |
| `Eventable` | `eventManager` | Has managed events that can be toggled/reset together |

The `Base` class provides runtime checks:

```typescript
if (component.isDisposeable()) { component.dispose(); }
if (component.isUpdateable()) { component.update(); }
if (component.isConfigurable()) { component.setup(); }
```

---

## 5. Setting Up in React

In a React application, you need to manage the lifecycle of `Components` within a `useEffect` to prevent memory leaks. Here is a complete example:

```tsx
import React, { useRef, useEffect } from "react";
import * as THREE from "three";
import * as OBC from "@thatopen/components";
import * as OBCF from "@thatopen/components-front";

function BIMViewer() {
  const containerRef = useRef<HTMLDivElement>(null);
  const componentsRef = useRef<OBC.Components | null>(null);

  useEffect(() => {
    const container = containerRef.current;
    if (!container) return;

    // 1. Create the Components instance
    const components = new OBC.Components();
    componentsRef.current = components;

    // 2. Create a world
    const worlds = components.get(OBC.Worlds);
    const world = worlds.create<
      OBC.SimpleScene,
      OBC.OrthoPerspectiveCamera,
      OBCF.PostproductionRenderer
    >();

    world.scene = new OBC.SimpleScene(components);
    world.renderer = new OBCF.PostproductionRenderer(components, container);
    world.camera = new OBC.OrthoPerspectiveCamera(components);

    // 3. Configure scene
    world.scene.setup();

    // 4. Start the animation loop
    components.init();

    // 5. Set initial camera position
    world.camera.controls.setLookAt(50, 50, 50, 0, 0, 0);

    // 6. Add a grid
    components.get(OBC.Grids).create(world);

    // 7. Initialize FragmentsManager for model loading
    const initFragments = async () => {
      const workerResponse = await fetch(
        "https://thatopen.github.io/engine_fragment/resources/worker.mjs"
      );
      const workerBlob = await workerResponse.blob();
      const workerFile = new File([workerBlob], "worker.mjs", {
        type: "text/javascript",
      });
      const workerUrl = URL.createObjectURL(workerFile);

      const fragments = components.get(OBC.FragmentsManager);
      fragments.init(workerUrl);

      // Connect camera updates to fragment rendering
      world.camera.controls.addEventListener("update", () =>
        fragments.core.update()
      );

      // When a model is loaded, add it to the scene
      fragments.list.onItemSet.add(({ value: model }) => {
        model.useCamera(world.camera.three);
        world.scene.three.add(model.object);
        fragments.core.update(true);
      });

      // Remove z-fighting artifacts
      fragments.core.models.materials.list.onItemSet.add(
        ({ value: material }) => {
          if (!("isLodMaterial" in material && material.isLodMaterial)) {
            material.polygonOffset = true;
            material.polygonOffsetUnits = 1;
            material.polygonOffsetFactor = Math.random();
          }
        }
      );
    };

    initFragments();

    // Cleanup on unmount
    return () => {
      components.dispose();
      componentsRef.current = null;
    };
  }, []);

  return (
    <div
      ref={containerRef}
      style={{ width: "100%", height: "100vh" }}
    />
  );
}

export default BIMViewer;
```

**Critical React considerations:**

1. **Always `dispose()` on unmount** — Three.js cannot garbage-collect GPU resources automatically.
2. **Use refs, not state** — Store `components` in a `useRef` to avoid re-renders.
3. **Run setup in `useEffect`** — The DOM container must exist before creating the renderer.
4. **StrictMode double-mount** — In React 18 strict mode, `useEffect` runs twice in development. Guard against double initialization or use a ref flag.

---

## 6. FragmentsManager — Loading 3D Models

The `FragmentsManager` component is central to all model operations. It manages loading, unloading, and querying Fragments models.

### 6.1 Initializing the Worker

FragmentsManager requires a Web Worker for rendering. You must initialize it before loading any model:

```typescript
const fragments = components.get(OBC.FragmentsManager);

// Option A: Fetch from CDN
const workerResponse = await fetch(
  "https://thatopen.github.io/engine_fragment/resources/worker.mjs"
);
const workerBlob = await workerResponse.blob();
const workerFile = new File([workerBlob], "worker.mjs", {
  type: "text/javascript",
});
const workerUrl = URL.createObjectURL(workerFile);
fragments.init(workerUrl);

// Option B: Host the worker yourself (recommended for production)
// Copy worker.mjs to your public folder
fragments.init("/worker.mjs");
```

### 6.2 Loading `.frag` Files (Pre-converted)

`.frag` files are the optimized binary format. Loading them is faster than converting IFC on-the-fly:

```typescript
const fragments = components.get(OBC.FragmentsManager);

// Load from URL
const response = await fetch("/models/building.frag");
const buffer = await response.arrayBuffer();
const model = await fragments.core.load(buffer, { modelId: "my-building" });

// Load from Firebase Storage (see Section 17)
```

### 6.3 Loading IFC Files (On-the-fly Conversion)

Use `IfcLoader` to convert IFC to Fragments at runtime (see Section 7 for full details):

```typescript
const ifcLoader = components.get(OBC.IfcLoader);

await ifcLoader.setup({
  autoSetWasm: false,
  wasm: {
    path: "https://unpkg.com/web-ifc@0.0.74/",
    absolute: true,
  },
});

const response = await fetch("/models/building.ifc");
const data = new Uint8Array(await response.arrayBuffer());
const model = await ifcLoader.load(data, true, "building-model");
```

### 6.4 Model Events & Scene Integration

After initializing `FragmentsManager`, you need to hook up models to the world:

```typescript
const fragments = components.get(OBC.FragmentsManager);

// Automatically add new models to the scene
fragments.list.onItemSet.add(({ value: model }) => {
  model.useCamera(world.camera.three);       // Connect to camera for LOD
  world.scene.three.add(model.object);        // Add to scene
  fragments.core.update(true);                // Force render update
});

// Update rendering when camera moves
world.camera.controls.addEventListener("update", () => {
  fragments.core.update();
});

// Handle camera changes (e.g., switching cameras in multi-world setups)
world.onCameraChanged.add((camera) => {
  for (const [, model] of fragments.list) {
    model.useCamera(camera.three);
  }
  fragments.core.update(true);
});

// Fix z-fighting on materials
fragments.core.models.materials.list.onItemSet.add(({ value: material }) => {
  if (!("isLodMaterial" in material && material.isLodMaterial)) {
    material.polygonOffset = true;
    material.polygonOffsetUnits = 1;
    material.polygonOffsetFactor = Math.random();
  }
});
```

### 6.5 Exporting Fragments for Firebase Storage

Convert loaded models back to binary for storage:

```typescript
const fragments = components.get(OBC.FragmentsManager);

// Get a specific model
const model = fragments.list.get("my-building");
if (model) {
  const buffer = await model.getBuffer(false);
  // Upload `buffer` (ArrayBuffer) to Firebase Storage
  // See Section 17 for Firebase integration
}
```

---

## 7. IfcLoader — IFC to Fragments Conversion

The `IfcLoader` converts IFC files into the Fragments format used internally by the engine.

```typescript
const ifcLoader = components.get(OBC.IfcLoader);

// Configure WASM path for web-ifc
await ifcLoader.setup({
  autoSetWasm: false,
  wasm: {
    path: "https://unpkg.com/web-ifc@0.0.74/",
    absolute: true,
  },
});
```

**Loading an IFC file:**

```typescript
const fileBuffer = new Uint8Array(await file.arrayBuffer());
const model = await ifcLoader.load(fileBuffer, true, "model-name", {
  // Optional: track progress
  processData: {
    progressCallback: (progress) => console.log(`${progress}% done`),
  },
  // Optional: control which attributes/relations are loaded
  instanceCallback: (importer) => {
    importer.addAllAttributes();    // Load ALL IFC attributes
    importer.addAllRelations();     // Load ALL IFC relations
  },
});
```

**Parameters for `ifcLoader.load()`:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `data` | `Uint8Array` | The raw IFC file bytes |
| `coordinate` | `boolean` | Whether to auto-coordinate the model (`true` recommended) |
| `name` | `string` | Model identifier |
| `config.userData` | `Record<string, any>` | Custom user data to attach |
| `config.processData` | `object` | Options including `progressCallback` |
| `config.instanceCallback` | `(importer) => void` | Access the underlying IfcImporter for advanced config |

**IFC Settings:**

```typescript
// Access and modify settings before loading
ifcLoader.settings.wasm.path = "/wasm/";
ifcLoader.settings.wasm.absolute = false;
ifcLoader.settings.wasm.logLevel = 0; // 0 = OFF

// web-ifc loader settings
ifcLoader.settings.webIfc = {
  COORDINATE_TO_ORIGIN: true,
};
```

**Events:**

| Event | Data | Description |
|-------|------|-------------|
| `ifcLoader.onIfcStartedLoading` | `void` | IFC file loading started |
| `ifcLoader.onIfcImporterInitialized` | `IfcImporter` | Access to the importer before conversion |
| `ifcLoader.onSetup` | `void` | Fired after `setup()` completes |

---

## 8. Classifier — Grouping & Filtering Items

The `Classifier` component organizes BIM elements into logical groups for filtering, visibility control, and querying.

```typescript
const classifier = components.get(OBC.Classifier);
```

**Built-in classification methods:**

```typescript
// Classify by IFC category (e.g., IfcWall, IfcSlab, IfcDoor)
await classifier.byCategory();

// Classify by building storey
await classifier.byIfcBuildingStorey({ classificationName: "Levels" });

// Classify by model
await classifier.byModel();
```

**Custom classifications:**

```typescript
// Create a custom group
classifier.getGroupData("My Classification", "Group A");

// Add items to a group
const modelIdMap = { "model-id": new Set([101, 102, 103]) };
classifier.addGroupItems("My Classification", "Group A", modelIdMap);
```

**Querying classifications:**

```typescript
// Find items matching specific criteria
const result = await classifier.find({
  "Categories": ["IfcWall"],
  "Levels": ["Level 1"],
});
// result is a ModelIdMap: { [modelId]: Set<number> }
```

**Working with the ItemsFinder for dynamic queries:**

```typescript
const finder = components.get(OBC.ItemsFinder);

// Create a named query
finder.create("First Floor Walls", [
  {
    categories: [/WALL/],
    relation: {
      name: "ContainedInStructure",
      query: {
        categories: [/STOREY/],
        attributes: { queries: [{ name: /Name/, value: /01/ }] },
      },
    },
  },
]);

// Attach the query to a classifier group
classifier.setGroupQuery("Custom Classification", "My Group", {
  name: "First Floor Walls",
});
```

---

## 9. Hider — Visibility Control

The `Hider` component controls visibility of fragment elements:

```typescript
const hider = components.get(OBC.Hider);

// Hide all fragments
await hider.set(false);

// Show all fragments
await hider.set(true);

// Hide specific items
await hider.set(false, { "model-id": new Set([101, 102]) });

// Show only specific items (isolate)
await hider.isolate({ "model-id": new Set([101, 102]) });

// Toggle visibility
await hider.toggle({ "model-id": new Set([101]) });

// Get visibility map
const hiddenItems = await hider.getVisibilityMap(false);
```

---

## 10. Raycasters — Picking & Selection

The `Raycasters` component manages raycasting per world:

```typescript
const raycasters = components.get(OBC.Raycasters);
const raycaster = raycasters.get(world);

// Cast a ray from the mouse position
const result = await raycaster.castRay();
if (result) {
  console.log("Hit point:", result.point);
  console.log("Hit object:", result.object);
}

// Cast a ray against specific objects
const objects = [mesh1, mesh2];
const hit = raycaster.castRayToObjects(objects);

// Cast from a specific screen position
const mouse = new THREE.Vector2(0.5, 0.5);
const fromPosition = raycaster.castRayFromVector(mouse);
```

The `FragmentsManager` also has built-in raycasting for BIM models:

```typescript
const fragments = components.get(OBC.FragmentsManager);
const hit = await fragments.raycast({
  camera: world.camera.three,
  mouse: new THREE.Vector2(x, y),
  dom: world.renderer.three.domElement,
});
```

---

## 11. Clipper — Clipping Planes

The `Clipper` component creates and manages 3D clipping planes:

```typescript
const clipper = components.get(OBC.Clipper);

// Enable the clipper
clipper.enabled = true;

// Create a clipping plane by clicking on a surface
await clipper.create(world);

// Create programmatically
const normal = new THREE.Vector3(0, -1, 0);
const point = new THREE.Vector3(0, 5, 0);
clipper.createFromNormalAndCoplanarPoint(world, normal, point);

// Delete a plane by clicking on it
await clipper.delete(world);

// Delete all planes
clipper.deleteAll();

// Toggle visibility of plane helpers
clipper.visible = false;

// Configure appearance
clipper.material = new THREE.MeshBasicMaterial({
  color: 0xff0000,
  side: THREE.DoubleSide,
  transparent: true,
  opacity: 0.3,
});

// Configure size
clipper.size = 10;
```

**Clipper events:**

| Event | Data | Description |
|-------|------|-------------|
| `clipper.onBeforeCreate` | — | Before plane creation starts |
| `clipper.onAfterCreate` | `SimplePlane` | After a plane is created |
| `clipper.onBeforeDelete` | — | Before plane deletion |
| `clipper.onAfterDelete` | `SimplePlane` | After a plane is deleted |
| `clipper.onBeforeDrag` | `SimplePlane` | User starts dragging a plane |
| `clipper.onAfterDrag` | `SimplePlane` | User stops dragging a plane |

---

## 12. Grids — Reference Grids

```typescript
const grids = components.get(OBC.Grids);
const grid = grids.create(world);

// The grid is automatically disposed when the world is disposed.
// To manually remove:
grids.delete(world);
```

---

## 13. Viewpoints — BCF Viewpoints

The `Viewpoints` component manages BCF-compliant camera viewpoints:

```typescript
const viewpoints = components.get(OBC.Viewpoints);
viewpoints.world = world;

// Create a viewpoint from the current camera position
const viewpoint = viewpoints.create();

// Apply a viewpoint
await viewpoint.go();

// Serialize for storage
const data = viewpoint.get();

// Create from saved data
const restored = viewpoints.create(savedData);
```

---

## 14. OrthoPerspectiveCamera — Advanced Camera Modes

```typescript
const worlds = components.get(OBC.Worlds);
const world = worlds.create<
  OBC.SimpleScene,
  OBC.OrthoPerspectiveCamera,
  OBC.SimpleRenderer
>();

world.camera = new OBC.OrthoPerspectiveCamera(components);

// Switch between navigation modes
world.camera.set("Orbit");       // Default 3D orbit
world.camera.set("FirstPerson"); // First-person navigation
world.camera.set("Plan");        // 2D plan view

// Toggle orthographic/perspective projection
world.camera.projection.set("Orthographic");
world.camera.projection.set("Perspective");

// Fit camera to meshes
await world.camera.fit(world.meshes);

// Fit camera to specific model items
await world.camera.fitToItems({ "model-id": new Set([101, 102]) });

// Disable/enable user input
world.camera.setUserInput(false);
world.camera.setUserInput(true);
```

---

## 15. Front-End Only Components

These components are in `@thatopen/components-front` and require a browser environment.

```typescript
import * as OBCF from "@thatopen/components-front";
```

### 15.1 PostproductionRenderer

Replaces `SimpleRenderer` with post-processing effects:

```typescript
const world = worlds.create<
  OBC.SimpleScene,
  OBC.OrthoPerspectiveCamera,
  OBCF.PostproductionRenderer
>();

world.renderer = new OBCF.PostproductionRenderer(components, container);

// Enable/disable post-processing
world.renderer.postproduction.enabled = true;

// Configure ambient occlusion
world.renderer.postproduction.aoEnabled = true;

// Configure outline detection
world.renderer.postproduction.outlinesEnabled = true;

// Configure gloss effect
world.renderer.postproduction.glossEnabled = true;

// Manual rendering mode (render only when needed)
world.renderer.mode = OBC.RendererMode.MANUAL;
world.renderer.needsUpdate = true; // Trigger a manual render
```

### 15.2 Highlighter — Selection & Highlighting

The `Highlighter` component handles fragment selection and color highlighting.

**Important**: Before using the Highlighter, a `Raycaster` must be initialized for the target world:

```typescript
// Initialize the raycaster for the world first
components.get(OBC.Raycasters).get(world);

// Get the Highlighter
const highlighter = components.get(OBCF.Highlighter);

// Set up with a world and optional select material definition
highlighter.setup({
  world,
  selectMaterialDefinition: {
    color: new THREE.Color("#BCF124"),
    renderedFaces: 0, // FRAGS.RenderedFaces.TWO (both sides)
    opacity: 1,
    transparent: false,
  },
});
```

**Adding custom highlight styles:**

```typescript
// Create custom highlight styles (in addition to the built-in "select" style)
highlighter.styles.set("hover", {
  color: new THREE.Color("#ffffff"),
  opacity: 0.5,
  transparent: true,
  renderedFaces: 0, // FRAGS.RenderedFaces.TWO
});

highlighter.styles.set("Red", {
  color: new THREE.Color("red"),
  opacity: 1,
  transparent: false,
  renderedFaces: 0,
});
```

**Listening for selection events:**

```typescript
// The built-in "select" type activates on user clicks
highlighter.events.select.onHighlight.add(async (modelIdMap) => {
  console.log("Selected items:", modelIdMap);
  // modelIdMap is a ModelIdMap: { [modelId]: Set<number> }
});

highlighter.events.select.onClear.add(() => {
  console.log("Selection cleared");
});
```

**Programmatic highlighting:**

```typescript
// Highlight specific items by ID
await highlighter.highlightByID("select", {
  "model-id": new Set([101, 102]),
});

// Highlight using a custom style
await highlighter.highlightByID("Red", {
  "model-id": new Set([201, 202]),
});

// Clear a specific style
await highlighter.clear("select");
```

**Configuration options:**

```typescript
// Multi-select behavior
highlighter.multiple = "ctrlKey";  // Hold Ctrl for multi-select (default)
highlighter.multiple = "shiftKey"; // Hold Shift for multi-select
highlighter.multiple = "none";     // No multi-select

// Zoom to selection
highlighter.zoomToSelection = true;
highlighter.zoomFactor = 1.5;

// Restrict selectable items
highlighter.selectable["select"] = {
  "model-id": new Set([101, 102, 103]),
};

// Auto-toggle: deselect when clicking already-selected items
highlighter.autoToggle.add("select");
```

**Note**: Selection highlighting takes visual precedence over custom styles. Multiple custom highlighters can coexist for different use cases.

### 15.3 Outliner — Outline Effects

Creates colored outlines around selected fragments (requires `PostproductionRenderer`):

```typescript
const outliner = components.get(OBCF.Outliner);
outliner.world = world;
outliner.enabled = true;

// Link to highlighter styles (auto-updates when selection changes)
outliner.styles.add("select");

// Configure outline appearance
outliner.color = new THREE.Color("#FF0000");
outliner.thickness = 2;
outliner.fillColor = new THREE.Color("#FF0000");
outliner.fillOpacity = 0.1;

// Or manually add/remove items
await outliner.addItems({ "model-id": new Set([101]) });
await outliner.removeItems({ "model-id": new Set([101]) });

// Clean up
outliner.clean();
```

### 15.4 Hoverer — Hover Effects

Creates a transparent overlay when hovering over BIM elements:

```typescript
const hoverer = components.get(OBCF.Hoverer);
hoverer.world = world;
hoverer.enabled = true;

// Configure appearance
hoverer.material = new THREE.MeshBasicMaterial({
  color: 0xffffff,
  transparent: true,
  opacity: 0.5,
  depthTest: false,
});

// Configure animation
hoverer.animation = true;
hoverer.duration = 200; // ms
hoverer.delay = 100;    // ms before hover effect starts

// Events
hoverer.onHoverStarted.add((hoverer) => console.log("Hover started"));
hoverer.onHoverEnded.add((hoverer) => console.log("Hover ended"));
```

### 15.5 Marker — 2D Labels & Clustering

Creates 2D HTML markers in the 3D scene with automatic clustering:

```typescript
const marker = components.get(OBCF.Marker);

// Create a marker
const element = document.createElement("span");
element.textContent = "Point A";
element.style.color = "white";
element.style.background = "red";
element.style.padding = "4px 8px";
element.style.borderRadius = "4px";

const position = new THREE.Vector3(10, 5, 0);
const key = marker.create(world, element, position, false);

// Delete a marker
marker.delete(key);

// Auto-clustering settings
marker.autoCluster = true;
marker.threshold = 50; // pixel distance for clustering

// Customize cluster element appearance
marker.clusterElementStyles = {
  backgroundColor: "#FFFFFF",
  textColor: "#000000",
  fontSize: "1.2rem",
  borderRadius: "50%",
  hoverBackgroundColor: "#BCF124",
};

// Dispose all markers
marker.dispose();
```

### 15.6 Measurement Tools

Available measurement components (all in `@thatopen/components-front`):

- **`LengthMeasurement`** — Measure distances between points
- **`AreaMeasurement`** — Measure surface areas
- **`AngleMeasurement`** — Measure angles
- **`VolumeMeasurement`** — Measure volumes

```typescript
const measurement = components.get(OBCF.LengthMeasurement);
measurement.world = world;
measurement.enabled = true;

// Create a measurement by clicking
// Click on two points in the 3D scene to create a dimension line

// Delete all measurements
measurement.deleteAll();
```

### 15.7 ClipStyler — Styled Clipping

Adds styled edges to clipping planes for architectural section drawings:

```typescript
const clipStyler = components.get(OBCF.ClipStyler);
```

### 15.8 Civil Engineering Tools

Components for civil engineering workflows:

```typescript
import * as OBCF from "@thatopen/components-front";

// Civil navigators for alignment visualization
const civilNavigator = components.get(OBCF.CivilNavigators);

// Cross-section navigator
const crossSection = components.get(OBCF.CivilCrossSectionNavigator);
```

---

## 16. Additional Core Components

### 16.1 Views — 2D Section Management

The `Views` component manages 2D section views (floor plans, elevations) derived from the 3D model. It creates clipping-plane-based sections and switches the camera to an orthographic 2D mode.

```typescript
const views = components.get(OBC.Views);
views.world = world;

// Create views from IFC building storeys (floor plans)
const floorPlanViews = await views.createFromIfcStoreys({
  offset: 0.25,          // Offset above storey elevation
  world,                 // Target world
  storeyNames: [/01/],   // Optional: filter by name regex
});

// Create elevation views (front, back, left, right)
const elevationViews = views.createElevations({
  combine: true,         // Combine all models into one bounding box
  world,
});

// Create a manual view from a normal and point
const customView = views.create(
  new THREE.Vector3(0, -1, 0),  // Normal
  new THREE.Vector3(0, 5, 0),   // Point
  { id: "Level 1", world },
);

// Open a view (switches camera to 2D orthographic)
views.open("Level 1");

// Close a view (restores default camera)
views.close("Level 1");

// Check if any views are open
if (views.hasOpenViews) { /* ... */ }
```

### 16.2 ShadowedScene — Efficient Shadows

`ShadowedScene` extends `SimpleScene` with optimized shadow casting based on camera distance:

```typescript
const world = worlds.create<
  OBC.ShadowedScene,
  OBC.OrthoPerspectiveCamera,
  OBC.SimpleRenderer
>();

world.scene = new OBC.ShadowedScene(components);
world.renderer = new OBC.SimpleRenderer(components, container);
world.camera = new OBC.OrthoPerspectiveCamera(components);

// Setup must be called after world assignment
world.scene.setup({
  // Inherited from SimpleScene
  backgroundColor: new THREE.Color(0x202932),
  // Shadow-specific options
  shadows: {
    cascade: 1,          // Number of shadow cascades (currently only 1 supported)
    resolution: 512,     // Shadow map resolution
  },
});

// Enable/disable shadows
world.scene.shadowsEnabled = true;

// Adjust shadow bias to prevent stripe artifacts
world.scene.bias = -0.005;
world.scene.autoBias = true; // Auto-set bias based on distance

// Update shadows (call when camera moves)
await world.scene.updateShadows();
```

### 16.3 FastModelPickers — GPU-Based Picking

GPU-accelerated model picking that uses color-coding on an offscreen render for fast item identification:

```typescript
const pickers = components.get(OBC.FastModelPickers);
const picker = pickers.get(world);

// Use the picker for fast ID-based picking (no raycasting needed)
// This is significantly faster than raycasting for large models
```

### 16.4 ConfigManager — Centralized Configuration

Manages configuration for all configurable components centrally:

```typescript
const configManager = components.get(OBC.ConfigManager);

// Access all registered configurations
for (const [id, configurator] of configManager.list) {
  console.log(`Config ${id}:`, configurator);
}
```

### 16.5 Disposer — Safe Memory Cleanup

A utility component for safely destroying Three.js objects:

```typescript
const disposer = components.get(OBC.Disposer);

// Destroy a mesh (removes from parent, disposes geometry and materials)
disposer.destroy(mesh);

// Destroy with options
disposer.destroy(mesh, true);        // Also dispose materials
disposer.destroy(mesh, true, true);  // Also recursively dispose children

// Dispose just a geometry (handles BVH cleanup too)
disposer.disposeGeometry(geometry);
```

### 16.6 BoundingBoxer — Bounding Box Utilities

Computes bounding boxes for fragment models and items:

```typescript
const boxer = components.get(OBC.BoundingBoxer);

// Add bounding boxes from all models
boxer.addFromModels();

// Add from specific models
boxer.addFromModels([/school/]);

// Add from a ModelIdMap (specific items)
await boxer.addFromModelIdMap({
  "model-id": new Set([101, 102]),
});

// Get the combined bounding box
const box = boxer.get();
console.log("Min:", box.min, "Max:", box.max);

// Get the center of a ModelIdMap
const center = await boxer.getCenter({
  "model-id": new Set([101, 102]),
});

// Get camera orientation for viewing from a direction
const { position, target } = await boxer.getCameraOrientation("front", 1.5);
await world.camera.controls.setLookAt(
  position.x, position.y, position.z,
  target.x, target.y, target.z,
);

// Clean up
boxer.list.clear();
```

### 16.7 ItemsFinder — Query-Based Item Search

Executes structured queries to find BIM items matching specific criteria:

```typescript
const finder = components.get(OBC.ItemsFinder);

// Create a named query
finder.create("First Floor Walls", [
  {
    categories: [/WALL/],
    relation: {
      name: "ContainedInStructure",
      query: {
        categories: [/STOREY/],
        attributes: { queries: [{ name: /Name/, value: /01/ }] },
      },
    },
  },
]);

// Execute a query directly
const result = await finder.getItems(
  [{ categories: [/SLAB/] }],
  { aggregation: "exclusive" },
);
// result is a ModelIdMap

// Auto-create queries from all IFC categories with geometry
const categories = await finder.addFromCategories();

// Serialize/deserialize queries (for Firebase storage)
const exported = finder.export();
// Save `exported` to Firebase...
// Later, restore:
finder.import(savedData);
```

### 16.8 MeasurementUtils — Measurement Helpers

Low-level measurement utilities used by the front-end measurement components:

```typescript
const measureUtils = components.get(OBC.MeasurementUtils);

// Calculate volume of specific items
const volume = await measureUtils.getItemsVolume({
  "model-id": new Set([101, 102]),
});
console.log("Volume:", volume, "m³");

// Convert units
const cmValue = OBC.MeasurementUtils.convertUnits(1.5, "m", "cm"); // 150
const sqft = OBC.MeasurementUtils.convertUnits(10, "m2", "cm2");   // 100000

// Static utility: distance from point to line
const dist = OBC.MeasurementUtils.distanceFromPointToLine(
  point, lineStart, lineEnd, true,
);
```

### 16.9 BCFTopics — BIM Collaboration Format

Manages BCF (Building Collaboration Format) topics for issue tracking, comments, and viewpoints:

```typescript
const bcfTopics = components.get(OBC.BCFTopics);

// Configure BCF settings
bcfTopics.setup({
  author: "user@example.com",
  version: "2.1",
  types: new Set(["Clash", "Issue", "Request"]),
  statuses: new Set(["Active", "In Progress", "Done"]),
  priorities: new Set(["Minor", "Normal", "Major", "Critical"]),
});

// Create a topic
const topic = bcfTopics.create({
  title: "Structural clash detected",
  type: "Clash",
  status: "Active",
  priority: "Major",
});

// Import BCF file (ZIP)
const bcfFile = new Uint8Array(/* BCF ZIP bytes */);
await bcfTopics.import(bcfFile);

// Export BCF file
const bcfZip = await bcfTopics.export();
```

### 16.10 IDSSpecifications — Information Delivery Specs

Manages IDS (Information Delivery Specification) data for model validation:

```typescript
const ids = components.get(OBC.IDSSpecifications);

// Import IDS from XML
const idsXml = "..."; // IDS XML string
ids.import(idsXml);

// Check model against specifications
for (const [name, spec] of ids.list) {
  const result = await spec.check();
  const { pass, fail } = ids.getModelIdMap(result);
  console.log(`${name}: ${Object.keys(pass).length} passing, ${Object.keys(fail).length} failing`);
}
```

---

## 17. Integrating with Firebase

### Storing Fragments Models

```typescript
import { getStorage, ref, uploadBytes, getDownloadURL } from "firebase/storage";
import * as OBC from "@thatopen/components";

// Upload a converted .frag model to Firebase Storage
async function uploadModel(
  components: OBC.Components,
  modelId: string
) {
  const fragments = components.get(OBC.FragmentsManager);
  const model = fragments.list.get(modelId);
  if (!model) return;

  const buffer = await model.getBuffer(false);
  const storage = getStorage();
  const storageRef = ref(storage, `models/${modelId}.frag`);
  await uploadBytes(storageRef, buffer);
}

// Download and load a model from Firebase Storage
async function loadModelFromFirebase(
  components: OBC.Components,
  modelId: string
) {
  const storage = getStorage();
  const storageRef = ref(storage, `models/${modelId}.frag`);
  const url = await getDownloadURL(storageRef);
  const response = await fetch(url);
  const buffer = await response.arrayBuffer();

  const fragments = components.get(OBC.FragmentsManager);
  return fragments.core.load(buffer, { modelId });
}
```

### Storing IFC Files

```typescript
import { getStorage, ref, uploadBytes, getDownloadURL } from "firebase/storage";

// Upload IFC and convert on download
async function uploadIfc(file: File) {
  const storage = getStorage();
  const storageRef = ref(storage, `ifc/${file.name}`);
  const buffer = await file.arrayBuffer();
  await uploadBytes(storageRef, new Uint8Array(buffer));
}

// Strategy: Convert IFC to Fragments once, store the .frag file
// This avoids repeated conversion and is much faster for loading
async function convertAndStoreIfc(
  components: OBC.Components,
  file: File
) {
  // 1. Convert IFC to Fragments
  const ifcLoader = components.get(OBC.IfcLoader);
  const buffer = new Uint8Array(await file.arrayBuffer());
  const model = await ifcLoader.load(buffer, true, file.name);

  // 2. Export the Fragments model
  const fragments = components.get(OBC.FragmentsManager);
  const fragModel = fragments.list.get(file.name);
  if (!fragModel) return;
  const fragBuffer = await fragModel.getBuffer(false);

  // 3. Upload the .frag file to Firebase
  const storage = getStorage();
  const storageRef = ref(storage, `frags/${file.name}.frag`);
  await uploadBytes(storageRef, fragBuffer);
}
```

### Storing Viewpoints

```typescript
import { getFirestore, doc, setDoc, getDoc } from "firebase/firestore";

// Save a viewpoint
async function saveViewpoint(
  components: OBC.Components,
  projectId: string,
  viewpointName: string
) {
  const viewpoints = components.get(OBC.Viewpoints);
  const viewpoint = viewpoints.create();
  const data = viewpoint.get();

  const db = getFirestore();
  await setDoc(doc(db, "projects", projectId, "viewpoints", viewpointName), {
    data: JSON.stringify(data),
    createdAt: new Date(),
  });
}

// Restore a viewpoint
async function restoreViewpoint(
  components: OBC.Components,
  projectId: string,
  viewpointName: string
) {
  const db = getFirestore();
  const snap = await getDoc(
    doc(db, "projects", projectId, "viewpoints", viewpointName)
  );
  if (!snap.exists()) return;

  const viewpoints = components.get(OBC.Viewpoints);
  const data = JSON.parse(snap.data().data);
  const viewpoint = viewpoints.create(data);
  await viewpoint.go();
}
```

### Storing Classification Data / Selections

```typescript
import { getFirestore, doc, setDoc } from "firebase/firestore";

// Save a ModelIdMap to Firestore
function serializeModelIdMap(map: OBC.ModelIdMap): Record<string, number[]> {
  const result: Record<string, number[]> = {};
  for (const [modelId, ids] of Object.entries(map)) {
    result[modelId] = [...ids];
  }
  return result;
}

// Restore a ModelIdMap from Firestore
function deserializeModelIdMap(data: Record<string, number[]>): OBC.ModelIdMap {
  const result: OBC.ModelIdMap = {};
  for (const [modelId, ids] of Object.entries(data)) {
    result[modelId] = new Set(ids);
  }
  return result;
}
```

---

## 18. Disposing & Memory Management

Three.js requires manual memory management. The library provides disposal mechanisms:

```typescript
// Dispose everything at once
components.dispose();

// Dispose a specific world
const worlds = components.get(OBC.Worlds);
worlds.delete(world);

// Dispose a specific model
const fragments = components.get(OBC.FragmentsManager);
fragments.list.delete("model-id");

// The Disposer utility helps destroy Three.js objects
const disposer = components.get(OBC.Disposer);
disposer.destroy(mesh);          // Dispose a mesh, its geometry and materials
disposer.destroy(mesh, true);    // Also dispose children
disposer.destroy(mesh, true, true); // Also remove from parent
```

**In React, always dispose on unmount:**

```tsx
useEffect(() => {
  const components = new OBC.Components();
  // ... setup ...

  return () => {
    components.dispose();
  };
}, []);
```

---

## 19. Updating to Future Versions

### Step-by-step upgrade process

1. **Check the CHANGELOG**: Review `CHANGELOG.md` in the repository or the [GitHub releases page](https://github.com/ThatOpen/engine_components/releases) for breaking changes.

2. **Update all packages together**: The packages are versioned in sync. Always update them together:

   ```bash
   npm update @thatopen/components @thatopen/components-front @thatopen/fragments
   ```

   Or for a specific version:

   ```bash
   npm install @thatopen/components@3.4.0 @thatopen/components-front@3.4.0 @thatopen/fragments@3.4.0
   ```

3. **Check peer dependencies**: After updating, verify `web-ifc` and `three` versions match:

   ```bash
   npm ls three web-ifc @thatopen/fragments
   ```

   Adjust if needed:

   ```bash
   npm install three@0.175.0 web-ifc@0.0.74
   ```

4. **Update the worker file**: The Fragments worker may change between versions. If you host it yourself, download the new version:

   ```
   https://thatopen.github.io/engine_fragment/resources/worker.mjs
   ```

5. **Update WASM paths**: If you use `autoSetWasm: true` in `IfcLoader`, it will auto-resolve. If you specify paths manually, check the new `web-ifc` version.

6. **Re-convert IFC files**: If the Fragments format changes between major versions, you may need to re-convert your `.frag` files from the original IFC sources. Always keep your original IFC files.

7. **Check for deprecated APIs**: The library marks deprecated methods with `console.warn()`. Search your code for any deprecation warnings after upgrading.

### Version compatibility matrix

| components | components-front | fragments | three | web-ifc |
|-----------|-----------------|-----------|-------|---------|
| 3.3.x | 3.3.x | ~3.3.0 | >=0.175.0 | >=0.0.74 |

### Pinning versions

For production stability, pin exact versions in `package.json`:

```json
{
  "dependencies": {
    "@thatopen/components": "3.3.2",
    "@thatopen/components-front": "3.3.2",
    "@thatopen/fragments": "3.3.0",
    "three": "0.175.0",
    "web-ifc": "0.0.74"
  }
}
```

---

## 20. Troubleshooting & Common Pitfalls

### "FragmentsManager not initialized. Call init() first."

You must call `fragments.init(workerUrl)` before loading any model. The worker URL must point to a valid worker file.

### Models don't appear in the scene

Ensure you:
1. Called `model.useCamera(world.camera.three)` on each loaded model
2. Called `world.scene.three.add(model.object)` to add the model to the scene
3. Called `fragments.core.update(true)` to trigger an initial render
4. Connected camera updates: `world.camera.controls.addEventListener("update", () => fragments.core.update())`

### Memory leaks in React/SPA

Always call `components.dispose()` when unmounting. Never store references to Three.js objects in React state — use refs instead.

### Z-fighting artifacts

Add polygon offset to materials:

```typescript
fragments.core.models.materials.list.onItemSet.add(({ value: material }) => {
  if (!("isLodMaterial" in material && material.isLodMaterial)) {
    material.polygonOffset = true;
    material.polygonOffsetUnits = 1;
    material.polygonOffsetFactor = Math.random();
  }
});
```

### IFC conversion is slow

- Use `.frag` files in production (convert once, load many times)
- Store converted `.frag` files in Firebase Storage
- Show a progress indicator using `progressCallback`

### WebGL context lost

The `SimpleRenderer` handles context loss/restoration automatically. If you encounter issues, check that you're not creating too many WebGL contexts (browsers limit to ~8-16).

### CORS errors when loading WASM

Host the `web-ifc` WASM files on your own domain or configure your CDN with proper CORS headers.

### TypeScript type errors

Ensure your `@types/three` version matches your `three` version. The library uses `@types/three@0.175.0`.

```bash
npm install @types/three@0.175.0
```

### PostproductionRenderer not working

The `PostproductionRenderer` must be assigned to the world before the camera:

```typescript
world.renderer = new OBCF.PostproductionRenderer(components, container);
world.camera = new OBC.OrthoPerspectiveCamera(components); // After renderer
```

---

## 21. Complete Component Catalog

Below is the full list of every component in the library (v3.3.x), organized by package and category. Use `components.get(ComponentClass)` to access any of them.

### `@thatopen/components` (Core Package)

#### Core Category

| # | Component | UUID | Description | How to Use |
|---|-----------|------|-------------|------------|
| 1 | **Worlds** | `fdb61dc4-2ec1-4966-b83d-54ea795fad4a` | Manages all 3D worlds (scene + camera + renderer). Creates, tracks, and disposes worlds. | `components.get(OBC.Worlds)` then `worlds.create<Scene, Camera, Renderer>()` |
| 2 | **Clipper** | `66290bc5-18c4-4cd1-9379-2e17a0617611` | Creates, deletes, and manages interactive clipping planes in the 3D scene. | `components.get(OBC.Clipper)` then `clipper.create(world)` |
| 3 | **ConfigManager** | `b8c764e0-6b24-4e77-9a32-35fa728ee5b4` | Central manager for all component configurations. Stores `Configurator` instances. | `components.get(OBC.ConfigManager)` — mostly used internally by configurable components |
| 4 | **Disposer** | `76e9cd8e-ad8f-4753-9ef6-cbc60f7247fe` | Safely destroys Three.js objects (meshes, geometries, materials) to prevent memory leaks. | `components.get(OBC.Disposer)` then `disposer.destroy(object)` |
| 5 | **FastModelPickers** | `4a82430c-7ff2-49ea-9401-60807502dad6` | GPU-accelerated model picking using color-coded offscreen rendering. One picker per world. | `components.get(OBC.FastModelPickers)` then `pickers.get(world)` |
| 6 | **Grids** | `d1e814d5-b81c-4452-87a2-f039375e0489` | Creates and manages reference grids. One grid per world, auto-disposed with the world. | `components.get(OBC.Grids)` then `grids.create(world)` |
| 7 | **Raycasters** | `d5d8bdf0-db25-4952-b951-b643af207ace` | Manages raycasters for mouse-based picking. One raycaster per world, auto-disposed. | `components.get(OBC.Raycasters)` then `raycasters.get(world)` |
| 8 | **Viewpoints** | `ee867824-a796-408d-8aa0-4e5962a83c66` | Manages BCF-compliant camera viewpoints. Create, apply, and serialize viewpoints. | `components.get(OBC.Viewpoints)` then `viewpoints.create()` |
| 9 | **Views** | `fb22f1f5-6598-4664-a11d-de8963ae420f` | Manages 2D section views (floor plans, elevations). Creates views from IFC storeys or bounding boxes. | `components.get(OBC.Views)` then `views.createFromIfcStoreys()` |

#### Fragments Category

| # | Component | UUID | Description | How to Use |
|---|-----------|------|-------------|------------|
| 10 | **FragmentsManager** | `fef46874-46a3-461b-8c44-2922ab77c806` | Central component for loading, managing, and querying Fragments models. The core of all model operations. | `components.get(OBC.FragmentsManager)` then `fragments.init(workerUrl)` |
| 11 | **IfcLoader** | `a659add7-1418-4771-a0d6-7d4d438e4624` | Converts IFC files into the Fragments format. Wraps web-ifc for parsing. | `components.get(OBC.IfcLoader)` then `await ifcLoader.setup()` and `await ifcLoader.load(buffer)` |
| 12 | **Classifier** | `e25a7f3c-46c4-4a14-9d3d-5115f24ebeb7` | Groups BIM items by category, storey, model, or custom criteria. Supports static and dynamic groups. | `components.get(OBC.Classifier)` then `await classifier.byCategory()` |
| 13 | **Hider** | `dd9ccf2d-8a21-4821-b7f6-2949add16a29` | Controls visibility of fragment elements. Show, hide, isolate, or toggle items. | `components.get(OBC.Hider)` then `await hider.set(false, modelIdMap)` |
| 14 | **ItemsFinder** | `0da7ad77-f734-42ca-942f-a074adfd1e3a` | Executes structured queries to find items by category, attributes, and relations. Serializable for storage. | `components.get(OBC.ItemsFinder)` then `finder.create("name", queries)` |
| 15 | **BoundingBoxer** | `d1444724-dba6-4cdd-a0c7-68ee1450d166` | Computes bounding boxes from fragment models/items. Useful for camera fitting and orientation. | `components.get(OBC.BoundingBoxer)` then `boxer.addFromModels()` and `boxer.get()` |

#### Measurement Category

| # | Component | UUID | Description | How to Use |
|---|-----------|------|-------------|------------|
| 16 | **MeasurementUtils** | `267ca032-672f-4cb0-afa9-d24e904f39d6` | Low-level utilities for volume calculation, unit conversion, and point-to-line distance. | `components.get(OBC.MeasurementUtils)` then `await utils.getItemsVolume(map)` |

#### OpenBIM Category

| # | Component | UUID | Description | How to Use |
|---|-----------|------|-------------|------------|
| 17 | **BCFTopics** | `de977976-e4f6-4e4f-a01a-204727839802` | Manages BCF (Building Collaboration Format) topics for issue tracking, comments, and viewpoints. Import/export BCF ZIP files. | `components.get(OBC.BCFTopics)` then `bcfTopics.setup()` and `bcfTopics.create()` |
| 18 | **IDSSpecifications** | `9f0b9f78-9b2e-481a-b766-2fbfd01f342c` | Manages IDS (Information Delivery Specification) for model validation. Import IDS XML, run checks. | `components.get(OBC.IDSSpecifications)` then `ids.import(xml)` and `spec.check()` |

#### Scene Types (not singleton components, instantiated per-world)

| Class | Description | How to Use |
|-------|-------------|------------|
| **SimpleScene** | Basic Three.js scene with configurable ambient + directional lighting. | `world.scene = new OBC.SimpleScene(components)` then `world.scene.setup()` |
| **ShadowedScene** | Extends SimpleScene with efficient cascade shadow mapping. | `world.scene = new OBC.ShadowedScene(components)` then `world.scene.setup({ shadows: { cascade: 1, resolution: 512 } })` |
| **SimpleCamera** | Camera with orbit controls via `camera-controls`. | `world.camera = new OBC.SimpleCamera(components)` |
| **OrthoPerspectiveCamera** | Extends SimpleCamera with ortho/perspective toggle, first-person mode, and plan mode. | `world.camera = new OBC.OrthoPerspectiveCamera(components)` |
| **SimpleRenderer** | Basic WebGL renderer. | `world.renderer = new OBC.SimpleRenderer(components, container)` |

---

### `@thatopen/components-front` (Front Package)

#### Core Category

| # | Component | UUID | Description | How to Use |
|---|-----------|------|-------------|------------|
| 19 | **ClipStyler** | `24dfc306-a3c4-410f-8071-babc4afa5e4d` | Adds styled edges and fills to clipping planes for architectural section drawings. | `components.get(OBCF.ClipStyler)` then `clipStyler.world = world` |
| 20 | **Marker** | `4079eb91-79b0-4ede-bcf2-15b837129236` | Creates 2D HTML markers in 3D space with automatic clustering. Supports static and dynamic markers. | `components.get(OBCF.Marker)` then `marker.create(world, element, position)` |

#### Fragments Category

| # | Component | UUID | Description | How to Use |
|---|-----------|------|-------------|------------|
| 21 | **Highlighter** | `cb8a76f2-654a-4b50-80c6-66fd83cafd77` | Selection and color-based highlighting of fragment items. Built-in click-to-select, custom styles. | `components.get(OBCF.Highlighter)` then `highlighter.setup({ world })` |
| 22 | **Hoverer** | `26fbd870-b1b2-4b71-b747-4063d484de1b` | Mouse hover effects with animated transparent overlays on BIM elements. | `components.get(OBCF.Hoverer)` then `hoverer.world = world; hoverer.enabled = true` |
| 23 | **Mesher** | `ab45d0a7-feea-4afc-927c-80832dae76dd` | Creates THREE.Mesh objects from fragment data. Used internally by Outliner and Hoverer for visual effects. | `components.get(OBCF.Mesher)` then `await mesher.get(modelIdMap)` |
| 24 | **Outliner** | `2fd3bcc5-b3b6-4ded-9f64-f47a02854a10` | Colored outline effect around selected fragments. Requires PostproductionRenderer. | `components.get(OBCF.Outliner)` then `outliner.world = world; outliner.enabled = true` |

#### Measurement Category

| # | Component | UUID | Description | How to Use |
|---|-----------|------|-------------|------------|
| 25 | **LengthMeasurement** | `2f9bcacf-18a9-4be6-a293-e898eae64ea1` | Measures distances between 2 points in 3D. Supports free and edge-snapping modes. | `components.get(OBCF.LengthMeasurement)` then set `world` and `enabled = true` |
| 26 | **AreaMeasurement** | `09b78c1f-0ff1-4630-a818-ceda3d878c75` | Measures surface areas by clicking polygon vertices. Supports free, square, and face modes. | `components.get(OBCF.AreaMeasurement)` then set `world` and `enabled = true` |
| 27 | **AngleMeasurement** | `2c88a142-2378-422e-b26a-bb2710841813` | Measures angles between 3 points and displays a visual arc with the numeric value. | `components.get(OBCF.AngleMeasurement)` then set `world` and `enabled = true` |
| 28 | **VolumeMeasurement** | `01f885ab-ec4e-4e6c-a853-9dfc0d6766ed` | Measures volumes of BIM elements and displays a 3D symbol with the numeric value. | `components.get(OBCF.VolumeMeasurement)` then set `world` and `enabled = true` |

#### Civil Engineering Category

| # | Component | UUID | Description | How to Use |
|---|-----------|------|-------------|------------|
| 29 | **CivilNavigators** | `0a59c09e-2b49-474a-9320-99f51f40f182` | Navigates and visualizes civil engineering alignment data (roads, railways) in 3D. | `components.get(OBCF.CivilNavigators)` |
| 30 | **CivilCrossSectionNavigator** | `96b2c87e-d90b-4639-8257-8f01136fe324` | Navigates and visualizes cross sections of civil engineering models. | `components.get(OBCF.CivilCrossSectionNavigator)` |

#### Renderer Types (not singleton components, instantiated per-world)

| Class | Description | How to Use |
|-------|-------------|------------|
| **PostproductionRenderer** | Extends SimpleRenderer with post-processing (outlines, AO, gloss, SMAA). Required for Outliner. | `world.renderer = new OBCF.PostproductionRenderer(components, container)` |
