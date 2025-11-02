Great question! This is a common scenario in real-world applications. Let me show you how to handle device-specific feature implementations using our architecture.

## 🏗️ Architectural Solution

### 1. **Enhanced Protocol Design**

#### `WatchCompanion/Core/Protocols/WatchProtocols.swift`
```swift
import SwiftUI

// MARK: - Enhanced Protocols for Device-Specific Features
protocol WatchDevice: Identifiable {
    var id: UUID { get }
    var model: String { get }
    var firmwareVersion: String { get }
    var displayName: String { get }
}

protocol WatchFeature {
    static var featureIdentifier: String { get }
    var timestamp: Date { get }
    func isSupported(by device: WatchDevice) -> Bool
}

// NEW: Device-specific feature customization protocol
protocol DeviceSpecificFeature {
    associatedtype Device: WatchDevice
    func processForDevice(_ device: Device) -> AnyView
    func validateForDevice(_ device: Device) -> Bool
    func getDeviceSpecificConfiguration(_ device: Device) -> [String: Any]
}

// ENHANCED: Feature Handler with device-specific support
protocol WatchFeatureHandler {
    associatedtype FeatureType: WatchFeature
    func handleFeatureUpdate(_ feature: FeatureType, for device: WatchDevice)
    func createSwiftUIView(for feature: FeatureType, device: WatchDevice) -> AnyView
    func getDeviceSpecificLogic(for device: WatchDevice) -> Any?
}

// NEW: Device-specific step counting protocol
protocol StepCountingFeature: WatchFeature {
    var stepCount: Int { get }
    var caloriesBurned: Double { get }
    var distanceInMeters: Double { get }
    var activityLevel: ActivityLevel { get }
}

enum ActivityLevel: String, CaseIterable {
    case sedentary = "Sedentary"
    case light = "Light Activity"
    case moderate = "Moderate Activity"
    case active = "Active"
    case veryActive = "Very Active"
}
```

### 2. **Device-Specific Feature Models**

#### `WatchCompanion/Core/Models/FeatureModels.swift`
```swift
import Foundation

// MARK: - Base Step Counting Feature
struct BaseStepCounting: StepCountingFeature {
    static let featureIdentifier: String = "step_counting"
    let stepCount: Int
    let caloriesBurned: Double
    let distanceInMeters: Double
    let activityLevel: ActivityLevel
    let timestamp: Date
    
    init(stepCount: Int, caloriesBurned: Double, distanceInMeters: Double, 
         activityLevel: ActivityLevel, timestamp: Date = Date()) {
        self.stepCount = stepCount
        self.caloriesBurned = caloriesBurned
        self.distanceInMeters = distanceInMeters
        self.activityLevel = activityLevel
        self.timestamp = timestamp
    }
    
    func isSupported(by device: WatchDevice) -> Bool {
        return true // All devices support basic step counting
    }
}

// MARK: - Device-Specific Step Counting Implementations

// Fitness Watch: Basic step counting with simple algorithm
struct FitnessWatchStepCounting: StepCountingFeature, DeviceSpecificFeature {
    static let featureIdentifier: String = "step_counting"
    let stepCount: Int
    let caloriesBurned: Double
    let distanceInMeters: Double
    let activityLevel: ActivityLevel
    let timestamp: Date
    let heartRateZones: [String: Int]? // Fitness watch specific
    let workoutType: String? // Fitness watch specific
    
    init(stepCount: Int, heartRate: Int? = nil, workoutType: String? = nil, timestamp: Date = Date()) {
        self.stepCount = stepCount
        
        // Fitness Watch specific logic: Basic calculations
        self.distanceInMeters = Double(stepCount) * 0.762 // Simple stride length
        self.caloriesBurned = Double(stepCount) * 0.04 // Basic calorie estimation
        
        // Fitness Watch specific: Determine activity level
        if stepCount > 10000 {
            self.activityLevel = .active
        } else if stepCount > 5000 {
            self.activityLevel = .moderate
        } else {
            self.activityLevel = .light
        }
        
        self.timestamp = timestamp
        self.heartRateZones = heartRate != nil ? ["current": heartRate!] : nil
        self.workoutType = workoutType
    }
    
    func isSupported(by device: WatchDevice) -> Bool {
        return device is FitnessWatch
    }
    
    // Device-specific processing
    func processForDevice(_ device: FitnessWatch) -> AnyView {
        return AnyView(FitnessWatchStepView(feature: self, device: device))
    }
    
    func validateForDevice(_ device: FitnessWatch) -> Bool {
        return stepCount >= 0 && stepCount <= 50000 // Fitness watch limits
    }
    
    func getDeviceSpecificConfiguration(_ device: FitnessWatch) -> [String: Any] {
        return [
            "max_steps_per_day": 50000,
            "stride_length": 0.762,
            "calorie_factor": 0.04,
            "supports_heart_rate_zones": true,
            "workout_types": ["walking", "running", "cycling"]
        ]
    }
}

// Smart Watch Pro: Advanced step counting with multiple sensors
struct SmartWatchProStepCounting: StepCountingFeature, DeviceSpecificFeature {
    static let featureIdentifier: String = "step_counting"
    let stepCount: Int
    let caloriesBurned: Double
    let distanceInMeters: Double
    let activityLevel: ActivityLevel
    let timestamp: Date
    let elevationGain: Double // Smart Watch Pro specific
    let floorsClimbed: Int // Smart Watch Pro specific
    let pace: Double? // Smart Watch Pro specific (minutes per km)
    let gpsData: [String: Double]? // Smart Watch Pro specific
    
    init(stepCount: Int, elevationGain: Double = 0, floorsClimbed: Int = 0, 
         pace: Double? = nil, gpsData: [String: Double]? = nil, timestamp: Date = Date()) {
        self.stepCount = stepCount
        self.elevationGain = elevationGain
        self.floorsClimbed = floorsClimbed
        self.pace = pace
        self.gpsData = gpsData
        
        // Smart Watch Pro specific logic: Advanced calculations
        let adjustedSteps = Double(stepCount) * (1.0 + (elevationGain / 1000.0))
        self.distanceInMeters = adjustedSteps * 0.75 // Adjusted stride length
        
        // Smart Watch Pro specific: Advanced calorie calculation
        let baseCalories = Double(stepCount) * 0.045
        let elevationBonus = elevationGain * 0.1
        self.caloriesBurned = baseCalories + elevationBonus
        
        // Smart Watch Pro specific: Sophisticated activity level
        if stepCount > 15000 || elevationGain > 100 {
            self.activityLevel = .veryActive
        } else if stepCount > 8000 {
            self.activityLevel = .active
        } else if stepCount > 3000 {
            self.activityLevel = .moderate
        } else {
            self.activityLevel = .light
        }
        
        self.timestamp = timestamp
    }
    
    func isSupported(by device: WatchDevice) -> Bool {
        return device is SmartWatchPro
    }
    
    // Device-specific processing
    func processForDevice(_ device: SmartWatchPro) -> AnyView {
        return AnyView(SmartWatchProStepView(feature: self, device: device))
    }
    
    func validateForDevice(_ device: SmartWatchPro) -> Bool {
        return stepCount >= 0 && stepCount <= 100000 // Smart Watch Pro higher limits
    }
    
    func getDeviceSpecificConfiguration(_ device: SmartWatchPro) -> [String: Any] {
        return [
            "max_steps_per_day": 100000,
            "stride_length": 0.75,
            "calorie_factor": 0.045,
            "supports_elevation": true,
            "supports_gps": true,
            "supports_pace": true,
            "elevation_bonus_factor": 0.1
        ]
    }
}
```

