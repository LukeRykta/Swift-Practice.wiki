# Fundamental

## Swift
![image](https://user-images.githubusercontent.com/33665021/216873825-1d9f9a35-09d6-4ea0-b406-fc1da7ff06c7.png)

**Introduction**

> Swift is a general-purpose, multi-paradigm, compiled programming language developed by Apple Inc. and the open-source community, first released in 2014. Swift was developed as a replacement for Apple's earlier programming language Objective-C

**Building Objects/Classes**
>Swift acts a lot like java in the fact that when building classes it copies the same layout but just uses different syntax. 
>See the below example code.

```Swift
import UIKit

class Developer {
   var name: String
   var jobTitle: String
   var yearsExp: Int

   init(name: String, jobTitle: String, yearsExp: Int){
        self.name = name
        self.name = jobTitle
        self.name = yearsExp
      }
}
```

**Commmands, Quality of Life, QOL**

Libraries
>Command+Shift+L
***

## SwiftUI
![image](https://user-images.githubusercontent.com/80142097/216887338-050aa80c-f252-43e7-823e-0bdc807ffab8.png)


**Introduction**

> SwiftUI helps you build great-looking apps across all Apple platforms with the power of Swift — and surprisingly little code. You can bring even better experiences to everyone, on any Apple device, using just one set of tools and APIs.

**Building layouts with stack views**

>
<img width="420" alt="Building-Layouts-with-Stack-Views-2~dark@2x" src="https://user-images.githubusercontent.com/33665021/222932573-77b371ae-6c86-4a61-9fca-879c38a3e038.png">

```Swift
struct ProfileView: View {
    var body: some View {
        ZStack(alignment: .bottom) {
            Image("ProfilePicture")
                .resizable()
                .aspectRatio(contentMode: .fit)
            HStack {
                VStack(alignment: .leading) {
                    Text("Rachael Chiseck")
                        .font(.headline)
                    Text("Chief Executive Officer")
                        .font(.subheadline)
                }
                Spacer()
            }
            .padding()
            .foregroundColor(.primary)
            .background(Color.primary
                            .colorInvert()
                            .opacity(0.75))
        }
    }
}
```

>A [VStack](https://developer.apple.com/documentation/SwiftUI/VStack) simultaneously renders any on- or off-screen views it contains. >Using VStack is ideal when you have a small number of subviews. However, if your app needs to display many more subviews, consider using >[LazyVStack](https://developer.apple.com/documentation/SwiftUI/LazyVStack), which only renders the views when the app needs to display >them onscreen.

**Opacity/Material**

```Swift
//.regualarMaterial isn't available in watchOS
ZStack {
    Color.teal
    Label("Flag", systemImage: "flag.fill")
        .padding()
        .background(.regularMaterial, in: RoundedRectangle(cornerRadius: 8))
}
```

# Core Concepts

## Companion App Communication 

**Helpful resources:**
> * [Setup and Troubleshooting WatchOs/iOS Companion App](https://www.linkedin.com/pulse/creating-ios-watch-app-companion-using-xcode-140-philippe-asselbergh/)
> * [Sending Data Between Devices Using Watch Connectivity](https://betterprogramming.pub/sending-data-between-watchos-and-ios-apps-cf924e21b3c2)
> * [WCSession (The object that initiates communication between a WatchKit extension and its companion iOS app)](https://developer.apple.com/documentation/watchconnectivity/wcsession)
