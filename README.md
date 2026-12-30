# Abhijit Joshi

Senior iOS engineer based in Atlanta, GA. I work mainly with Swift although I've dabbled in a lot of other languages in the past including QBASIC, Fortran, C++, JavaScript and HTML5/CSS, Python to name a few. These days, I mainly think of myself as a mobile app developer. In 2026, things have changed quite significantly because of AI coding agents like Codex and Claude - both of which I now use heavily in my work.

[LinkedIn](https://www.linkedin.com/in/abhijit-joshi-9140702ab/) · [GitHub](https://github.com/jabhiji) · [Joshi’s Corner](https://joshiscorner.com/index.html)

[About me](#about-me) · [Skills](#skills) · [ParkMobile](#parkmobile) · [Personal projects](#personal-projects)

## About me

My dad introduced me to QBASIC in the 1990s. I got hooked on drawing shapes and making them move, and soon I wanted to see if I could simulate the physics problems I was studying. That curiosity led me to mechanical engineering and research in computational fluid dynamics.

I enjoy turning math into something you can play with. In Mandelbrot Trot, for example, I use Metal to let you explore a fractal by pinching and zooming. I also write about [SwiftUI, scientific computing, and the occasional bike ride](https://joshiscorner.com/).

My journey has been rather different than most software developers - prior to full-time software development, I was mainly a researcher in Computational Fluid Dynamics (CFD). I earned my M.Tech in Mechanical Engineering from the Indian Institute of Technology Bombay (IITB) and my Ph.D. in Mechanical Engineering from Clemson University. I decided to specialize in CFD using advanced lattice Boltzmann methods that can run in parallel using the Message Passing Interface (MPI). Spent about 10 years in academia doing research and applying LBM to various challenging problems.

I got my first iPhone in 2010 (iPhone 4) and got interested in iOS development in 2013 and taught myself how to write simple games and publish them to the App Store. I started working at ParkMobile in 2014. Mobile app development has been an absolutely amazing journey and I've learned so much about what makes a good product that people actually use everyday. Alongside my work at ParkMobile, I continue to build and publish my own apps through Misha Software Solutions. 


## Skills

**iOS development** — Swift, Objective-C, SwiftUI, Xcode

**Android development** - Kotlin, Android Studio (Beginner)

**Software delivery** — iOS testing, automation, continuous integration and delivery (CI/CD), Xcode Cloud

**Graphics and parallel computing** — Metal, CUDA

**Scientific computing** — C, C++, Fortran, computational fluid dynamics (CFD)

## Experience

### ParkMobile

**Senior iOS Engineer** · Started in 2014

My primary focus at ParkMobile has been the iPhone app that drivers use to pay for parking and manage their parking sessions. Since 2014, I have worked on lots of features and enhancements to this app - including re-writing a version of the entire app from scratch with my own designs using SwiftUI and adding support for Apple Watch. Some sample projects are listed below.

- Worked on a Find my car feature - this automatically added a parked car pin to the Mapbox map and allowed the user to tap it to return to the vehicle location
- ParkMobile got taken over by EasyPark and our team worked on a complete overhaul of the app and the map experience to use Mapbox instead of Apple Maps. I moved to the discovery team within Arrive where we focus on the map and search UX
  <br>
  <img src="assets/parkmobile/pm1.png" alt="ParkMobile iOS app screenshot 1" width="250">
  <img src="assets/parkmobile/pm2.png" alt="ParkMobile iOS app screenshot 2" width="250">
  <img src="assets/parkmobile/findMyCar.png" alt="ParkMobile iOS app screenshot 3" width="250">
- Redesigned the entire iOS app to make it more modular and testable - this was an entirely personal project that I did on my own time to learn SwiftUI. I ended up making a fully functional companion Apple Watch app and this idea helped our sales team win a major contract in 2022.
- Testing and regression became a bottleneck so I spent about 2 years on the testing side as a Software Developer in Test (SDET). Learned how to write UI Tests and fully automated our iOS testing cycle to enable a bi-weekly release cadence
- Created a POC app to include the Streetline SDK to automatically detect when the vehicle gets parked
- Complete automation of the release process using Python scripts and fastlane and build uploads via Xcode Server. By this time we were managing 15 different apps - most of them white-label apps for cities who needed their own branding and some custom features.
- Redesign of the map experience to show zone number inside map annotations. This was a hackathon project that subsequently got adopted by design and product and was released to production
  <br>
  <img src="assets/parkmobile/zoneNumberOnPins.png" alt="ParkMobile map showing parking zone numbers inside the pins" width="250">
- Added parking availability to the map - using data provided by INRIX. This was a feature we offerred on an older app version and has now been discontinued. Data was presented as colored overlays (MKPolyline) on top of Apple Maps. Our older pin style is also visible. 
  <br>
  <img src="assets/parkmobile/inrix.png" alt="ParkMobile map showing parking availability using INRIX data" width="250">
- Added biometric authentication (touch ID) to the app. Eventually extended it to use Face ID when the iPhone X was released
- Worked on taking ownership of the ParkNow app from BMW. This was the first time we added support for reservations although it was just limited to the city of San Francisco, CA
- Addition of various payment methods in the app - Visa Checkout, MasterPass and Apple Pay
- In car parking demo project for BMW - we showed this off during CES 2015

## Personal projects

I publish my apps through [Misha Software Solutions](https://mishasoftwaresolutions.com/). These five projects span interactive graphics, strategy games, and travel tools.

### [Mandelbrot Trot](https://apps.apple.com/us/app/mandelbrot-trot/id1479289927)

An interactive explorer for the Mandelbrot set. I used Metal to render the fractal on the GPU so people can pan across its boundary and zoom in to uncover finer patterns.

<p align="center">
  <img src="assets/mandelbrot/mandel1.png" alt="Mandelbrot Trot screenshot 1" width="250">
  <img src="assets/mandelbrot/mandel2.png" alt="Mandelbrot Trot screenshot 2" width="250">
  <img src="assets/mandelbrot/mandel3.png" alt="Mandelbrot Trot screenshot 3" width="250">
</p>

### [Tigers & Goats](https://apps.apple.com/us/app/tigers-goats/id1599385271)

A two-player strategy game where the tigers hunt and the goats try to trap them. Players can design custom boards with obstacles and compete on Game Center leaderboards. The game runs on iPhone, iPad, Mac, Apple Vision Pro, and Apple TV. I also have a recently released Android version.

<p align="center">
  <img src="assets/tigers_and_goats/mac.png" alt="Tigers &amp; Goats running on macOS" width="800">
</p>

### [Find My Car: Tap, Select, Go](https://apps.apple.com/us/app/find-my-car-tap-select-go/id6457022457)

Drivers can save a parking spot, record the garage level, and get walking directions back to the car. A Live Activity keeps parking information visible on the Lock Screen.

<p align="center">
  <a href="assets/find_my_car/presentation.pdf">
    <img src="assets/find_my_car/cover.png" alt="Find My Car — Walk back to where you parked. Open the full presentation (PDF)." width="800">
  </a>
  <br>
  <a href="assets/find_my_car/presentation.pdf">View the full presentation (PDF, 12 MB)</a>
</p>

### [Ze Speedometer](https://apps.apple.com/us/app/ze-speedometer/id6463465411)

A travel dashboard that shows speed, altitude, and heading. A tap switches between miles and kilometers per hour. This can be used in a car, train, boat and also inside an airplane (in airplane mode). All it uses is location services.

<p align="center">
  <img src="assets/speedometer/speedometerDial.png" alt="Ze Speedometer showing the speed dial" width="250">
</p>

### [Zbola](https://apps.apple.com/us/app/zbola/id1468555419)

A golf game that turns the device into the controller. Players tilt it to guide the ball toward the hole.

<p align="center">
  <img src="assets/zbola/zbola.png" alt="Zbola tilt-controlled golf game" width="250">
</p>