### 3. **Enhanced Feature Handler with Device-Specific Logic**

#### `WatchCompanion/Features/StepCounting/StepCountingFeatureHandler.swift`
```swift
import SwiftUI

class StepCountingFeatureHandler: WatchFeatureHandler {
    typealias FeatureType = StepCountingFeature
    
    private var deviceSpecificProcessors: [String: Any] = [:]
    
    init() {
        registerDeviceSpecificProcessors()
    }
    
    private func registerDeviceSpecificProcessors() {
        // Register device-specific processors
        deviceSpecificProcessors["FitnessWatch"] = FitnessWatchStepProcessor()
        deviceSpecificProcessors["SmartWatchPro"] = SmartWatchProStepProcessor()
    }
    
    func handleFeatureUpdate(_ feature: StepCountingFeature, for device: WatchDevice) {
        print("Step counting update from \(device.displayName): \(feature.stepCount) steps")
        
        // Device-specific processing
        if let processor = getDeviceSpecificProcessor(for: device) {
            processor.process(feature: feature, device: device)
        }
        
        // Enhanced notification with device-specific data
        var userInfo: [String: Any] = [
            "device": device,
            "feature": feature,
            "device_model": device.model
        ]
        
        // Add device-specific metadata
        if let fitnessFeature = feature as? FitnessWatchStepCounting {
            userInfo["heart_rate_zones"] = fitnessFeature.heartRateZones
            userInfo["workout_type"] = fitnessFeature.workoutType
        } else if let proFeature = feature as? SmartWatchProStepCounting {
            userInfo["elevation_gain"] = proFeature.elevationGain
            userInfo["floors_climbed"] = proFeature.floorsClimbed
            userInfo["pace"] = proFeature.pace
        }
        
        NotificationCenter.default.post(
            name: .stepCountDidUpdate,
            object: nil,
            userInfo: userInfo
        )
    }
    
    func createSwiftUIView(for feature: StepCountingFeature, device: WatchDevice) -> AnyView {
        // Device-specific view creation
        switch device {
        case is FitnessWatch:
            if let fitnessFeature = feature as? FitnessWatchStepCounting {
                return AnyView(FitnessWatchStepView(feature: fitnessFeature, device: device as! FitnessWatch))
            }
        case is SmartWatchPro:
            if let proFeature = feature as? SmartWatchProStepCounting {
                return AnyView(SmartWatchProStepView(feature: proFeature, device: device as! SmartWatchPro))
            }
        default:
            break
        }
        
        // Fallback to generic view
        return AnyView(GenericStepView(feature: feature, device: device))
    }
    
    func getDeviceSpecificLogic(for device: WatchDevice) -> Any? {
        return deviceSpecificProcessors[device.model]
    }
    
    private func getDeviceSpecificProcessor(for device: WatchDevice) -> StepProcessor? {
        return deviceSpecificProcessors[device.model] as? StepProcessor
    }
}

// MARK: - Device-Specific Processors
protocol StepProcessor {
    func process(feature: StepCountingFeature, device: WatchDevice)
    func validate(feature: StepCountingFeature, device: WatchDevice) -> Bool
    func getCalculations(feature: StepCountingFeature, device: WatchDevice) -> [String: Any]
}

class FitnessWatchStepProcessor: StepProcessor {
    func process(feature: StepCountingFeature, device: WatchDevice) {
        print("FitnessWatch: Processing steps with basic algorithm")
        // Basic step validation and processing
        if feature.stepCount > 50000 {
            print("⚠️ FitnessWatch: Step count exceeds device limits")
        }
    }
    
    func validate(feature: StepCountingFeature, device: WatchDevice) -> Bool {
        return feature.stepCount >= 0 && feature.stepCount <= 50000
    }
    
    func getCalculations(feature: StepCountingFeature, device: WatchDevice) -> [String: Any] {
        return [
            "estimated_active_minutes": Double(feature.stepCount) / 100.0,
            "simple_calories": Double(feature.stepCount) * 0.04,
            "basic_distance_km": Double(feature.stepCount) * 0.000762
        ]
    }
}

class SmartWatchProStepProcessor: StepProcessor {
    func process(feature: StepCountingFeature, device: WatchDevice) {
        print("SmartWatchPro: Processing steps with advanced multi-sensor algorithm")
        // Advanced processing with GPS, elevation, etc.
        if let proFeature = feature as? SmartWatchProStepCounting {
            print("📊 SmartWatchPro: Elevation gain: \(proFeature.elevationGain)m")
            print("📊 SmartWatchPro: Floors climbed: \(proFeature.floorsClimbed)")
        }
    }
    
    func validate(feature: StepCountingFeature, device: WatchDevice) -> Bool {
        return feature.stepCount >= 0 && feature.stepCount <= 100000
    }
    
    func getCalculations(feature: StepCountingFeature, device: WatchDevice) -> [String: Any] {
        var calculations: [String: Any] = [
            "estimated_active_minutes": Double(feature.stepCount) / 120.0,
            "advanced_calories": feature.caloriesBurned,
            "precise_distance_km": feature.distanceInMeters / 1000.0
        ]
        
        if let proFeature = feature as? SmartWatchProStepCounting {
            calculations["elevation_adjusted_steps"] = Double(proFeature.stepCount) * (1.0 + (proFeature.elevationGain / 1000.0))
            calculations["metabolic_equivalent"] = proFeature.caloriesBurned / (Double(proFeature.stepCount) * 0.0001)
        }
        
        return calculations
    }
}
```

