# Square Animation: Flutter Animation Task

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Live demo](https://img.shields.io/badge/demo-live-brightgreen)

A focused Flutter exercise in animation and state handling. A square moves to the left or right edge of the screen with a smooth animation, and the controls respond to its current position and animation state.

**▶ Live demo:** https://engr-furqan-dev.github.io/square_animation_task/

## Behaviour

- **To Left / To Right** buttons animate the square to the matching edge
- Buttons are **disabled while the square is animating**, so taps can't overlap
- Each button is also **disabled when the square is already at that edge**
- The layout adapts to the available screen width

## Run locally

```bash
git clone https://github.com/engr-furqan-dev/square_animation_assignment.git
cd square_animation_assignment
flutter pub get
flutter run -d chrome
```

The deployed web build is in [square_animation_task](https://github.com/engr-furqan-dev/square_animation_task).
