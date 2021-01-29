
Shared variables: 
- `_db = FirebaseFirestore.instance`

## Get document by id

```dart
Future<AvailabilityEntity> getAvailability(String id) async {
    return _db
        .collection(collection).doc(id)
        .get()
        .then((value) => AvailabilityEntity.fromMap(value.data()));
  }
```

## Filter documents by some field

```dart
Future<List<AvailabilityEntity>> getAvailability(String userId) async {
    return _db
        .collection(collection)
        .where("userId", isEqualTo: userId)
        .get()
        .then((value) => value.docs
            .map((e) => AvailabilityEntity.fromMap(e.data()))
            .toList());
  }
```

## Icon using Asset image

```dart
ImageIcon(
    AssetImage("images/iconmonstr-tennis-1-32.png"),
    color: Color(0xFF3A5A98),
    size: _iconSize,
)
```