### 4. **Device-Specific UI Views**

#### `WatchCompanion/Features/StepCounting/StepCountingViews.swift`
```swift
import SwiftUI

// MARK: - Generic Step View (Fallback)
struct GenericStepView: View {
    let feature: StepCountingFeature
    let device: WatchDevice
    
    var body: some View {
        VStack(spacing: 8) {
            Image(systemName: "figure.walk")
                .foregroundColor(.purple)
                .font(.title2)
            
            Text("\(feature.stepCount)")
                .font(.system(size: 24, weight: .bold))
                .foregroundColor(.purple)
            
            Text("Steps")
                .font(.caption)
                .foregroundColor(.secondary)
            
            Text(String(format: "%.1f km", feature.distanceInMeters / 1000.0))
                .font(.caption2)
                .foregroundColor(.secondary)
        }
        .frame(maxWidth: .infinity, minHeight: 120)
        .padding()
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(color: .gray.opacity(0.2), radius: 4)
    }
}

// MARK: - Fitness Watch Specific Step View
struct FitnessWatchStepView: View {
    let feature: FitnessWatchStepCounting
    let device: FitnessWatch
    
    var body: some View {
        VStack(spacing: 8) {
            HStack {
                Image(systemName: "figure.walk")
                    .foregroundColor(.orange)
                    .font(.title2)
                
                Spacer()
                
                // Fitness Watch specific: Workout type indicator
                if let workoutType = feature.workoutType {
                    Image(systemName: getWorkoutIcon(workoutType))
                        .foregroundColor(.blue)
                        .font(.caption)
                }
            }
            
            Text("\(feature.stepCount)")
                .font(.system(size: 24, weight: .bold))
                .foregroundColor(.orange)
            
            Text("Steps")
                .font(.caption)
                .foregroundColor(.secondary)
            
            // Fitness Watch specific: Simple metrics
            VStack(spacing: 4) {
                Text("\(String(format: "%.1f", feature.distanceInMeters / 1000.0)) km")
                    .font(.caption2)
                
                Text("\(String(format: "%.0f", feature.caloriesBurned)) cal")
                    .font(.caption2)
                    .foregroundColor(.red)
            }
            .foregroundColor(.secondary)
            
            // Fitness Watch specific: Heart rate zones if available
            if let heartRate = feature.heartRateZones?["current"] {
                Text("❤️ \(heartRate) BPM")
                    .font(.caption2)
                    .foregroundColor(.red)
            }
        }
        .frame(maxWidth: .infinity, minHeight: 140)
        .padding()
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(color: .gray.opacity(0.2), radius: 4)
        .overlay(
            RoundedRectangle(cornerRadius: 12)
                .stroke(Color.orange.opacity(0.3), lineWidth: 2)
        )
    }
    
    private func getWorkoutIcon(_ workoutType: String) -> String {
        switch workoutType.lowercased() {
        case "running": return "figure.run"
        case "cycling": return "figure.outdoor.cycle"
        case "walking": return "figure.walk"
        default: return "figure.walk"
        }
    }
}

// MARK: - Smart Watch Pro Specific Step View
struct SmartWatchProStepView: View {
    let feature: SmartWatchProStepCounting
    let device: SmartWatchPro
    
    var body: some View {
        VStack(spacing: 8) {
            HStack {
                Image(systemName: "figure.walk")
                    .foregroundColor(.green)
                    .font(.title2)
                
                Spacer()
                
                // Smart Watch Pro specific: Multiple metrics header
                HStack(spacing: 12) {
                    if feature.elevationGain > 0 {
                        Image(systemName: "mountain.2")
                            .foregroundColor(.blue)
                            .font(.caption)
                    }
                    
                    if feature.floorsClimbed > 0 {
                        Image(systemName: "stairs")
                            .foregroundColor(.orange)
                            .font(.caption)
                    }
                    
                    if feature.pace != nil {
                        Image(systemName: "speedometer")
                            .foregroundColor(.purple)
                            .font(.caption)
                    }
                }
            }
            
            Text("\(feature.stepCount)")
                .font(.system(size: 24, weight: .bold))
                .foregroundColor(.green)
            
            Text("Steps")
                .font(.caption)
                .foregroundColor(.secondary)
            
            // Smart Watch Pro specific: Advanced metrics grid
            LazyVGrid(columns: [GridItem(.flexible()), GridItem(.flexible())], spacing: 6) {
                MetricView(title: "Distance", value: "\(String(format: "%.2f", feature.distanceInMeters / 1000.0)) km")
                MetricView(title: "Calories", value: "\(String(format: "%.0f", feature.caloriesBurned))")
                
                if feature.elevationGain > 0 {
                    MetricView(title: "Elevation", value: "\(String(format: "%.0f", feature.elevationGain)) m")
                }
                
                if feature.floorsClimbed > 0 {
                    MetricView(title: "Floors", value: "\(feature.floorsClimbed)")
                }
                
                if let pace = feature.pace {
                    MetricView(title: "Pace", value: "\(String(format: "%.1f", pace)) min/km")
                }
            }
        }
        .frame(maxWidth: .infinity, minHeight: 160)
        .padding()
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(color: .gray.opacity(0.2), radius: 4)
        .overlay(
            RoundedRectangle(cornerRadius: 12)
                .stroke(Color.green.opacity(0.3), lineWidth: 2)
        )
    }
}

struct MetricView: View {
    let title: String
    let value: String
    
    var body: some View {
        VStack(spacing: 2) {
            Text(value)
                .font(.system(size: 12, weight: .semibold))
                .foregroundColor(.primary)
            Text(title)
                .font(.system(size: 10))
                .foregroundColor(.secondary)
        }
    }
}
```

