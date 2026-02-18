battery-consumption-analyze

A React Native utility that helps detect whether your app is running
under Android battery optimization (Doze / App Standby) and provides an
easy way to guide users to disable it.

[A Complete Guide to Build a Battery Consumption Analyzer in React Native.](https://www.sevensquaretech.com/build-react-native-battery-consumption-analyzer-github-code/)

✨ Features

- 🔋 Detect if battery optimization is enabled
- ⚡ Check Doze / App Standby status
- 🧭 Open battery optimization settings screen
- 📱 Works with modern Android versions
- 🧩 Simple React Native API

📦 Installation

Using npm:

    npm install battery-consumption-analyze

Using yarn:

    yarn add battery-consumption-analyze

iOS

Run:

    npx pod-install

Note: This library is primarily intended for Android battery
optimization handling.

---

🚀 Usage

    import BatteryConsumptionAnalyze from 'battery-consumption-analyze';

    // Check if battery optimization is enabled
    const isOptimized = await BatteryConsumptionAnalyze.isBatteryOptimizationEnabled();

    if (isOptimized) {
      // Open battery optimization settings
      BatteryConsumptionAnalyze.openBatteryOptimizationSettings();
    }

---

📱 Android Permissions

Make sure the following permissions are present in your
AndroidManifest.xml:

    <uses-permission android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS"/>

---

🧪 Example

    import React, { useEffect } from 'react';
    import { View, Text } from 'react-native';
    import BatteryConsumptionAnalyze from 'battery-consumption-analyze';

    export default function App() {
      useEffect(() => {
        checkBattery();
      }, []);

      const checkBattery = async () => {
        const enabled = await BatteryConsumptionAnalyze.isBatteryOptimizationEnabled();
        console.log('Battery optimization enabled:', enabled);
      };

      return (
        <View>
          <Text>Battery Consumption Analyze</Text>
        </View>
      );
    }

---

🛠 Requirements

- React Native >= 0.63.3
- Android API level that supports Doze mode
