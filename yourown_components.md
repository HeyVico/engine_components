# Building Your Own Components

> **Purpose**: This guide details how to build custom components that integrate seamlessly with the `@thatopen/components` ecosystem. It covers the required patterns, restrictions, lifecycle hooks, and best practices you must follow.

---

## Table of Contents

1. [Component Architecture Overview](#1-component-architecture-overview)
2. [Clean Components Guide (Official Conventions)](#2-clean-components-guide-official-conventions)
3. [Step-by-Step: Creating a Custom Component](#3-step-by-step-creating-a-custom-component)
4. [The UUID Requirement](#4-the-uuid-requirement)
5. [Implementing Interfaces](#5-implementing-interfaces)
   - 5.1 [Disposable](#51-disposable)
   - 5.2 [Updateable](#52-updateable)
   - 5.3 [Configurable](#53-configurable)
   - 5.4 [Hideable](#54-hideable)
   - 5.5 [Createable](#55-createable)
   - 5.6 [Resizeable](#56-resizeable)
   - 5.7 [Serializable](#57-serializable)
   - 5.8 [Eventable](#58-eventable)
6. [Event System Usage](#6-event-system-usage)
7. [Working with Worlds](#7-working-with-worlds)
8. [Working with Fragments & ModelIdMap](#8-working-with-fragments--modelidmap)
9. [Working with the Raycaster](#9-working-with-the-raycaster)
10. [DOM Event Management Pattern](#10-dom-event-management-pattern)
11. [Configuration Management](#11-configuration-management)
12. [Complete Example: Custom Selection Info Panel Component](#12-complete-example-custom-selection-info-panel-component)
13. [Complete Example: Custom Annotation Component](#13-complete-example-custom-annotation-component)
14. [Restrictions & Rules](#14-restrictions--rules)
15. [Testing Your Component](#15-testing-your-component)
16. [Publishing as a Separate Package](#16-publishing-as-a-separate-package)

---

## 1. Component Architecture Overview

Every component in this library follows a strict architectural pattern:

```
Base (abstract)
  └── Component (abstract)
        └── Your Custom Component
```

**Key principles:**

- **Singleton per `Components` instance**: Each component class can only be instantiated once per `Components` instance. It is identified by a static `uuid`.
- **Accessed via `components.get()`**: Never instantiate components with `new` from outside. Use `components.get(MyComponent)` — it will auto-create the instance if it doesn't exist.
- **Self-registering**: Components register themselves in the constructor via `this.components.add(uuid, this)`.
- **Lifecycle-managed**: The `Components` class handles the animation loop, auto-updating `Updateable` components and auto-disposing `Disposable` components.

---

## 2. Clean Components Guide (Official Conventions)

These conventions are derived from the [official clean components guide](https://docs.thatopen.com/components/clean-components-guide) and are followed throughout the library.

### File Structure

```
MyComponent/
  index.ts          ← Primary file, contains the class extending Component
  src/
    index.ts        ← Re-exports all supporting files
    helper.ts       ← Supporting classes, utilities
    types.ts        ← Interfaces and type definitions
```

- Name the primary file `index.ts` and store it in a folder matching the component name.
- Use a `src` subfolder for supporting files with its own `index.ts` for exports.

### TypeScript Conventions

1. **Single Responsibility**: Each component should do one thing well.
2. **Private member prefix**: Always prefix private members with underscore: `_customProperty`, `_internalMap`.
3. **Avoid `!` operator**: Never use the non-null assertion operator. Use `?` optional chaining or create getters that throw descriptive errors:
   ```typescript
   // BAD
   this._world!.scene.three.add(mesh);

   // GOOD
   private get world() {
     if (!this._world) {
       throw new Error("MyComponent: world must be set before use.");
     }
     return this._world;
   }
   ```
4. **Minimize `any`**: Use proper generics and type narrowing. If `any` is unavoidable, add a comment explaining why.
5. **Declare private properties before constructor**: Not within the constructor body.
   ```typescript
   // GOOD
   private _enabled = false;
   private _world: OBC.World | null = null;

   constructor(components: OBC.Components) {
     super(components);
     // ...
   }
   ```
6. **Events are `readonly`**: Always declare events as `readonly` and initialize them directly:
   ```typescript
   readonly onDisposed = new OBC.Event<string>();
   readonly onItemCreated = new OBC.Event<MyItem>();
   ```
7. **Implement interfaces for uniformity**: Use `Disposable`, `Hideable`, `Createable`, etc. to ensure your component follows expected patterns.

### Memory Management (Critical)

This is the most important rule. Memory leaks in 3D applications cause performance degradation and crashes — especially in SPAs (Single Page Applications) like React apps.

**You must handle three categories of cleanup in `dispose()`:**

1. **Three.js Objects & Materials**: Use Three.js's built-in `dispose()` method or the library's `Disposer` component. Clear arrays afterward.
   ```typescript
   // Using the Disposer component
   const disposer = this.components.get(OBC.Disposer);
   disposer.destroy(this._mesh, true, true);

   // Manual disposal
   this._geometry.dispose();
   this._material.dispose();
   this._meshes = [];
   ```

2. **Event Listeners**: Remove all listeners added to DOM elements or `window`. Store handler references as arrow functions so they can be removed by reference.
   ```typescript
   // Store as arrow function property (not method)
   private _onClick = () => { /* ... */ };

   // Remove in dispose
   container.removeEventListener("click", this._onClick);
   ```

3. **Large Data Structures**: Reset data-heavy arrays, maps, and objects to empty values to expedite garbage collection.
   ```typescript
   this._largeDataMap.clear();
   this._itemsArray = [];
   this._cachedResults = {};
   ```

### Documentation Conventions

- Avoid referencing specific code details in instructional text. Write documentation that remains valid even after code updates.
- Write "add the following code" rather than "call `scene.add()`" — this makes docs resilient to API changes.

### Component Logic vs UI

- Keep components decoupled from UI logic. A component should provide data and events; the UI layer (React, Vue, etc.) consumes them.
- Never put DOM manipulation inside a core component — that belongs in `@thatopen/components-front` or your UI layer.

### Language Support

TypeScript is **recommended** but not required. JavaScript versions of components are identical minus type annotations. However, using TypeScript gives you:
- IDE autocompletion and TSDoc documentation
- Compile-time type checking for UUID, event types, and interface compliance
- Better maintainability and refactoring support

---

## 3. Step-by-Step: Creating a Custom Component

Here is the minimal skeleton for a custom component:

```typescript
import * as OBC from "@thatopen/components";

export class MyCustomComponent extends OBC.Component implements OBC.Disposable {
  // 1. REQUIRED: Static UUID — must be unique across all components
  static readonly uuid = "a1b2c3d4-e5f6-7890-abcd-ef1234567890" as const;

  // 2. REQUIRED: Component.enabled — controls whether this component is active
  enabled = true;

  // 3. REQUIRED for Disposable: onDisposed event
  readonly onDisposed = new OBC.Event<string>();

  // 4. Constructor — register with the Components system
  constructor(components: OBC.Components) {
    super(components);
    this.components.add(MyCustomComponent.uuid, this);
  }

  // 5. REQUIRED for Disposable: dispose method
  dispose() {
    this.enabled = false;
    // Clean up resources here...
    this.onDisposed.trigger(MyCustomComponent.uuid);
    this.onDisposed.reset();
  }
}
```

**Usage:**

```typescript
const components = new OBC.Components();
const myComponent = components.get(MyCustomComponent);
myComponent.enabled = true;
```

---

## 4. The UUID Requirement

Every component **must** have a `static readonly uuid` property. This UUID:

- Must be a valid UUID v4 string (validated at registration time by `UUID.validate()`)
- Must be unique across **all** components in the application
- Is declared with `as const` for type narrowing
- Is used as the key in `components.list` (a `DataMap<string, Component>`)

**Generating a UUID:**

Use any UUID v4 generator. For example:

```bash
# Node.js
node -e "console.log(require('crypto').randomUUID())"

# Online: https://www.uuidgenerator.net/version4
```

**What happens if UUIDs collide:**

```typescript
// This will throw:
// "You're trying to add a component that already exists in the components instance."
components.add(existingUuid, newInstance);
```

---

## 5. Implementing Interfaces

Components gain capabilities by implementing interfaces. The `Base` class provides runtime checks for each interface.

### 5.1 Disposable

**When to implement**: Always. Every component should clean up after itself.

```typescript
import * as OBC from "@thatopen/components";

export class MyComponent extends OBC.Component implements OBC.Disposable {
  static readonly uuid = "..." as const;
  enabled = true;

  readonly onDisposed = new OBC.Event<string>();

  // Internal resources
  private _material = new THREE.MeshBasicMaterial();
  private _geometry = new THREE.BoxGeometry();
  private _listeners = new Map<string, () => void>();

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(MyComponent.uuid, this);
  }

  dispose() {
    // 1. Disable the component
    this.enabled = false;

    // 2. Remove DOM event listeners
    for (const [event, handler] of this._listeners) {
      document.removeEventListener(event, handler);
    }
    this._listeners.clear();

    // 3. Dispose Three.js resources
    this._material.dispose();
    this._geometry.dispose();

    // 4. Clear any data structures
    // (maps, sets, arrays...)

    // 5. Reset all events (prevent memory leaks from subscribers)
    // Reset other events first...

    // 6. Trigger and reset onDisposed LAST
    this.onDisposed.trigger(MyComponent.uuid);
    this.onDisposed.reset();
  }
}
```

**Disposal order matters**: `onDisposed` should be triggered last so that external listeners (like `Components.list` cleanup) can still reference the component.

### 5.2 Updateable

**When to implement**: When your component needs to run logic every frame (animation, continuous checks, etc.)

```typescript
export class AnimatedComponent
  extends OBC.Component
  implements OBC.Disposable, OBC.Updateable
{
  static readonly uuid = "..." as const;
  enabled = true;

  readonly onDisposed = new OBC.Event();
  readonly onBeforeUpdate = new OBC.Event<AnimatedComponent>();
  readonly onAfterUpdate = new OBC.Event<AnimatedComponent>();

  private _rotation = 0;
  private _mesh: THREE.Mesh | null = null;

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(AnimatedComponent.uuid, this);
  }

  // Called automatically every frame by the Components animation loop
  update(delta?: number) {
    if (!this._mesh || !delta) return;

    this.onBeforeUpdate.trigger(this);

    this._rotation += delta;
    this._mesh.rotation.y = this._rotation;

    this.onAfterUpdate.trigger(this);
  }

  dispose() {
    this.enabled = false;
    this.onBeforeUpdate.reset();
    this.onAfterUpdate.reset();
    this.onDisposed.trigger();
    this.onDisposed.reset();
  }
}
```

**Important**: The `Components` animation loop only calls `update()` if both `component.enabled === true` AND the component passes the `isUpdateable()` check. The check looks for `onAfterUpdate`, `onBeforeUpdate`, and `update` in the instance.

### 5.3 Configurable

**When to implement**: When your component has settings that can be changed at runtime.

```typescript
interface MyConfig {
  color: THREE.Color;
  opacity: number;
  visible: boolean;
}

export class ConfigurableComponent
  extends OBC.Component
  implements OBC.Disposable, OBC.Configurable<MyConfig, MyConfig>
{
  static readonly uuid = "..." as const;
  enabled = true;
  isSetup = false;

  readonly onDisposed = new OBC.Event();
  readonly onSetup = new OBC.Event();

  config: Required<MyConfig> = {
    color: new THREE.Color(0xff0000),
    opacity: 0.5,
    visible: true,
  };

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(ConfigurableComponent.uuid, this);
  }

  setup(config?: Partial<MyConfig>) {
    if (config) {
      this.config = { ...this.config, ...config };
    }
    // Apply configuration...
    this.isSetup = true;
    this.onSetup.trigger();
  }

  dispose() {
    this.enabled = false;
    this.isSetup = false;
    this.onSetup.reset();
    this.onDisposed.trigger();
    this.onDisposed.reset();
  }
}
```

### 5.4 Hideable

**When to implement**: When your component has a visual representation that can be toggled.

```typescript
export class VisualComponent
  extends OBC.Component
  implements OBC.Disposable, OBC.Hideable
{
  static readonly uuid = "..." as const;
  enabled = true;

  readonly onDisposed = new OBC.Event();

  private _visible = true;
  private _meshes: THREE.Mesh[] = [];

  get visible() {
    return this._visible;
  }

  set visible(value: boolean) {
    this._visible = value;
    for (const mesh of this._meshes) {
      mesh.visible = value;
    }
  }

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(VisualComponent.uuid, this);
  }

  dispose() {
    this.enabled = false;
    this.onDisposed.trigger();
    this.onDisposed.reset();
  }
}
```

### 5.5 Createable

**When to implement**: When your component creates/destroys instances of something (like clipping planes, annotations, measurements).

```typescript
export class AnnotationComponent
  extends OBC.Component
  implements OBC.Disposable, OBC.Createable
{
  static readonly uuid = "..." as const;
  enabled = true;

  readonly onDisposed = new OBC.Event();
  readonly list = new Map<string, Annotation>();

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(AnnotationComponent.uuid, this);
  }

  create(data: { world: OBC.World; text: string; position: THREE.Vector3 }) {
    const annotation = new Annotation(data);
    this.list.set(annotation.id, annotation);
  }

  delete(id: string) {
    const annotation = this.list.get(id);
    if (annotation) {
      annotation.dispose();
      this.list.delete(id);
    }
  }

  dispose() {
    for (const [, annotation] of this.list) {
      annotation.dispose();
    }
    this.list.clear();
    this.onDisposed.trigger();
    this.onDisposed.reset();
  }
}
```

### 5.6 Resizeable

**When to implement**: When your component has dimensions that can change (custom renderers, viewports).

```typescript
export class ResizeableComponent
  extends OBC.Component
  implements OBC.Disposable, OBC.Resizeable
{
  static readonly uuid = "..." as const;
  enabled = true;

  readonly onDisposed = new OBC.Event();
  readonly onResize = new OBC.Event<THREE.Vector2>();

  resize(size?: THREE.Vector2) {
    const width = size?.x ?? window.innerWidth;
    const height = size?.y ?? window.innerHeight;
    // Apply sizing...
    this.onResize.trigger(new THREE.Vector2(width, height));
  }

  getSize(): THREE.Vector2 {
    return new THREE.Vector2(/* current width */, /* current height */);
  }

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(ResizeableComponent.uuid, this);
  }

  dispose() {
    this.onResize.reset();
    this.onDisposed.trigger();
    this.onDisposed.reset();
  }
}
```

### 5.7 Serializable

**When to implement**: When your component's state needs to be saved/loaded (e.g., to/from Firebase).

```typescript
interface AnnotationData {
  id: string;
  text: string;
  position: { x: number; y: number; z: number };
}

interface AnnotationSettings {
  defaultColor: string;
}

export class SerializableAnnotations
  extends OBC.Component
  implements
    OBC.Disposable,
    OBC.Serializable<AnnotationData, AnnotationSettings>
{
  static readonly uuid = "..." as const;
  enabled = true;
  readonly onDisposed = new OBC.Event();

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(SerializableAnnotations.uuid, this);
  }

  export(): OBC.SerializationResult<AnnotationData, AnnotationSettings> {
    return {
      data: [
        // Array of annotation data objects
      ],
      settings: {
        defaultColor: "#ff0000",
      },
    };
  }

  import(result: OBC.SerializationResult<AnnotationData, AnnotationSettings>) {
    if (result.settings) {
      // Apply settings
    }
    if (result.data) {
      for (const item of result.data) {
        // Recreate annotations from data
      }
    }
  }

  dispose() {
    this.onDisposed.trigger();
    this.onDisposed.reset();
  }
}
```

### 5.8 Eventable

**When to implement**: When your component has multiple event groups that should be managed (toggled/reset) together.

```typescript
export class EventableComponent
  extends OBC.Component
  implements OBC.Disposable, OBC.Eventable
{
  static readonly uuid = "..." as const;
  enabled = true;

  readonly onDisposed = new OBC.Event();
  readonly onClick = new OBC.Event<THREE.Vector3>();
  readonly onHover = new OBC.Event<THREE.Vector3>();

  // EventManager groups events for batch operations
  eventManager = new OBC.EventManager();

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(EventableComponent.uuid, this);
    // Register events with the manager
    this.eventManager.list.add(this.onClick);
    this.eventManager.list.add(this.onHover);
  }

  dispose() {
    // Reset all events at once
    this.eventManager.reset();
    this.onDisposed.trigger();
    this.onDisposed.reset();
  }
}
```

---

## 6. Event System Usage

### Creating Events

```typescript
// Typed event
readonly onItemSelected = new OBC.Event<{ modelId: string; localId: number }>();

// Void event (no data)
readonly onCleared = new OBC.Event<void>();

// Async event (handlers are awaited sequentially)
readonly onBeforeSave = new OBC.AsyncEvent<void>();
```

### Subscribing / Unsubscribing

```typescript
// Subscribe
const handler = (data: { modelId: string; localId: number }) => {
  console.log(`Selected item ${data.localId} in model ${data.modelId}`);
};
myComponent.onItemSelected.add(handler);

// Unsubscribe (must pass the same function reference)
myComponent.onItemSelected.remove(handler);
```

### Triggering Events

```typescript
// From within your component
this.onItemSelected.trigger({ modelId: "abc", localId: 42 });
```

### Best Practices for Events

1. **Declare events as `readonly`** — they should never be reassigned.
2. **Reset events in `dispose()`** — prevents memory leaks from dangling subscribers.
3. **Trigger `onDisposed` last** — external cleanup code might need the component to still be accessible.
4. **Use typed generics** — `Event<string>`, not `Event<any>`.
5. **Arrow functions for `this` binding** — if you need `this` in a handler, declare it as an arrow:
   ```typescript
   private onSomething = () => {
     this.doThing(); // `this` is correctly bound
   };
   ```

---

## 7. Working with Worlds

Many components need a reference to a `World`. Follow this pattern:

```typescript
export class WorldAwareComponent extends OBC.Component implements OBC.Disposable {
  static readonly uuid = "..." as const;
  enabled = true;
  readonly onDisposed = new OBC.Event();

  private _world: OBC.World | null = null;

  get world() {
    return this._world;
  }

  set world(value: OBC.World | null) {
    // Clean up old world
    if (this._world) {
      this.setupEvents(false);
    }

    this._world = value;

    // Set up new world
    if (value) {
      this.setupEvents(true);
    }
  }

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(WorldAwareComponent.uuid, this);
  }

  private setupEvents(active: boolean) {
    if (!this._world || this._world.isDisposing) return;
    if (!this._world.renderer) return;

    const container = this._world.renderer.three.domElement;

    // Always remove first, then add if active
    container.removeEventListener("click", this.onClick);
    if (active) {
      container.addEventListener("click", this.onClick);
    }
  }

  private onClick = () => {
    // Handle click...
  };

  dispose() {
    this.world = null; // This triggers cleanup via the setter
    this.onDisposed.trigger();
    this.onDisposed.reset();
  }
}
```

**Restrictions when working with worlds:**

- Always check `world.isDisposing` before accessing world elements — a world being disposed will have its scene/camera/renderer in an invalid state.
- Always check `world.renderer` exists — some worlds are headless (no renderer).
- Clean up event listeners when the world changes or is disposed.
- Use `world.onDisposed.add()` to auto-cleanup when the world is destroyed.

---

## 8. Working with Fragments & ModelIdMap

The `ModelIdMap` type is the universal way to reference BIM elements:

```typescript
type ModelIdMap = {
  [modelId: string]: Set<number>;
};
```

- **Keys** are model identifiers (strings matching `FragmentsModel.modelId`)
- **Values** are sets of local IDs (integers identifying individual BIM elements within a model)

### Using ModelIdMapUtils

```typescript
import * as OBC from "@thatopen/components";

// Join multiple maps (union)
const combined = OBC.ModelIdMapUtils.join([map1, map2]);

// Intersect multiple maps
const common = OBC.ModelIdMapUtils.intersect([map1, map2]);

// Clone a map
const copy = OBC.ModelIdMapUtils.clone(originalMap);

// Add items from one map to another (modifies target in-place)
OBC.ModelIdMapUtils.add(targetMap, sourceMap);

// Remove items (modifies target in-place)
OBC.ModelIdMapUtils.remove(targetMap, itemsToRemove);

// Check equality
const equal = OBC.ModelIdMapUtils.isEqual(map1, map2);
```

### Accessing FragmentsManager

```typescript
export class MyFragmentComponent extends OBC.Component implements OBC.Disposable {
  static readonly uuid = "..." as const;
  enabled = true;
  readonly onDisposed = new OBC.Event();

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(MyFragmentComponent.uuid, this);
  }

  async getSelectedItemData(items: OBC.ModelIdMap) {
    const fragments = this.components.get(OBC.FragmentsManager);
    const data = await fragments.getData(items);
    return data;
  }

  async highlightItems(items: OBC.ModelIdMap) {
    const fragments = this.components.get(OBC.FragmentsManager);
    await fragments.highlight(
      { color: new THREE.Color("#ff0000"), opacity: 1, renderedFaces: 1 },
      items,
    );
    await fragments.core.update(true);
  }

  dispose() {
    this.onDisposed.trigger();
    this.onDisposed.reset();
  }
}
```

---

## 9. Working with the Raycaster

Use the `Raycasters` component to perform picking in your component:

```typescript
async pickElement(world: OBC.World) {
  const raycasters = this.components.get(OBC.Raycasters);
  const raycaster = raycasters.get(world);

  // Cast from current mouse position
  const result = await raycaster.castRay();
  if (!result) return null;

  return {
    point: result.point,
    normal: result.normal || result.face?.normal,
    object: result.object,
  };
}
```

For fragment-based raycasting (returns `localId` and model reference):

```typescript
async pickFragment(world: OBC.World) {
  const raycasters = this.components.get(OBC.Raycasters);
  const raycaster = raycasters.get(world);
  const result = await raycaster.castRay() as any;

  if (!result || result.localId === undefined) return null;

  return {
    modelId: result.fragments.modelId,
    localId: result.localId as number,
    point: result.point as THREE.Vector3,
  };
}
```

---

## 10. DOM Event Management Pattern

When your component attaches DOM events, always follow this pattern to prevent leaks:

```typescript
export class DOMComponent extends OBC.Component implements OBC.Disposable {
  static readonly uuid = "..." as const;
  enabled = true;
  readonly onDisposed = new OBC.Event();

  private _world: OBC.World | null = null;

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(DOMComponent.uuid, this);
  }

  set world(value: OBC.World | null) {
    this.setupEvents(false); // Remove from old world
    this._world = value;
    if (value) {
      this.setupEvents(true); // Add to new world
    }
  }

  // CRITICAL: This method MUST handle both adding and removing listeners
  private setupEvents(active: boolean) {
    if (!this._world || this._world.isDisposing) return;
    if (!this._world.renderer) return;

    const container = this._world.renderer.three.domElement;

    // ALWAYS remove first (idempotent)
    container.removeEventListener("pointerdown", this.onPointerDown);
    container.removeEventListener("pointermove", this.onPointerMove);
    container.removeEventListener("pointerup", this.onPointerUp);

    // Only add if activating
    if (active) {
      container.addEventListener("pointerdown", this.onPointerDown);
      container.addEventListener("pointermove", this.onPointerMove);
      container.addEventListener("pointerup", this.onPointerUp);
    }
  }

  // Use arrow functions for correct `this` binding
  private onPointerDown = (_event: PointerEvent) => {
    if (!this.enabled) return;
    // ...
  };

  private onPointerMove = (_event: PointerEvent) => {
    if (!this.enabled) return;
    // ...
  };

  private onPointerUp = (_event: PointerEvent) => {
    if (!this.enabled) return;
    // ...
  };

  dispose() {
    this.setupEvents(false);
    this._world = null;
    this.onDisposed.trigger();
    this.onDisposed.reset();
  }
}
```

**Rules:**

1. **Always define handlers as arrow function properties** (not regular methods) — this ensures `this` is correctly bound without `.bind()`.
2. **Always remove before adding** — prevents double-registration.
3. **Check `world.isDisposing`** — prevents accessing disposed elements.
4. **Check `this.enabled`** at the start of every handler — allows disabling the component without removing listeners.
5. **Remove all listeners in `dispose()`** — prevents zombie event handlers.

---

## 11. Configuration Management

For components with rich configuration, use the `ConfigManager` pattern from the library:

```typescript
import * as OBC from "@thatopen/components";

interface MyComponentConfig {
  threshold: number;
  color: THREE.Color;
  autoActivate: boolean;
}

export class MyConfigurableComponent
  extends OBC.Component
  implements OBC.Disposable, OBC.Configurable<MyComponentConfig, MyComponentConfig>
{
  static readonly uuid = "..." as const;
  enabled = true;
  isSetup = false;

  readonly onDisposed = new OBC.Event();
  readonly onSetup = new OBC.Event();

  config: Required<MyComponentConfig> = {
    threshold: 50,
    color: new THREE.Color(0xff0000),
    autoActivate: true,
  };

  private _defaultConfig: MyComponentConfig = {
    threshold: 50,
    color: new THREE.Color(0xff0000),
    autoActivate: true,
  };

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(MyConfigurableComponent.uuid, this);
  }

  setup(config?: Partial<MyComponentConfig>) {
    const fullConfig = { ...this._defaultConfig, ...config };
    this.config = fullConfig;

    // Apply configuration
    if (this.config.autoActivate) {
      this.enabled = true;
    }

    this.isSetup = true;
    this.onSetup.trigger();
  }

  dispose() {
    this.enabled = false;
    this.isSetup = false;
    this.onSetup.reset();
    this.onDisposed.trigger();
    this.onDisposed.reset();
  }
}
```

---

## 12. Complete Example: Custom Selection Info Panel Component

This component listens to the `Highlighter` selection events and exposes selected item data:

```typescript
import * as THREE from "three";
import * as OBC from "@thatopen/components";
import * as OBCF from "@thatopen/components-front";

export interface SelectionInfo {
  modelId: string;
  localIds: number[];
  data: Record<string, any>[];
}

export class SelectionInfoPanel extends OBC.Component implements OBC.Disposable {
  static readonly uuid = "f47ac10b-58cc-4372-a567-0e02b2c3d479" as const;

  enabled = true;
  readonly onDisposed = new OBC.Event<string>();
  readonly onSelectionChanged = new OBC.Event<SelectionInfo | null>();

  private _world: OBC.World | null = null;
  private _highlighterHandler: (() => void) | null = null;
  private _clearHandler: (() => void) | null = null;

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(SelectionInfoPanel.uuid, this);
  }

  setup(world: OBC.World) {
    this._world = world;

    const highlighter = this.components.get(OBCF.Highlighter);

    // Make sure highlighter is set up
    if (!highlighter.isSetup) {
      highlighter.setup({ world });
    }

    // Listen to selection changes
    this._highlighterHandler = async () => {
      if (!this.enabled) return;
      const selection = highlighter.selection["select"];
      if (!selection || Object.keys(selection).length === 0) {
        this.onSelectionChanged.trigger(null);
        return;
      }

      const fragments = this.components.get(OBC.FragmentsManager);
      const data = await fragments.getData(selection);

      for (const [modelId, items] of Object.entries(data)) {
        this.onSelectionChanged.trigger({
          modelId,
          localIds: [...(selection[modelId] || [])],
          data: items,
        });
      }
    };

    this._clearHandler = () => {
      this.onSelectionChanged.trigger(null);
    };

    highlighter.events["select"].onHighlight.add(this._highlighterHandler);
    highlighter.events["select"].onClear.add(this._clearHandler);
  }

  dispose() {
    this.enabled = false;

    if (this._highlighterHandler || this._clearHandler) {
      const highlighter = this.components.get(OBCF.Highlighter);
      if (this._highlighterHandler) {
        highlighter.events["select"]?.onHighlight.remove(this._highlighterHandler);
      }
      if (this._clearHandler) {
        highlighter.events["select"]?.onClear.remove(this._clearHandler);
      }
    }

    this._world = null;
    this.onSelectionChanged.reset();
    this.onDisposed.trigger(SelectionInfoPanel.uuid);
    this.onDisposed.reset();
  }
}
```

**Usage in React:**

```tsx
useEffect(() => {
  const infoPanel = components.get(SelectionInfoPanel);
  infoPanel.setup(world);

  infoPanel.onSelectionChanged.add((info) => {
    if (info) {
      console.log("Selected:", info.modelId, info.localIds);
      // Update React state with info.data for your UI
    } else {
      console.log("Selection cleared");
    }
  });

  return () => {
    // No need to manually dispose — components.dispose() handles it
  };
}, []);
```

---

## 13. Complete Example: Custom Annotation Component

A component that places 3D annotations on BIM models:

```typescript
import * as THREE from "three";
import * as OBC from "@thatopen/components";

interface AnnotationData {
  id: string;
  text: string;
  position: THREE.Vector3;
  color: string;
}

export class AnnotationManager
  extends OBC.Component
  implements OBC.Disposable, OBC.Createable, OBC.Serializable<AnnotationData>
{
  static readonly uuid = "6ba7b810-9dad-11d1-80b4-00c04fd430c8" as const;

  enabled = true;
  readonly onDisposed = new OBC.Event<string>();
  readonly onAnnotationCreated = new OBC.Event<AnnotationData>();
  readonly onAnnotationDeleted = new OBC.Event<string>();

  readonly list = new Map<string, {
    data: AnnotationData;
    sprite: THREE.Sprite;
  }>();

  private _world: OBC.World | null = null;
  private _nextId = 0;

  constructor(components: OBC.Components) {
    super(components);
    this.components.add(AnnotationManager.uuid, this);
  }

  set world(value: OBC.World | null) {
    // Remove existing annotations from old scene
    if (this._world) {
      for (const [, item] of this.list) {
        item.sprite.removeFromParent();
      }
    }

    this._world = value;

    // Add annotations to new scene
    if (value) {
      for (const [, item] of this.list) {
        value.scene.three.add(item.sprite);
      }
    }
  }

  get world() {
    return this._world;
  }

  create(data: { text: string; position: THREE.Vector3; color?: string }) {
    if (!this._world) {
      throw new Error("AnnotationManager: world must be set before creating annotations.");
    }

    const id = `annotation-${this._nextId++}`;
    const color = data.color || "#ff0000";

    // Create a sprite for the annotation
    const canvas = document.createElement("canvas");
    canvas.width = 256;
    canvas.height = 128;
    const ctx = canvas.getContext("2d")!;
    ctx.fillStyle = color;
    ctx.fillRect(0, 0, 256, 128);
    ctx.fillStyle = "white";
    ctx.font = "24px Arial";
    ctx.textAlign = "center";
    ctx.fillText(data.text, 128, 72);

    const texture = new THREE.CanvasTexture(canvas);
    const material = new THREE.SpriteMaterial({ map: texture });
    const sprite = new THREE.Sprite(material);
    sprite.position.copy(data.position);
    sprite.scale.set(2, 1, 1);

    this._world.scene.three.add(sprite);

    const annotationData: AnnotationData = {
      id,
      text: data.text,
      position: data.position.clone(),
      color,
    };

    this.list.set(id, { data: annotationData, sprite });
    this.onAnnotationCreated.trigger(annotationData);
  }

  delete(id: string) {
    const item = this.list.get(id);
    if (!item) return;

    item.sprite.removeFromParent();
    item.sprite.material.dispose();
    if (item.sprite.material.map) {
      item.sprite.material.map.dispose();
    }

    this.list.delete(id);
    this.onAnnotationDeleted.trigger(id);
  }

  // Serializable implementation
  export(): OBC.SerializationResult<AnnotationData> {
    const data: AnnotationData[] = [];
    for (const [, item] of this.list) {
      data.push({
        ...item.data,
        position: item.data.position.clone(),
      });
    }
    return { data };
  }

  import(result: OBC.SerializationResult<AnnotationData>) {
    if (!result.data) return;
    for (const item of result.data) {
      this.create({
        text: item.text,
        position: new THREE.Vector3(
          item.position.x,
          item.position.y,
          item.position.z,
        ),
        color: item.color,
      });
    }
  }

  dispose() {
    this.enabled = false;

    for (const [id] of this.list) {
      this.delete(id);
    }
    this.list.clear();

    this._world = null;
    this.onAnnotationCreated.reset();
    this.onAnnotationDeleted.reset();
    this.onDisposed.trigger(AnnotationManager.uuid);
    this.onDisposed.reset();
  }
}
```

**Usage:**

```typescript
const annotations = components.get(AnnotationManager);
annotations.world = world;

// Create annotations
annotations.create({
  text: "Structural Issue",
  position: new THREE.Vector3(10, 5, 0),
  color: "#ff0000",
});

// Save to Firebase
const exported = annotations.export();
await setDoc(doc(db, "annotations", projectId), {
  data: JSON.stringify(exported),
});

// Load from Firebase
const snap = await getDoc(doc(db, "annotations", projectId));
const saved = JSON.parse(snap.data().data);
annotations.import(saved);

// Delete
annotations.delete("annotation-0");
```

---

## 14. Restrictions & Rules

### MUST follow

1. **Every component MUST extend `OBC.Component`** (or a subclass like `OBC.BaseWorldItem`).

2. **Every component MUST have a `static readonly uuid`** — a valid UUID v4 string with `as const`.

3. **Every component MUST have `enabled: boolean`** — this is abstract in `Component`.

4. **Every component MUST self-register** in its constructor:
   ```typescript
   this.components.add(MyComponent.uuid, this);
   ```

5. **Every component MUST implement `Disposable`** — memory leaks are unacceptable in 3D applications.

6. **`dispose()` MUST trigger `onDisposed` as its last action** and then call `onDisposed.reset()`.

7. **All events MUST be reset in `dispose()`** to prevent memory leaks from external subscribers.

8. **DOM event listeners MUST be removed in `dispose()`** — use the `setupEvents(active: boolean)` pattern.

9. **Three.js resources (geometries, materials, textures) MUST be disposed** — the browser cannot garbage-collect GPU resources.

10. **Components MUST be accessed via `components.get()`** — never instantiate a component directly with `new` from outside the library.

### MUST NOT do

1. **DO NOT create multiple instances** of the same component class. Components are singletons per `Components` instance.

2. **DO NOT store references to Three.js objects in React state** — use `useRef` instead. Putting them in state causes unnecessary re-renders and can lead to stale references.

3. **DO NOT access `world.scene`, `world.camera`, or `world.renderer` without null checks** — they may not be set yet or may be disposed.

4. **DO NOT use regular methods for DOM event handlers** — use arrow function properties to preserve `this` binding:
   ```typescript
   // BAD
   private handleClick(event: MouseEvent) { this.doSomething(); }

   // GOOD
   private handleClick = (event: MouseEvent) => { this.doSomething(); };
   ```

5. **DO NOT modify `component.components`** — the `Components` reference is set in the constructor and should never change.

6. **DO NOT use `any` types** — the library enforces strict TypeScript. Use proper generics and type narrowing.

7. **DO NOT hold references to disposed objects** — after calling `dispose()`, set references to `null`.

8. **DO NOT trigger events after `onDisposed` has been triggered** — the component is considered dead.

9. **DO NOT perform heavy computation in `update()`** — this runs every frame. Use workers or debouncing for expensive operations.

10. **DO NOT rely on component initialization order** — components should be self-contained. If you depend on another component, access it lazily via `this.components.get()`.

### SHOULD follow

1. **Use `DataMap` and `DataSet` from `@thatopen/fragments`** for observable collections — they provide `onItemSet`, `onBeforeDelete`, `onItemDeleted`, and `onCleared` events.

2. **Use `ModelIdMap` for any data referencing BIM elements** — it's the universal selection/reference format.

3. **Use `ModelIdMapUtils` for set operations on `ModelIdMap`** — join, intersect, clone, add, remove.

4. **Prefix private properties with `_`** — this is the convention used throughout the codebase.

5. **Name events with `on` prefix** — `onCreated`, `onDeleted`, `onSetup`, etc.

6. **Provide both `readonly` events and corresponding methods** — e.g., if you have `onSetup`, provide a `setup()` method.

7. **Check `this.enabled` at the start of public methods** — early return if disabled.

8. **Listen to `fragments.list.onBeforeDelete`** if your component holds per-model data — clean up when models are removed.

9. **Handle world disposal** — subscribe to `world.onDisposed` to auto-cleanup world-specific resources.

---

## 15. Testing Your Component

The library uses Jest for testing. Create a test file alongside your component:

```typescript
// MyComponent.test.ts
import * as OBC from "@thatopen/components";
import { MyComponent } from "./MyComponent";

describe("MyComponent", () => {
  let components: OBC.Components;

  beforeEach(() => {
    components = new OBC.Components();
  });

  afterEach(() => {
    components.dispose();
  });

  it("should be retrievable via components.get()", () => {
    const instance = components.get(MyComponent);
    expect(instance).toBeDefined();
    expect(instance).toBeInstanceOf(MyComponent);
  });

  it("should return the same instance on repeated get()", () => {
    const first = components.get(MyComponent);
    const second = components.get(MyComponent);
    expect(first).toBe(second);
  });

  it("should be enabled by default", () => {
    const instance = components.get(MyComponent);
    expect(instance.enabled).toBe(true);
  });

  it("should trigger onDisposed when disposed", () => {
    const instance = components.get(MyComponent);
    const handler = jest.fn();
    instance.onDisposed.add(handler);

    instance.dispose();

    expect(handler).toHaveBeenCalled();
  });

  it("should clean up resources on dispose", () => {
    const instance = components.get(MyComponent);
    instance.dispose();
    expect(instance.enabled).toBe(false);
  });
});
```

---

## 16. Publishing as a Separate Package

If you want to distribute your custom component as an npm package:

### package.json

```json
{
  "name": "@yourorg/my-bim-component",
  "version": "1.0.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "peerDependencies": {
    "@thatopen/components": "~3.3.0",
    "@thatopen/fragments": "~3.3.0",
    "three": ">=0.175.0"
  },
  "devDependencies": {
    "@thatopen/components": "~3.3.0",
    "@thatopen/fragments": "~3.3.0",
    "@types/three": "0.175.0",
    "three": "^0.175.0",
    "typescript": "^5.4.0"
  }
}
```

### Key rules for distribution

1. **Declare `@thatopen/components`, `@thatopen/fragments`, and `three` as `peerDependencies`** — never bundle them.
2. **Match the version range** of the packages you're targeting with `~` (tilde).
3. **Export your component from `index.ts`**:
   ```typescript
   export { MyComponent } from "./MyComponent";
   ```
4. **Include TypeScript declarations** (`types` field in package.json).
5. **Test with the exact peer dependency versions** your users will have.
6. **Document the required setup** — world configuration, initialization order, etc.
