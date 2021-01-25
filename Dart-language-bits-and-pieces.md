## Flatmap 

```dart
[1,2,3].expand((e) => [e, e+1])
```

## Work with future

```dart
// map example
myfuture.then((A result) => B);

// flatMap example
myfuture.then((A result) => Future<B>);
```

## Method with generics

```dart
List<T> insertAllIf<T>(bool condition, List<T> elements) {
  return condition ? elements : [];
}
```

## Generate sequence of int

```dart
List<int> listOfInts(int count) => List<int>.generate(count, (i) => i);
```
## Validate constructor argument

```dart
TennisLeagueForm({Key key, this.model})
      : assert(model != null, "Model is required"),
        super(key: key);
```

## JSON 

Note: Use `fromJson` and `toJson` otherwise nested classes may not work as expected. For nested classes you also need to set `explicitToJson: true`.

```dart
import 'package:json_annotation/json_annotation.dart';

// this file get generated 
part 'tennis_league_entity.g.dart';

@JsonSerializable(includeIfNull: false, explicitToJson: true)
class TennisLeagueEntity {
  final String id;
  final String userId;

  factory TennisLeagueEntity.fromJson(Map<String, dynamic> json) =>
      _$TennisLeagueEntityFromJson(json);

  Map<String, dynamic> toJson() => _$TennisLeagueEntityToJson(this);
}

@JsonSerializable(includeIfNull: false)
class TennisLeagueEntry {
  final String name;

  factory TennisLeagueEntry.fromJson(Map<String, dynamic> json) =>
      _$TennisLeagueEntryFromJson(json);

  Map<String, dynamic> toJson() => _$TennisLeagueEntryToJson(this);
}
```