### 5. **Enhanced Device Factories**

#### `WatchCompanion/Core/Factories/DeviceFactories.swift`
```swift
import Foundation

class FitnessWatchFactory: WatchDeviceFactory {
    func createDevice(connectionData: Any) -> WatchDevice {
        let model = (connectionData as? [String: Any])?["model"] as? String ?? "FitnessX"
        let firmware = (connectionData as? [String: Any])?["firmware"] as? String ?? "1.0"
        return FitnessWatch(model: model, firmwareVersion: firmware)
    }
    
    func supportedFeatures() -> [any WatchFeature.Type] {
        return [
            HeartRateMonitoring.self, 
            FitnessWatchStepCounting.self, // Device-specific step counting
            StepCounting.self // Fallback generic
        ]
    }
    
    // NEW: Device-specific feature creation
    func createStepCountingFeature(steps: Int, additionalData: [String: Any]? = nil) -> StepCountingFeature {
        let heartRate = additionalData?["heart_rate"] as? Int
        let workoutType = additionalData?["workout_type"] as? String
        
        return FitnessWatchStepCounting(
            stepCount: steps,
            heartRate: heartRate,
            workoutType: workoutType
        )
    }
}

class SmartWatchProFactory: WatchDeviceFactory {
    func createDevice(connectionData: Any) -> WatchDevice {
        let model = (connectionData as? [String: Any])?["model"] as? String ?? "SmartPro"
        let firmware = (connectionData as? [String: Any])?["firmware"] as? String ?? "2.0"
        return SmartWatchPro(model: model, firmwareVersion: firmware)
    }
    
    func supportedFeatures() -> [any WatchFeature.Type] {
        return [
            HeartRateMonitoring.self, 
            ECGMonitoring.self, 
            BloodOxygenMonitoring.self,
            SmartWatchProStepCounting.self, // Device-specific step counting
            StepCounting.self // Fallback generic
        ]
    }
    
    // NEW: Device-specific feature creation
    func createStepCountingFeature(steps: Int, additionalData: [String: Any]? = nil) -> StepCountingFeature {
        let elevationGain = additionalData?["elevation_gain"] as? Double ?? 0
        let floorsClimbed = additionalData?["floors_climbed"] as? Int ?? 0
        let pace = additionalData?["pace"] as? Double
        let gpsData = additionalData?["gps_data"] as? [String: Double]
        
        return SmartWatchProStepCounting(
            stepCount: steps,
            elevationGain: elevationGain,
            floorsClimbed: floorsClimbed,
            pace: pace,
            gpsData: gpsData
        )
    }
}
```

