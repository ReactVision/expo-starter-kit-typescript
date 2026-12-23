# Expo Starter Kit for ViroReact

ViroReact AR/VR starter kit for Expo with TypeScript.

## Prerequisites

- ViroReact requires native code and **cannot run in Expo Go**
- You must use development builds or prebuild to run this project

## Quick Start

```shell
yarn install
npx expo prebuild --clean    # generate the native ios/ and android/ dirs
npx expo run:ios             # or: npx expo run:android
```

Five of the six demos run with zero configuration. Only the **Geospatial Anchor** demo needs API keys (see [Configuration](#configuration)). For the optional depth model and troubleshooting, see [Setup](#setup) and [Running](#running) below.

## Project Demos

This starter kit demonstrates multiple AR scenarios to help you understand how ViroReact works.

### Project Structure

The app is built around a multi-scene navigation pattern, with Expo Router on the base:

- **`app/index.tsx`**: Entry point that initializes the `ViroARSceneNavigator` (`ViroXRSceneNavigator` on Meta Quest) with the opening scene
- **`app/settings.tsx`**: Settings screen with the depth occlusion toggle (phones only), backed by `contexts/SettingsContext.tsx`
- **`components/ar-scenes/`**: Contains all AR scene components
  - `OpeningScene.tsx`: Main menu with navigation options
  - `GeospatialAnchorScene.tsx`: Geospatial anchor hosting and resolving demo
  - `AutoPlaneScene.tsx`: Automatic plane detection demo
  - `ManualPlaneScene.tsx`: Manual plane selection demo
  - `NoPlaneScene.tsx`: AR without plane anchoring demo
  - `PhysicsDemo.tsx`: Physics-based bowling game demo
  - `ShadersScene.tsx`: Custom shader modifiers demo

### Scene Navigation

The app uses `ViroARSceneNavigator` to manage scene transitions. Each scene receives a `sceneNavigator` prop that enables:
- **`sceneNavigator.push({ scene })`**: Navigate to a new scene
- **`sceneNavigator.pop()`**: Return to the previous scene

### Scene Breakdown

#### 1. Opening Scene
**Purpose**: Navigation hub for launching each of the AR demo scenes

**Features**:
- Clickable `ViroText` elements stacked vertically for each demo
- Each text navigates to a different demonstration scene
- Uses `onClick` handlers to trigger scene transitions

**Key Viro Components**:
- `ViroARScene`: Container for AR content
- `ViroText`: 3D text elements with click interaction

---

#### 2. Auto Plane Scene
**Purpose**: Demonstrates automatic horizontal plane detection with interactive 3D objects

**Features**:
- Automatically detects horizontal planes (tables, floors) with minimum dimensions of 0.1m x 0.1m
- Displays a robot 3D model (GLB format) when a plane is detected
- Robot can be dragged along a horizontal drag plane; it is not clipped to the detected plane's edges
- Shows "Detecting plane..." message until a plane is found
- Back button to return to opening scene

**Key Viro Components**:
- `ViroARPlane`: Automatically detects and anchors to horizontal planes
  - `minHeight={0.1}` and `minWidth={0.1}`: Minimum plane dimensions
  - `alignment="HorizontalUpward"`: Floors and tables only, not ceilings
  - `onAnchorFound`: Callback when a plane is detected
- `Viro3DObject`: Loads and renders the robot.glb 3D model
  - `type="GLB"`: Specifies GLB/GLTF format
  - `dragType="FixedToPlane"`: Constrains dragging to the plane surface
  - `dragPlane`: Configuration for drag plane properties
    - `planePoint`: Origin of the drag plane
    - `planeNormal`: Normal vector defining plane orientation (`[0, 1, 0]` for horizontal)
    - `maxDistance`: Maximum distance in meters from the camera or controller to the drag point
  - `onDrag`: Callback that fires during drag events, logs position changes
- `ViroAmbientLight`: Provides lighting for 3D models

**Interaction Methods**:
- Plane detection is automatic upon entering the scene
- Touch and drag the robot to move it across the horizontal drag plane

---

#### 3. Manual Plane Scene
**Purpose**: Demonstrates user-controlled plane selection with 3D content placement

**Features**:
- User taps to manually select a plane from detected surfaces
- Displays a dog 3D model (GLB format) on the selected plane
- Shows "Select a plane" instruction until user selects
- Back button to return to opening scene

**Key Viro Components**:
- `ViroARPlaneSelector`: Allows user to manually choose from detected planes
  - `minHeight={0.1}` and `minWidth={0.1}`: Minimum plane dimensions
  - `alignment="HorizontalUpward"`: Offers floors and tables, not walls or ceilings
  - `onPlaneSelected`: Callback when user taps to select a plane
- `Viro3DObject`: Loads and renders the dog.glb 3D model
  - `type="GLB"`: Specifies GLB/GLTF format
- `ViroAmbientLight`: Provides lighting for 3D models

**Interaction Methods**:
- User taps on a detected plane surface to place the dog model
- Provides more control over object placement compared to automatic detection

---

#### 4. No Plane Scene
**Purpose**: Demonstrates AR without plane anchoring, allowing objects to be dragged without selecting a plane

**Features**:
- Places a 3D box in space without requiring plane detection
- Box follows real-world surfaces when dragged on a phone
- No plane detection or anchoring required
- Back button to return to opening scene

**Key Viro Components**:
- `ViroBox`: Simple 3D box primitive for placeholder content
  - `materials`: Custom material with color (lime green)
- `ViroMaterials.createMaterials()`: Defines visual appearance
  - `diffuseColor`: Base color of the material
- Dragging configuration:
  - `dragType="FixedToWorld"`: Drags the object along detected real-world surfaces and feature points, falling back to a fixed distance when no usable one is found
  - `onDrag`: Callback that fires during drag events, logs position changes

**Interaction Methods**:
- Touch and drag the box to move it across real-world surfaces
- No plane detection required - object exists in world coordinates

---

#### 5. Physics Demo (Bowling Game)
**Purpose**: Demonstrates physics simulation with a playable bowling mini-game

**Features**:
- Interactive AR bowling game with realistic physics simulation
- User selects a plane to place the bowling alley
- Draggable bowling ball with physics-based collision detection
- Three bowling pins arranged in a triangle formation
- Reset button to restart the game
- Invisible boundary walls to contain objects within the alley

**Key Viro Components**:
- `ViroARScene`: Container with physics world configuration
  - `physicsWorld={{ gravity: [0, -9.8, 0] }}`: Enables physics simulation with Earth-like gravity
- `ViroARPlaneSelector`: Allows user to select a plane for the bowling alley
  - `minHeight={0.3}` and `minWidth={0.3}`: Minimum plane dimensions
  - `alignment="HorizontalUpward"`: Offers floors and tables, not walls or ceilings
  - `onPlaneSelected`: Callback when user selects a plane
- `ViroNode` (keyed): wraps the dynamic pins and ball so bumping its `key` remounts only those objects for a clean reset, while the plane selector stays mounted and keeps its detected planes
- `ViroBox`: Used for multiple purposes:
  - Bowling alley surface (black, 0.8 opacity)
  - Bowling pins (white, dynamic physics bodies)
  - Invisible boundary walls (left, right, front, back)
- `ViroSphere`: Bowling ball with draggable physics
  - `radius={0.06}`: Size of the bowling ball
  - `dragType="FixedDistance"`: Stable dragging at fixed distance from camera
- Physics Bodies:
  - **Static**: Used for alley surface and walls (don't move)
  - **Dynamic**: Used for ball and pins (affected by gravity and collisions)
  - `mass`: Controls object weight and collision response
  - `restitution`: Bounciness factor (0.3-0.5)
  - `friction`: Surface friction (affects rolling/sliding)
  - `useGravity`: Enables gravity effect on object

**Game Mechanics**:
- Bowling alley dimensions: 0.3m wide × 1.2m long × 0.05m tall
- Ball: 0.06m radius, 3.0 mass, low friction for rolling
- Pins: 0.04m × 0.12m × 0.04m, 0.3 mass each
- Pin positions:
  - Front pin: Z = -0.5
  - Back pins: Z = -0.6 (left and right)
- Invisible walls prevent objects from escaping the alley

**Interaction Methods**:
1. Tap to select a plane where the bowling alley will be placed
2. Drag the blue bowling ball to aim
3. Release to throw - physics handles the collision and pin knockdown
4. Tap "Reset" button to restart the game with fresh pin placement
5. Tap "Back" to return to the opening scene

**Physics Optimizations**:
- The Reset button remounts only the pins and ball via a keyed `ViroNode`, clearing their physics without disturbing the selected plane
- Boundary walls prevent infinite falling (which caused memory crashes)

---

#### 6. Shaders Scene
**Purpose**: Demonstrates custom shader modifiers for advanced material effects

**Features**:
- Multiple spheres showcasing different shader techniques
- Custom GLSL shader modifiers for surface and geometry
- Animated effects: red rim lighting, crystal shell, ocean water, glass
- Real-time uniform updates for time-based animation
- Back button to return to opening scene

**Key Viro Components**:
- `ViroSphere`: Base geometry for shader demonstrations
- `ViroMaterials.createMaterials()`: Defines materials with `shaderModifiers`
- `ViroMaterials.updateShaderUniform()`: Animates shader uniforms (e.g. `time`)
- `ViroNode`: Groups spheres for layout
- `ViroSpotLight`: Dynamic lighting for material effects

**Shader Techniques**:
- **Surface modifiers**: Override `_surface.diffuse_color` for rim lighting, edge effects
- **Geometry modifiers**: Displace `_geometry.position` (reading `_geometry.normal`) for faceted/crystal looks
- **Uniforms**: Pass `time` for animated pulsing and wave effects
- **Blend modes**: Alpha blending for transparent/glass materials

---

#### 7. Geospatial Anchor Scene
**Purpose**: Demonstrates hosting and resolving geospatial anchors at real-world GPS coordinates

**Features**:
- Scene with ViroText buttons: Back, Host, Find Nearby
- Host an anchor at your current location (uses `pose.altitude` and `"street_level"`)
- Find Nearby: discover anchors within 500m via `rvFindNearbyGeospatialAnchors`
- Pose and status shown as ViroText
- 2 second delay before starting geospatial mode (AR session warm-up)
- 25m accuracy threshold for hosting

**Key Components**:
- `GeospatialAnchorScene.tsx`: Scene with host/resolve logic, ViroText buttons, anchor rendering

**Requirements**:
- Physical device (not simulator)
- Location permissions granted
- Internet connection for ReactVision backend
- ReactVision provider configured in app.json (`rvApiKey`, `rvProjectId`)

**References**:
- [ViroReact Geospatial API](https://viro-community.readme.io/docs/geospatial)
- [Geospatial Anchor Guide](https://medium.com/@oliedis/7a543b01360c)

---

### Common Viro Components Used

- **`ViroARScene`**: Root container for all AR content in a scene
- **`ViroText`**: 3D text with styling, positioning, and interaction support
- **`ViroAmbientLight`**: Provides even lighting across the scene for 3D models
- **`Viro3DObject`**: Loads external 3D models (GLB, GLTF, OBJ, etc.)
- **`ViroBox`**: Built-in 3D box primitive geometry
- **`ViroSphere`**: Built-in 3D sphere primitive geometry
- **`ViroARPlane`**: Automatic plane detection and anchoring
- **`ViroARPlaneSelector`**: User-controlled plane selection
- **`ViroMaterials`**: Material system for defining object appearance

### Drag Functionality

This project demonstrates three drag types:

1. **`FixedToPlane`** (Auto Plane Scene)
   - Constrains object movement to a specific plane surface
   - Requires `dragPlane` configuration with plane point, normal, and max distance
   - Perfect for objects that should stay on surfaces (tables, floors)

2. **`FixedToWorld`** (No Plane Scene)
   - Moves the object to the real-world surface or feature point under the finger
   - Falls back to fixed-distance dragging when no usable surface or point is found, and always on Quest
   - Ideal for placing objects on real surfaces without selecting a plane first

3. **`FixedDistance`** (Physics Demo)
   - Keeps object at a fixed distance from the camera/user during drag
   - Most stable for AR interactions with physics
   - Object maintains consistent scale/distance while being repositioned
   - Works well with physics bodies as it doesn't override collision detection when released

All drag types can include an `onDrag` callback to handle position updates during drag events.

### Metro Configuration

The project includes a `metro.config.js` file that registers 3D model extensions with the Metro bundler:
- `.glb`, `.gltf`: 3D model formats

This configuration is essential for using `require()` to load 3D assets.

### Physics System

The Physics Demo scene demonstrates ViroReact's built-in physics engine capabilities:

**Physics World Setup**:
- Configured on `ViroARScene` with `physicsWorld={{ gravity: [0, -9.8, 0] }}`
- Gravity value in m/s² (negative Y direction)
- Affects all objects with `useGravity: true` in their physics body

**Physics Body Types**:
1. **Static** - Fixed objects that don't move (alley surface, walls)
   - Not affected by forces or collisions
   - Other objects can collide with them
   - Zero computational overhead

2. **Dynamic** - Movable objects affected by physics (ball, pins)
   - Responds to gravity, forces, and collisions
   - Has mass, friction, and restitution properties
   - Requires collision shape definition

**Physics Properties**:
- `mass`: Weight of the object (affects collision response)
- `shape`: Collision geometry (`Box`, `Sphere`, etc. with dimensions)
- `restitution`: Bounciness (0 = no bounce, 1 = perfect bounce)
- `friction`: Surface friction (0 = ice, 1 = rubber)
- `useGravity`: Enable/disable gravity for this object

**Collision Detection**:
- Automatic between all physics bodies
- No manual collision callbacks needed for basic interactions
- Objects with physics bodies will naturally interact based on their properties

**Best Practices**:
- Use simple collision shapes (Box, Sphere) for better performance
- Keep mass ratios reasonable (ball 10x heavier than pins works well)
- Add boundary walls to prevent infinite falling
- Reset physics by remounting the dynamic objects (a keyed wrapper node), not the plane selector

## Installation

```shell
yarn install
```

## Configuration

Five of the six demos run with no setup. The **Geospatial Anchor** demo is the only one that needs credentials. For that demo, fill `rvApiKey` and `rvProjectId` in `app.json` before running `prebuild`:

| Key (`app.json`) | Purpose |
| --- | --- |
| `rvApiKey`, `rvProjectId` | ReactVision Geospatial backend, from your [ReactVision account](https://reactvision.xyz/viro-react?source=starterkit-readme) |
| `googleCloudApiKey` | Not needed by this demo, which uses the ReactVision provider. Only used by the ARCore provider (a Google Cloud API key with the ARCore API enabled). The plugin writes it to iOS `GARAPIKey` and Android `com.google.android.ar.API_KEY`. |

Leave the placeholders untouched if you're not using the Geospatial demo; the rest of the app is unaffected. See [Geospatial Anchor Scene](#7-geospatial-anchor-scene) for setup links.

## Setup

Generate native directories (required for ViroReact):

```shell
npx expo prebuild --clean
```

### Download Depth Model (Optional but Recommended)

In order to use depth-based features such as occlusion on iOS devices that do not support LiDAR, you will need to download the CoreML depth model. 

1. Download the depth model from the [ViroReact documentation](https://viro-community.readme.io/docs/installation-instructions#download-depth-model)
2. Extract the `.zip` file
3. Add the model to your iOS project after running `prebuild` (since `prebuild` can clear your native directories)
4. Ensure the model is bundled into your iOS project before building your app

**Note**: This step is optional but recommended if you plan to use depth-based features like occlusion on non-LiDAR iOS devices.

Check for any project issues:

```shell
npx expo-doctor
```

## Running

**Development builds** (recommended):

```shell
npx expo run:ios
npx expo run:android
```

**Development server** (after building):

```shell
npx expo start --dev-client
```

### Meta Quest

The same scenes run on Meta Quest 3 and 3S, over passthrough. A Quest build is its own APK: Quest mode makes the manifest require head tracking, which hides the app from phones on the Play Store. Set `XR_TARGET=quest` when you generate the native project:

```shell
XR_TARGET=quest npx expo prebuild --clean --platform android
XR_TARGET=quest npx expo run:android
```

Run `npx expo prebuild --clean` without it to go back to a phone build.

- Run Space Setup on the headset first. Plane detection reads its room scan.
- The room scan gives every surface at once, so the Auto Plane robot can land on a table or floor that is not in front of you. Look around for it.
- Point and click with the controllers. To go back a scene, click its Back text; the controller's B or Y button leaves the headset view instead. The app's panel then shows an Enter immersive view button, which reopens the headset view at the opening scene.
- The Geospatial demo and the Settings button are hidden. Quest has no geospatial tracking, and the one setting, depth occlusion, is phone-only.
- The No Plane box drags at a fixed distance from the controller, since `FixedToWorld` dragging only follows surfaces on phones.

## Troubleshooting

### iOS Build Error: "no such module 'ExpoModulesCore'"

If building through `npx expo run:ios` presents the following error "no such module 'ExpoModulesCore'", follow these steps:

1. Start your development server:
   ```shell
   npx expo start --dev-client
   ```

2. Open the Xcode workspace for the project within the ios folder:
   ```shell
   open ios/*.xcworkspace
   ```

3. Build and run the application directly within Xcode

This ensures the Metro bundler is running and properly connected to your iOS build.

## Expo Docs

[Expo Docs](https://docs.expo.dev/)

## Need help?

[ViroReact Docs](https://viro-community.readme.io/docs/overview)

[ViroReact Website](https://reactvision.xyz/viro-react?source=starterkit-readme)

<a href="https://discord.gg/H3ksm5NhzT">
   <img src="https://discordapp.com/api/guilds/774471080713781259/widget.png?style=banner2" alt="Discord Banner 2"/>
</a>
