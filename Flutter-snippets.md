## Circle Avatar with transparent background

```dart
Widget _avatar1() {
  return CircleAvatar(
      radius: (_avatarSize),      
      backgroundColor: Colors.transparent,
      child: ClipRRect(
          child: Image.asset("assets/images/Monsters-3-icon.png")));
}
```