### 6. **Enhanced Connection Manager**

#### Add to `WatchConnectionManager.swift`
```swift
extension WatchConnectionManager {
    // Enhanced simulation with device-specific data
    func simulateDeviceSpecificSteps() {
        guard let currentDevice = currentDevice else { return }
        
        let steps = Int.random(in: 1000...20000)
        
        switch currentDevice {
        case let fitnessWatch as FitnessWatch:
            let factory = FitnessWatchFactory()
            let heartRate = Int.random(in: 60...120)
            let workoutTypes = ["walking", "running", "cycling"]
            let workoutType = workoutTypes.randomElement()
            
            let feature = factory.createStepCountingFeature(
                steps: steps,
                additionalData: [
                    "heart_rate": heartRate,
                    "workout_type": workoutType
                ]
            )
            simulateFeatureUpdate(feature)
            
        case let smartWatchPro as SmartWatchPro:
            let factory = SmartWatchProFactory()
            let elevationGain = Double.random(in: 0...500)
            let floorsClimbed = Int.random(in: 0...50)
            let pace = Double.random(in: 4...10)
            
            let feature = factory.createStepCountingFeature(
                steps: steps,
                additionalData: [
                    "elevation_gain": elevationGain,
                    "floors_climbed": floorsClimbed,
                    "pace": pace,
                    "gps_data": ["lat": 37.7749, "lon": -122.4194]
                ]
            )
            simulateFeatureUpdate(feature)
            
        default:
            // Fallback to generic step counting
            let feature = BaseStepCounting(
                stepCount: steps,
                caloriesBurned: Double(steps) * 0.04,
                distanceInMeters: Double(steps) * 0.762,
                activityLevel: .moderate
            )
            simulateFeatureUpdate(feature)
        }
    }
}
```

## 🏗️ Architectural Benefits

### 1. **Separation of Concerns**
- **Generic Protocol**: `StepCountingFeature` defines common interface
- **Device-Specific Implementations**: Each device has its own logic
- **Processor Pattern**: Separate business logic from data models

### 2. **Extensibility**
```swift
// Adding a new device type is straightforward
struct LuxuryWatchStepCounting: StepCountingFeature, DeviceSpecificFeature {
    // Luxury watch specific logic
    let stepCount: Int
    let caloriesBurned: Double
    let distanceInMeters: Double
    let activityLevel: ActivityLevel
    let timestamp: Date
    let stressLevel: Double // Luxury watch specific
    let recoveryScore: Int // Luxury watch specific
    
    // Device-specific implementations...
}
```

### 3. **Type Safety**
- Compile-time checking of device-specific features
- Protocol constraints ensure correct implementations
- Generic fallbacks for unknown devices

### 4. **Runtime Flexibility**
- Dynamic view creation based on device type
- Device-specific data processing
- Conditional UI rendering

## 🔄 Usage Example

```swift
// In your view model or manager
func handleStepUpdate(_ steps: Int, for device: WatchDevice) {
    if let fitnessFactory = device.factory as? FitnessWatchFactory {
        let feature = fitnessFactory.createStepCountingFeature(steps: steps)
        // Process with Fitness Watch specific logic
    } else if let proFactory = device.factory as? SmartWatchProFactory {
        let feature = proFactory.createStepCountingFeature(steps: steps)
        // Process with Smart Watch Pro specific logic
    }
}

// In your SwiftUI view
StepCountingView(feature: stepFeature, device: currentDevice)
    .environmentObject(stepHandler)
```

This architecture allows you to handle device-specific implementations while maintaining a clean, extensible codebase that's easy to maintain and test!

I'll create comprehensive diagrams showing the device-specific feature architecture. Here are detailed visual explanations:

# Device-Specific Feature Architecture Diagrams

## 1. High-Level Architecture Overview

