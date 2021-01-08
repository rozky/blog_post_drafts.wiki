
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