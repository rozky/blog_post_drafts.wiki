## Flatmap 

```dart
[1,2,3].expand((e) => [e, e+1])
```

## JSON 

```bash
import 'package:json_annotation/json_annotation.dart';

// this file get generated 
part 'tennis_league_entity.g.dart';

@JsonSerializable(includeIfNull: false, explicitToJson: true)
class TennisLeagueEntity {
  final String id;
  final String userId;

  TennisLeagueEntity({
    this.id,
    this.userId,
  });

  factory TennisLeagueEntity.fromJson(Map<String, dynamic> json) =>
      _$TennisLeagueEntityFromJson(json);

  Map<String, dynamic> toJson() => _$TennisLeagueEntityToJson(this);
}

@JsonSerializable(includeIfNull: false)
class TennisLeagueEntry {
  final String name;

  TennisLeagueEntry({
    this.name,
  });

  factory TennisLeagueEntry.fromJson(Map<String, dynamic> json) =>
      _$TennisLeagueEntryFromJson(json);

  Map<String, dynamic> toJson() => _$TennisLeagueEntryToJson(this);
}
```