```mermaid
graph TB
    subgraph "Protocol Layer"
        WDF[WatchDevice Protocol]
        WFF[WatchFeature Protocol]
        DSF[DeviceSpecificFeature Protocol]
        STF[StepCountingFeature Protocol]
        SP[StepProcessor Protocol]
    end
    
    subgraph "Device-Specific Implementations"
        FWSC[FitnessWatchStepCounting]
        SWPSC[SmartWatchProStepCounting]
        BaseSC[BaseStepCounting]
    end
    
    subgraph "Processor Layer"
        FWP[FitnessWatchStepProcessor]
        SWPP[SmartWatchProStepProcessor]
    end
    
    subgraph "UI Layer"
        FWV[FitnessWatchStepView]
        SWPV[SmartWatchProStepView]
        GenV[GenericStepView]
    end
    
    subgraph "Factory Layer"
        FWF[FitnessWatchFactory]
        SWPF[SmartWatchProFactory]
    end
    
    WDF --> FWSC
    WDF --> SWPSC
    WFF --> STF
    STF --> FWSC
    STF --> SWPSC
    STF --> BaseSC
    DSF --> FWSC
    DSF --> SWPSC
    
    SP --> FWP
    SP --> SWPP
    
    FWSC --> FWV
    SWPSC --> SWPV
    BaseSC --> GenV
    
    FWF --> FWSC
    SWPF --> SWPSC
    
    FWP --> FWV
    SWPP --> SWPV

```

## 2. Detailed Class Diagram with Device-Specific Features

```mermaid
classDiagram
    direction TB
    
    %% Core Protocols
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
    
    class StepCountingFeature {
        <<protocol>>
        +Int stepCount
        +Double caloriesBurned
        +Double distanceInMeters
        +ActivityLevel activityLevel
    }
    
    class DeviceSpecificFeature {
        <<protocol>>
        +processForDevice(WatchDevice) AnyView
        +validateForDevice(WatchDevice) Bool
        +getDeviceSpecificConfiguration(WatchDevice) [String:Any]
    }
    
    class StepProcessor {
        <<protocol>>
        +process(StepCountingFeature, WatchDevice)
        +validate(StepCountingFeature, WatchDevice) Bool
        +getCalculations(StepCountingFeature, WatchDevice) [String:Any]
    }
    
    %% Device Models
    class FitnessWatch {
        +Int maxHeartRate
    }
    
    class SmartWatchPro {
        +Bool hasECG
        +Bool hasBloodOxygen
    }
    
    %% Feature Implementations
    class BaseStepCounting {
        +Int stepCount
        +Double caloriesBurned
        +Double distanceInMeters
        +ActivityLevel activityLevel
        +Date timestamp
    }
    
    class FitnessWatchStepCounting {
        +Int stepCount
        +Double caloriesBurned
        +Double distanceInMeters
        +ActivityLevel activityLevel
        +Date timestamp
        +[String:Int]? heartRateZones
        +String? workoutType
        +processForDevice(FitnessWatch) AnyView
        +validateForDevice(FitnessWatch) Bool
        +getDeviceSpecificConfiguration(FitnessWatch) [String:Any]
    }
    
    class SmartWatchProStepCounting {
        +Int stepCount
        +Double caloriesBurned
        +Double distanceInMeters
        +ActivityLevel activityLevel
        +Date timestamp
        +Double elevationGain
        +Int floorsClimbed
        +Double? pace
        +[String:Double]? gpsData
        +processForDevice(SmartWatchPro) AnyView
        +validateForDevice(SmartWatchPro) Bool
        +getDeviceSpecificConfiguration(SmartWatchPro) [String:Any]
    }
    
    %% Processor Implementations
    class FitnessWatchStepProcessor {
        +process(StepCountingFeature, WatchDevice)
        +validate(StepCountingFeature, WatchDevice) Bool
        +getCalculations(StepCountingFeature, WatchDevice) [String:Any]
    }
    
    class SmartWatchProStepProcessor {
        +process(StepCountingFeature, WatchDevice)
        +validate(StepCountingFeature, WatchDevice) Bool
        +getCalculations(StepCountingFeature, WatchDevice) [String:Any]
    }
    
    %% View Implementations
    class GenericStepView {
        +StepCountingFeature feature
        +WatchDevice device
        +body: some View
    }
    
    class FitnessWatchStepView {
        +FitnessWatchStepCounting feature
        +FitnessWatch device
        +body: some View
    }
    
    class SmartWatchProStepView {
        +SmartWatchProStepCounting feature
        +SmartWatchPro device
        +body: some View
    }
    
    %% Factory Classes
    class FitnessWatchFactory {
        +createDevice(Any) WatchDevice
        +supportedFeatures() [WatchFeature.Type]
        +createStepCountingFeature(Int, [String:Any]?) StepCountingFeature
    }
    
    class SmartWatchProFactory {
        +createDevice(Any) WatchDevice
        +supportedFeatures() [WatchFeature.Type]
        +createStepCountingFeature(Int, [String:Any]?) StepCountingFeature
    }
    
    %% Handler Class
    class StepCountingFeatureHandler {
        -[String:Any] deviceSpecificProcessors
        +handleFeatureUpdate(StepCountingFeature, WatchDevice)
        +createSwiftUIView(StepCountingFeature, WatchDevice) AnyView
        +getDeviceSpecificLogic(WatchDevice) Any?
    }
    
    %% Relationships
    FitnessWatch --|> BaseWatchDevice
    SmartWatchPro --|> BaseWatchDevice
    BaseWatchDevice ..|> WatchDevice
    
    BaseStepCounting ..|> StepCountingFeature
    FitnessWatchStepCounting ..|> StepCountingFeature
    SmartWatchProStepCounting ..|> StepCountingFeature
    
    FitnessWatchStepCounting ..|> DeviceSpecificFeature
    SmartWatchProStepCounting ..|> DeviceSpecificFeature
    
    FitnessWatchStepProcessor ..|> StepProcessor
    SmartWatchProStepProcessor ..|> StepProcessor
    
    StepCountingFeatureHandler --> StepProcessor
    StepCountingFeatureHandler --> StepCountingFeature
    
    FitnessWatchFactory --> FitnessWatchStepCounting
    SmartWatchProFactory --> SmartWatchProStepCounting
    
    FitnessWatchStepView --> FitnessWatchStepCounting
    SmartWatchProStepView --> SmartWatchProStepCounting
    GenericStepView --> BaseStepCounting
```

