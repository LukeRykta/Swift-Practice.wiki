# Swift
![image](https://user-images.githubusercontent.com/33665021/216873825-1d9f9a35-09d6-4ea0-b406-fc1da7ff06c7.png)

**Introduction**

> Swift is a general-purpose, multi-paradigm, compiled programming language developed by Apple Inc. and the open-source community, first released in 2014. Swift was developed as a replacement for Apple's earlier programming language Objective-C

***

# SwiftUI
![image](https://user-images.githubusercontent.com/33665021/216874795-4504b0ed-e913-4b19-b080-3131504a8914.png)

**Introduction**

> SwiftUI helps you build great-looking apps across all Apple platforms with the power of Swift — and surprisingly little code. You can bring even better experiences to everyone, on any Apple device, using just one set of tools and APIs.

## Splash Screen

Step1.
Find a logo/icon image to add to your asset file.
ICONS8 resource:
https://icons8.com/

Step2.

`
//
//  SplashView.swift
//  RTK_Spike
//
//  Created by Jason Cheladyn on 2022/04/04.
//
import SwiftUI

struct SplashView: View {
    
    @State var isActive: Bool = false
    
    var body: some View {
        ZStack {
            if self.isActive {
                MainView()
            } else {
                Rectangle()
                    .background(Color.black)
                Image("LiyickyLogoWhite")
                    .resizable()
                    .scaledToFit()
                    .frame(width: 300, height: 300)
            }
        }
        .onAppear {
            DispatchQueue.main.asyncAfter(deadline: .now() + 2.5) {
                withAnimation {
                    self.isActive = true
                }
            }
        }
    }
        
}

struct SplashView_Previews: PreviewProvider {
    static var previews: some View {
        SplashView()
    }
}`


