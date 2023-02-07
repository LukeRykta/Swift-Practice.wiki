# Accelerometer
![image](https://user-images.githubusercontent.com/80142097/216863081-4ad4651a-1091-42ef-9e65-89ceae14365f.png)

**Introduction**


> An accelerometer is a device that measures the vibration, or acceleration of motion of a structure. The force caused by vibration or a change in motion (acceleration) causes the mass to "squeeze" the piezoelectric material which produces an electrical charge that is proportional to the force exerted upon it. Since the charge is proportional to the force, and the mass is a constant, then the charge is also proportional to the acceleration.

**Using the Core Motion Framework with the Onboard accelerometer found on IOS and WatchOS Devices**

***

# Gyroscope
![image](https://user-images.githubusercontent.com/80142097/216862980-baa7801e-628d-47d0-bef7-673a744bf4a7.png)

**Introduction**

> A gyroscope is a device that consists of a wheel or disc or circulating beam of light mounted such that it can spin rapidly about an axis; this axis is free to change in any direction. The orientation of the axis is not impacted by the tilting of the mounting, so the gyroscope is in effect used to detect and measure the deviation of an object from its desired orientation, even maintain the said orientation and angular velocity. 

***

# Bluetooth
![image](https://user-images.githubusercontent.com/80142097/216862872-a8c90a48-7c09-4eab-9f88-5391e03d5cd9.png)

**Introduction** 

> Bluetooth is an open wireless technology standard for transmitting fixed and mobile electronic device data over short distances. 

***

# Taptic Engine
![image](https://user-images.githubusercontent.com/80142097/216863334-25f620db-f8c9-4e21-88eb-9d2742ec3e2d.png)

**Introduction**

> A combination of “tap” and “[haptic](https://www.webopedia.com/definitions/haptic/) feedback,” Taptic engine is a name Apple created for its technology that provides tactile sensations in the form of vibrations to users of mobile Apple products.

https://developer.apple.com/documentation/corehaptics/preparing_your_app_to_play_haptics
### Setup
>  The [CHHapticEngine](https://developer.apple.com/documentation/corehaptics/chhapticengine) is your app’s interface to the haptic device. Use an instance of a haptic engine to perform these key tasks:
> * Create players to play those haptic and audio patterns.
> * Play haptic patterns directly from a file URL.
> * Modulate haptic patterns during playback.

> Create this engine early in your app’s life cycle—for example, in your main view controller’s [viewDidLoad()](https://developer.apple.com/documentation/uikit/uiviewcontroller/1621495-viewdidload)—and store it in an instance variable or property so it doesn’t go out of scope during playback.

var engine: CHHapticEngine!
...
// Create and configure a haptic engine.
do {
    engine = try CHHapticEngine()
} catch let error {
    fatalError("Engine Creation Error: \(error)")
}

# Speaker
![image](https://user-images.githubusercontent.com/80142097/216863438-70f6adda-905a-4728-a052-ae0ee71e75f5.png)

**Introduction**

> I meannn... come on lol