## 3. Data Flow Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant View as SwiftUI View
    participant Handler as StepCountingFeatureHandler
    participant Processor as StepProcessor
    participant Feature as DeviceSpecificFeature
    participant Factory as DeviceFactory
    participant UI as Specific View
    
    title Device-Specific Step Counting Data Flow
    
    Note over User, UI: User interacts with Fitness Watch
    User->>View: Tap "Simulate Steps" for Fitness Watch
    
    View->>Factory: createStepCountingFeature(steps, additionalData)
    Factory->>Feature: FitnessWatchStepCounting(steps, heartRate, workoutType)
    Feature-->>Factory: FitnessWatchStepCounting instance
    Factory-->>View: Feature instance
    
    View->>Handler: handleFeatureUpdate(feature, device)
    Handler->>Handler: getDeviceSpecificProcessor(FitnessWatch)
    Handler->>Processor: FitnessWatchStepProcessor.process(feature, device)
    
    Note over Processor: Device-specific processing<br/>- Basic algorithm<br/>- Heart rate zones<br/>- Workout type
    
    Processor->>Processor: validate(steps ≤ 50000)
    Processor->>Processor: calculate basic metrics
    
    Handler->>NotificationCenter: post(.stepCountDidUpdate)
    
    View->>Handler: createSwiftUIView(feature, device)
    Handler->>Handler: device is FitnessWatch
    Handler->>UI: FitnessWatchStepView(feature, device)
    UI-->>View: Rendered device-specific UI
    
    Note over View, UI: UI shows Fitness Watch specific<br/>- Workout type icon<br/>- Heart rate data<br/>- Basic metrics
```

## 4. Device-Specific Processing Flow

```mermaid
flowchart TD
    A[Step Data Received] --> B{Identify Device Type}
    
    B -->|Fitness Watch| C[FitnessWatchStepCounting]
    B -->|Smart Watch Pro| D[SmartWatchProStepCounting]
    B -->|Unknown Device| E[BaseStepCounting]
    
    subgraph C [Fitness Watch Processing]
        C1[Apply Basic Algorithm] --> C2[Calculate with Stride: 0.762m]
        C2 --> C3[Calories: steps × 0.04]
        C3 --> C4[Check Heart Rate Zones]
        C4 --> C5[Validate ≤ 50,000 steps]
    end
    
    subgraph D [Smart Watch Pro Processing]
        D1[Apply Advanced Algorithm] --> D2[Adjust for Elevation Gain]
        D2 --> D3[Calculate with GPS Data]
        D3 --> D4[Calories with Elevation Bonus]
        D4 --> D5[Validate ≤ 100,000 steps]
    end
    
    subgraph E [Generic Processing]
        E1[Apply Default Algorithm] --> E2[Basic Calculations]
        E2 --> E3[Standard Validation]
    end
    
    C --> F[Create Device-Specific UI]
    D --> F
    E --> F
    
    subgraph F [UI Rendering]
        F1{Fitness Watch?} -->|Yes| F2[FitnessWatchStepView]
        F1 -->|No| F3{Smart Watch Pro?}
        F3 -->|Yes| F4[SmartWatchProStepView]
        F3 -->|No| F5[GenericStepView]
    end
    
    F2 --> G[Display Workout Type & Heart Rate]
    F4 --> H[Display Elevation, Pace & GPS]
    F5 --> I[Display Basic Step Count]
