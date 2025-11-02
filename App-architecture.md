I'll create comprehensive documentation for your Watch Companion app. Here's the complete documentation in markdown format:

# Watch Companion App - Complete Documentation

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Class Diagrams](#class-diagrams)
3. [Sequence Diagrams](#sequence-diagrams)
4. [Component Documentation](#component-documentation)
5. [Data Flow](#data-flow)
6. [Extension Patterns](#extension-patterns)
7. [Setup & Configuration](#setup--configuration)
8. [Troubleshooting](#troubleshooting)

## Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                       │
│  ┌─────────────────┐  ┌─────────────────┐                   │
│  │   SwiftUI Views │  │   View Models   │                   │
│  │                 │  │                 │                   │
│  │ • MainWatchView │  │ • ViewComposer  │                   │
│  │ • FeatureViews  │  │ • Observable    │                   │
│  │ • DevicePicker  │  │   Objects       │                   │
│  └─────────────────┘  └─────────────────┘                   │
└─────────────────────────────────────────────────────────────┐
│                    Business Logic Layer                     │
│  ┌─────────────────┐  ┌─────────────────┐                   │
│  │    Managers     │  │    Handlers     │                   │
│  │                 │  │                 │                   │
│  │ • Connection    │  │ • Feature       │                   │
│  │   Manager       │  │   Handlers      │                   │
│  │ • Device        │  │ • HeartRate     │                   │
│  │   Registry      │  │ • ECG, etc.     │                   │
│  └─────────────────┘  └─────────────────┘                   │
└─────────────────────────────────────────────────────────────┐
│                    Factory Layer                            │
│  ┌─────────────────┐  ┌─────────────────┐                   │
│  │   Factories     │  │    Registry     │                   │
│  │                 │  │                 │                   │
│  │ • Device        │  │ • Central       │                   │
│  │   Factories     │  │   Registry      │                   │
│  │ • Feature       │  │ • Dependency    │                   │
│  │   Registry      │  │   Injection     │                   │
│  └─────────────────┘  └─────────────────┘                   │
└─────────────────────────────────────────────────────────────┐
│                    Domain Layer                             │
│  ┌─────────────────┐  ┌─────────────────┐                   │
│  │   Protocols     │  │  Data Models    │                   │
│  │                 │  │                 │                   │
│  │ • WatchDevice   │  │ • Device        │                   │
│  │ • WatchFeature  │  │   Models        │                   │
│  │ • Factories     │  │ • Feature       │                   │
│  │ • Handlers      │  │   Models        │                   │
│  └─────────────────┘  └─────────────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

### Design Patterns Used

| Pattern | Implementation | Purpose |
|---------|----------------|---------|
| **Factory** | `WatchDeviceFactory` | Create devices without knowing concrete types |
| **Registry** | `WatchDeviceRegistry` | Central management of factories and handlers |
| **Observer** | `@Published` + Combine | Reactive UI updates |
| **Strategy** | `WatchFeatureHandler` | Interchangeable feature processing |
| **Protocol-Oriented** | Multiple protocols | Loose coupling and testability |
| **Delegate** | `WatchConnectionDelegate` | Event communication |
| **Type Erasure** | `AnyView` | Handle heterogeneous types |

## Class Diagrams

### Core Protocol Hierarchy

```mermaid
classDiagram
    class WatchDevice {
        <<protocol>>
        +UUID id
        +String model
        +String firmwareVersion
        +String displayName
    }
    
    class WatchFeature {
        <<protocol>>
        +String featureIdentifier*
        +Date timestamp
        +isSupported(WatchDevice) Bool
    }
    
    class WatchDeviceFactory {
        <<protocol>>
        +createDevice(Any) WatchDevice
        +supportedFeatures() [WatchFeature.Type]
    }
    
    class WatchFeatureHandler {
        <<protocol>>
        +handleFeatureUpdate(WatchFeature, WatchDevice)
        +createSwiftUIView(WatchFeature) AnyView
    }
    
    class WatchConnectionDelegate {
        <<protocol>>
        +deviceDidConnect(WatchDevice)
        +deviceDidDisconnect(WatchDevice)
        +deviceDidUpdate(WatchDevice, WatchFeature)
    }
```

### Manager and Registry Classes

```mermaid
classDiagram
    class WatchDeviceRegistry {
        -Map~String, WatchDeviceFactory~ deviceFactories
        -Map~String, Any~ featureHandlers
        +shared: WatchDeviceRegistry
        +registerDeviceFactory(WatchDeviceFactory, String)
        +registerFeatureHandler(WatchFeatureHandler, String)
        +createDevice(String, Any) WatchDevice?
        +getFeatureHandler(String) Any?
        +getSupportedFeatures(String) [WatchFeature.Type]
    }
    
    class WatchConnectionManager {
        -[WatchDevice] connectedDevices
        -WatchDevice? currentDevice
        -WatchConnectionDelegate? delegate
        +shared: WatchConnectionManager
        +connectToDevice(Any)
        +switchToDevice(WatchDevice)
        +simulateFeatureUpdate(WatchFeature)
        +simulateHeartRate()
        +simulateECG()
        +simulateBloodOxygen()
        +simulateSteps()
    }
    
    WatchDeviceRegistry --> WatchDeviceFactory
    WatchConnectionManager --> WatchDevice
    WatchConnectionManager --> WatchConnectionDelegate
```

### Device and Feature Model Hierarchy

```mermaid
classDiagram
    class BaseWatchDevice {
        +UUID id
        +String model
        +String firmwareVersion
        +String displayName
    }
    
    class FitnessWatch {
        +Int maxHeartRate
    }
    
    class SmartWatchPro {
        +Bool hasECG
        +Bool hasBloodOxygen
    }
    
    class FutureWatchModel {
        +Bool hasNewFeature
    }
    
    class HeartRateMonitoring {
        +Int currentBPM
        +Date timestamp
        +isSupported(WatchDevice) Bool
    }
    
    class ECGMonitoring {
        +Data reading
        +String rhythmType
        +Date timestamp
        +isSupported(WatchDevice) Bool
    }
    
    class BloodOxygenMonitoring {
        +Double spo2Level
        +Date timestamp
        +isSupported(WatchDevice) Bool
    }
    
    BaseWatchDevice ..|> WatchDevice
    FitnessWatch --|> BaseWatchDevice
    SmartWatchPro --|> BaseWatchDevice
    FutureWatchModel --|> BaseWatchDevice
    
    HeartRateMonitoring ..|> WatchFeature
    ECGMonitoring ..|> WatchFeature
    BloodOxygenMonitoring ..|> WatchFeature
```

### Factory Implementations

```mermaid
classDiagram
    class FitnessWatchFactory {
        +createDevice(Any) WatchDevice
        +supportedFeatures() [WatchFeature.Type]
    }
    
    class SmartWatchProFactory {
        +createDevice(Any) WatchDevice
        +supportedFeatures() [WatchFeature.Type]
    }
    
    class FutureWatchFactory {
        +createDevice(Any) WatchDevice
        +supportedFeatures() [WatchFeature.Type]
    }
    
    FitnessWatchFactory ..|> WatchDeviceFactory
    SmartWatchProFactory ..|> WatchDeviceFactory
    FutureWatchFactory ..|> WatchDeviceFactory
    
    FitnessWatchFactory --> FitnessWatch
    SmartWatchProFactory --> SmartWatchPro
    FutureWatchFactory --> FutureWatchModel
```

### Feature Handler Implementations

```mermaid
classDiagram
    class HeartRateFeatureHandler {
        +handleFeatureUpdate(HeartRateMonitoring, WatchDevice)
        +createSwiftUIView(HeartRateMonitoring) AnyView
    }
    
    class ECGFeatureHandler {
        +handleFeatureUpdate(ECGMonitoring, WatchDevice)
        +createSwiftUIView(ECGMonitoring) AnyView
    }
    
    class BloodOxygenFeatureHandler {
        +handleFeatureUpdate(BloodOxygenMonitoring, WatchDevice)
        +createSwiftUIView(BloodOxygenMonitoring) AnyView
    }
    
    HeartRateFeatureHandler ..|> WatchFeatureHandler
    ECGFeatureHandler ..|> WatchFeatureHandler
    BloodOxygenFeatureHandler ..|> WatchFeatureHandler
    
    HeartRateFeatureHandler --> HeartRateMonitoring
    ECGFeatureHandler --> ECGMonitoring
    BloodOxygenFeatureHandler --> BloodOxygenMonitoring
```

### SwiftUI Architecture

```mermaid
classDiagram
    class SwiftUIWatchViewComposer {
        -[FeaturePlaceholder] featurePlaceholders
        +@Published featurePlaceholders
        +updateFeaturePlaceholders(WatchDevice?)
    }
    
    class WatchFeatureObservable {
        +@Published heartRate: HeartRateMonitoring?
        +@Published ecg: ECGMonitoring?
        +@Published bloodOxygen: BloodOxygenMonitoring?
        +@Published steps: StepCounting?
    }
    
    class MainWatchView {
        -@EnvironmentObject viewComposer
        -@EnvironmentObject connectionManager
        -@EnvironmentObject featureObserver
        +body: some View
    }
    
    class FeaturePlaceholder {
        +UUID id
        +AnyView view
        +String featureIdentifier
    }
    
    SwiftUIWatchViewComposer --> FeaturePlaceholder
    MainWatchView --> SwiftUIWatchViewComposer
    MainWatchView --> WatchFeatureObservable
```

## Sequence Diagrams

### 1. App Initialization Sequence

```mermaid
sequenceDiagram
    participant App as WatchCompanionApp
    participant Config as AppConfigurator
    participant Registry as WatchDeviceRegistry
    participant Factory as DeviceFactories
    participant Handler as FeatureHandlers
    
    App->>Config: setupWatchApp()
    Config->>Registry: registerDeviceFactories()
    Registry->>Factory: register(FitnessWatchFactory, "FitnessX")
    Registry->>Factory: register(SmartWatchProFactory, "SmartPro")
    Registry->>Factory: register(FutureWatchFactory, "FutureX")
    Config->>Registry: registerFeatureHandlers()
    Registry->>Handler: register(HeartRateFeatureHandler)
    Registry->>Handler: register(ECGFeatureHandler)
    Registry->>Handler: register(BloodOxygenFeatureHandler)
    Note over App,Handler: ✅ App ready for device connections
```

### 2. Device Connection Sequence

```mermaid
sequenceDiagram
    participant User
    participant View as MainWatchView
    participant Manager as WatchConnectionManager
    participant Registry as WatchDeviceRegistry
    participant Factory as DeviceFactory
    participant Device as WatchDevice
    participant Composer as SwiftUIWatchViewComposer
    
    User->>View: Tap "Connect Device"
    View->>Manager: connectToDevice(connectionData)
    Manager->>Manager: extractModel(connectionData)
    Manager->>Registry: createDevice(model, connectionData)
    Registry->>Factory: createDevice(connectionData)
    Factory->>Device: Instantiate specific device
    Device-->>Factory: WatchDevice instance
    Factory-->>Registry: WatchDevice
    Registry-->>Manager: WatchDevice
    Manager->>Manager: Add to connectedDevices
    Manager->>Manager: Set as currentDevice
    Manager->>Composer: @Published currentDevice updated
    Composer->>Composer: updateFeaturePlaceholders(device)
    Composer->>View: UI updates with feature placeholders
```

### 3. Feature Update Sequence

```mermaid
sequenceDiagram
    participant User
    participant View as MainWatchView
    participant Manager as WatchConnectionManager
    participant Delegate as AppConnectionDelegate
    participant Registry as WatchDeviceRegistry
    participant Handler as FeatureHandler
    participant Observable as WatchFeatureObservable
    participant FeatureView as FeatureView
    
    User->>View: Tap "Simulate Heart Rate"
    View->>Manager: simulateHeartRate()
    Manager->>Manager: Create HeartRateMonitoring feature
    Manager->>Delegate: device(device, didUpdate: feature)
    Delegate->>Registry: getFeatureHandler("heart_rate_monitoring")
    Registry-->>Delegate: HeartRateFeatureHandler
    Delegate->>Handler: handleFeatureUpdate(feature, device)
    Handler->>NotificationCenter: post(.heartRateDidUpdate)
    Observable->>Observable: Notification received
    Observable->>View: @Published heartRate updated
    View->>FeatureView: HeartRateView re-renders with new data
```

### 4. Device Switching Sequence

```mermaid
sequenceDiagram
    participant User
    participant View as MainWatchView
    participant Picker as DevicePickerView
    participant Manager as WatchConnectionManager
    participant Composer as SwiftUIWatchViewComposer
    participant Registry as WatchDeviceRegistry
    
    User->>View: Tap device list button
    View->>Picker: Show DevicePickerView
    User->>Picker: Select different device
    Picker->>Manager: switchToDevice(selectedDevice)
    Manager->>Manager: Update currentDevice
    Manager->>Composer: @Published currentDevice updated
    Composer->>Composer: updateFeaturePlaceholders(newDevice)
    Composer->>Registry: getSupportedFeatures(device.model)
    Registry-->>Composer: [Feature.Type]
    Composer->>View: Update feature placeholders
    View->>View: Re-render with new device features
```

### 5. Adding New Watch Model Sequence

```mermaid
sequenceDiagram
    participant Developer
    participant Registry as WatchDeviceRegistry
    participant NewFactory as NewWatchFactory
    participant NewDevice as NewWatchDevice
    participant App as Existing App
    
    Developer->>NewFactory: Create NewWatchFactory
    Note over NewFactory: Implements WatchDeviceFactory
    Developer->>NewDevice: Create NewWatchDevice
    Note over NewDevice: Extends BaseWatchDevice
    Developer->>Registry: registerDeviceFactory(NewWatchFactory, "NewModel")
    Note over App: Existing app automatically supports new model
    App->>Registry: createDevice("NewModel", data)
    Registry->>NewFactory: createDevice(data)
    NewFactory->>NewDevice: Instantiate NewWatchDevice
    NewDevice-->>App: Ready to use in existing UI
```

## Component Documentation

### Core Protocols

#### WatchDevice Protocol
```swift
protocol WatchDevice: Identifiable {
    var id: UUID { get }
    var model: String { get }
    var firmwareVersion: String { get }
    var displayName: String { get }
}
```
**Purpose**: Defines the contract for all watch device implementations.

#### WatchFeature Protocol
```swift
protocol WatchFeature {
    static var featureIdentifier: String { get }
    var timestamp: Date { get }
    func isSupported(by device: WatchDevice) -> Bool
}
```
**Purpose**: Defines the contract for all health feature data models.

### Manager Classes

#### WatchDeviceRegistry
**Responsibilities**:
- Central registry for device factories and feature handlers
- Dependency injection container
- Factory method pattern implementation

**Key Methods**:
- `registerDeviceFactory(_:for:)` - Register factory for specific model
- `registerFeatureHandler(_:for:)` - Register handler for specific feature
- `createDevice(for:connectionData:)` - Create device instance
- `getFeatureHandler(for:)` - Retrieve feature handler

#### WatchConnectionManager
**Responsibilities**:
- Manage connected watch devices
- Handle device switching
- Coordinate feature updates
- Demo simulation capabilities

**Key Properties**:
- `@Published connectedDevices` - Observable list of devices
- `@Published currentDevice` - Observable current device

### Factory Implementations

#### Device Factories
Each factory implements:
- `createDevice(connectionData:)` - Creates specific device type
- `supportedFeatures()` - Returns array of supported feature types

**Available Factories**:
- `FitnessWatchFactory` - Basic health features
- `SmartWatchProFactory` - Advanced health features
- `FutureWatchFactory` - Future features

### Feature Handlers

#### Handler Responsibilities:
- Process feature-specific data updates
- Create SwiftUI views for features
- Handle business logic for specific features

**Available Handlers**:
- `HeartRateFeatureHandler` - Heart rate monitoring
- `ECGFeatureHandler` - ECG data processing
- `BloodOxygenFeatureHandler` - Blood oxygen monitoring

### SwiftUI Architecture

#### MainWatchView
**Structure**:
```swift
MainWatchView
├── Device Header
├── Health Features Section (Scrollable)
│   ├── Real-time Feature Views
│   └── Feature Placeholders
├── Device Status Section
└── Quick Actions Section
```

#### View Models
- `SwiftUIWatchViewComposer` - Manages feature placeholders and UI state
- `WatchFeatureObservable` - Observable object for feature data

## Data Flow

### 1. User Interaction Flow
```
User Action → SwiftUI View → View Model → Manager → Handler → Domain Model → UI Update
```

### 2. Feature Data Flow
```
Watch Device → Connection Manager → Delegate → Feature Handler → 
Notification Center → Observable Object → SwiftUI View
```

### 3. Device Management Flow
```
Device Connection → Factory Creation → Registry Registration → 
UI Update → Feature Availability
```

## Extension Patterns

### Adding New Watch Model
1. Create device class extending `BaseWatchDevice`
2. Create factory implementing `WatchDeviceFactory`
3. Register factory in `AppConfigurator`
4. No changes needed in UI or existing code

### Adding New Feature
1. Create feature struct implementing `WatchFeature`
2. Create handler implementing `WatchFeatureHandler`
3. Register handler in `AppConfigurator`
4. Create SwiftUI view for the feature
5. Update device factories to include the feature

### Example: Adding Temperature Monitoring
```swift
// 1. Create feature model
struct TemperatureMonitoring: WatchFeature {
    static let featureIdentifier = "temperature_monitoring"
    let celsius: Double
    let timestamp: Date
    
    func isSupported(by device: WatchDevice) -> Bool {
        return device.model.contains("Pro") || device.model.contains("Future")
    }
}

// 2. Create feature handler
class TemperatureFeatureHandler: WatchFeatureHandler {
    typealias FeatureType = TemperatureMonitoring
    
    func handleFeatureUpdate(_ feature: TemperatureMonitoring, for device: WatchDevice) {
        // Handle temperature data
        NotificationCenter.default.post(
            name: Notification.Name("temperatureDidUpdate"),
            object: nil,
            userInfo: ["feature": feature]
        )
    }
    
    func createSwiftUIView(for feature: TemperatureMonitoring) -> AnyView {
        return AnyView(TemperatureView(feature: feature))
    }
}

// 3. Create SwiftUI view
struct TemperatureView: View {
    let feature: TemperatureMonitoring
    
    var body: some View {
        // Temperature display implementation
    }
}

// 4. Register in AppConfigurator
private static func registerFeatureHandlers() {
    let registry = WatchDeviceRegistry.shared
    registry.registerFeatureHandler(TemperatureFeatureHandler(), for: "temperature_monitoring")
}

// 5. Update device factories to include temperature support
class SmartWatchProFactory: WatchDeviceFactory {
    func supportedFeatures() -> [any WatchFeature.Type] {
        return [HeartRateMonitoring.self, ECGMonitoring.self, 
                BloodOxygenMonitoring.self, TemperatureMonitoring.self]
    }
}
```

## Setup & Configuration

### App Configuration
```swift
class AppConfigurator {
    static func setupWatchApp() {
        registerDeviceFactories()
        registerFeatureHandlers()
    }
}
```

### File Structure
```
WatchCompanion/
├── App/
│   ├── WatchCompanionApp.swift
│   └── AppDelegate.swift
├── Core/
│   ├── Protocols/
│   │   └── WatchProtocols.swift
│   ├── Models/
│   │   ├── DeviceModels.swift
│   │   └── FeatureModels.swift
│   ├── Managers/
│   │   ├── WatchDeviceRegistry.swift
│   │   └── WatchConnectionManager.swift
│   └── Factories/
│       └── DeviceFactories.swift
├── Features/
│   ├── HeartRate/
│   │   └── HeartRateFeatureHandler.swift
│   ├── ECG/
│   │   └── ECGFeatureHandler.swift
│   └── BloodOxygen/
│       └── BloodOxygenFeatureHandler.swift
├── UI/
│   ├── Views/
│   │   ├── MainWatchView.swift
│   │   ├── DevicePickerView.swift
│   │   ├── FeatureSimulatorView.swift
│   │   └── StepCountView.swift
│   └── ViewModels/
│       ├── SwiftUIWatchViewComposer.swift
│       └── WatchFeatureObservable.swift
└── Utilities/
    ├── AppConfigurator.swift
    └── Extensions/
        └── NotificationNames.swift
```

## Troubleshooting

### Common Issues

1. **Feature updates not showing**
   - Check NotificationCenter observers are set up
   - Verify feature handlers are registered
   - Ensure @Published properties are updating

2. **Device not connecting**
   - Verify device factory is registered
   - Check connection data format
   - Ensure delegate is set

3. **UI not updating**
   - Check @EnvironmentObject injection
   - Verify @Published properties
   - Ensure main thread updates

### Debugging Tips

1. **Enable logging** in AppConfigurator and handlers
2. **Check console** for registration messages
3. **Verify notification names** match between posting and observing
4. **Test feature simulation** to isolate issues

### Performance Considerations

1. Use `LazyVStack` and `LazyVGrid` for large feature sets
2. Implement proper memory management in observers
3. Use `[weak self]` in Combine subscribers
4. Consider background processing for heavy feature calculations

This documentation provides a comprehensive overview of the Watch Companion app architecture, making it easy to understand, extend, and maintain the codebase.