```

## 5. Configuration & Validation Architecture

```mermaid
graph LR
    subgraph "Device Configuration"
        FWConfig[Fitness Watch Config<br/>Max: 50,000 steps<br/>Stride: 0.762m<br/>Calorie Factor: 0.04]
        
        SWPConfig[Smart Watch Pro Config<br/>Max: 100,000 steps<br/>Stride: 0.75m<br/>Elevation Bonus: 0.1<br/>GPS Support: Yes]
    end
    
    subgraph "Validation Rules"
        FWValid[Fitness Watch Validation<br/>0 ≤ steps ≤ 50,000<br/>Heart Rate: 40-200 BPM<br/>Workout Types: Limited]
        
        SWPValid[Smart Watch Pro Validation<br/>0 ≤ steps ≤ 100,000<br/>Elevation: 0-10,000m<br/>Pace: 2-20 min/km]
    end
    
    subgraph "Calculation Engines"
        FWCalc[Basic Calculator<br/>Distance = Steps × 0.762<br/>Calories = Steps × 0.04]
        
        SWPCalc[Advanced Calculator<br/>Distance = Steps × 0.75 × ElevationFactor<br/>Calories = Base + ElevationBonus]
    end
    
    FWConfig --> FWValid
    FWConfig --> FWCalc
    SWPConfig --> SWPValid
    SWPConfig --> SWPCalc
    
    FWValid --> FWUI[Fitness Watch UI]
    FWCalc --> FWUI
    SWPValid --> SWPUI[Smart Watch Pro UI]
    SWPCalc --> SWPUI
```

## 6. UI Differentiation Diagram

```mermaid
graph TB
    subgraph "Fitness Watch Step View"
        FW1[Icon: figure.walk] --> FW2[Color: Orange Theme]
        FW2 --> FW3[Workout Type Indicator]
        FW3 --> FW4[Heart Rate Display]
        FW4 --> FW5[Simple Metrics Layout]
        FW5 --> FW6[Border: Orange Stroke]
    end
    
    subgraph "Smart Watch Pro Step View"
        SWP1[Icon: figure.walk] --> SWP2[Color: Green Theme]
        SWP2 --> SWP3[Multiple Metric Icons]
        SWP3 --> SWP4[Advanced Metrics Grid]
        SWP4 --> SWP5[Elevation & Pace Data]
        SWP5 --> SWP6[Border: Green Stroke]
    end
    
    subgraph "Generic Step View"
        Gen1[Icon: figure.walk] --> Gen2[Color: Purple Theme]
        Gen2 --> Gen3[Basic Step Count]
        Gen3 --> Gen4[Simple Distance]
        Gen4 --> Gen5[Standard Layout]
    end
    
    FW6 --> FWR[Render Fitness Specific UI]
    SWP6 --> SWPR[Render Pro Specific UI]
    Gen5 --> GenR[Render Generic UI]
```

## 7. Extension Pattern for New Devices

```mermaid
graph LR
    A[New Watch Model] --> B[Create Device Class<br/>LuxuryWatch]
    A --> C[Create Feature Implementation<br/>LuxuryWatchStepCounting]
    A --> D[Create Processor<br/>LuxuryWatchStepProcessor]
    A --> E[Create UI View<br/>LuxuryWatchStepView]
    
    B --> F[Update Factory<br/>LuxuryWatchFactory]
    C --> G[Implement DeviceSpecificFeature]
    D --> H[Implement StepProcessor]
    E --> I[Leverage SwiftUI]
    
    F --> J[Register in AppConfigurator]
    G --> K[Automatic UI Integration]
    H --> L[Automatic Processing]
    
    J --> M[🚀 Ready to Use!]
    K --> M
    L --> M
```

## Key Architectural Concepts

### 1. **Protocol Composition**
```swift
// Multiple protocol conformance for rich behavior
struct FitnessWatchStepCounting: 
    StepCountingFeature,     // Common step counting interface
    DeviceSpecificFeature,   // Device-specific customization
    WatchFeature            // Base feature protocol
{
    // Implementation combines all protocol requirements
}
```

### 2. **Processor Pattern**
- **Separation**: Business logic separated from data models
- **Device-Specific**: Each device type has its own processor
- **Validation**: Custom validation rules per device
- **Calculations**: Different algorithms for different hardware

### 3. **Factory Method Pattern**
```swift
// Each factory creates device-specific features
func createStepCountingFeature(steps: Int, additionalData: [String: Any]?) -> StepCountingFeature
```

### 4. **Type-Safe UI Rendering**
- **Compile-time safety**: Correct view for correct feature type
- **Device context**: Views receive specific device instances
- **Fallback mechanism**: Generic views for unknown devices

### 5. **Configuration Driven**
- **Device limits**: Different maximum steps per device
- **Calculation parameters**: Custom algorithms per device
- **UI preferences**: Different visual treatments

## Benefits for Developers

1. **Clear Separation**: Each device's logic is isolated and maintainable
2. **Easy Testing**: Device-specific components can be tested independently
3. **Simple Extensibility**: Adding new devices follows a clear pattern
4. **Type Safety**: Compiler ensures correct feature-device matching
5. **Runtime Flexibility**: Dynamic dispatch handles unknown devices gracefully

This architecture ensures that while different watches implement the same feature differently, the system remains clean, maintainable, and extensible!