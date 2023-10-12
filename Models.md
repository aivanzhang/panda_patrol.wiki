# Database Models Documentation

## 1. Person

This model represents an individual person.

- **Table Name**: `people`
- **Fields**:
  - `id`: Unique identifier for a person. (Primary Key, Integer)
  - `name`: Name of the person. (Text)
  - `email`: Email address of the person. This is unique for each person. (Text)

## 2. PatrolGroup

This model represents a group of patrols.

- **Table Name**: `patrol_groups`
- **Fields**:
  - `id`: Unique identifier for a patrol group. (Primary Key, Integer)
  - `name`: Name of the patrol group. This is unique for each group. (Text)
- **Relationships**:
  - `patrols`: A list of `Patrol` objects that belong to this patrol group.

## 3. Patrol

This model represents an individual patrol.

- **Table Name**: `patrols`
- **Fields**:
  - `id`: Unique identifier for a patrol. (Primary Key, Integer)
  - `name`: Name of the patrol. (Text)
  - `group_id`: Identifier for the `PatrolGroup` to which this patrol belongs. (Foreign Key to `patrol_groups.id`)
  - `is_active`: A flag indicating if the patrol is active. Default is `True`. (Boolean)
- **Relationships**:
  - `group`: A `PatrolGroup` object to which this patrol belongs.
  - `runs`: A list of `PatrolRun` objects associated with this patrol.
  - `setting`: Settings associated with this patrol, represented by a `PatrolSetting` object.

## 4. PatrolRun

This model represents an individual run of a patrol.

- **Table Name**: `patrol_runs`
- **Fields**:
  - `id`: Unique identifier for a patrol run. (Primary Key, Integer)
  - `patrol_id`: Identifier for the `Patrol` to which this run belongs. (Foreign Key to `patrols.id`)
  - `status`: Status of the patrol run. (String)
  - `severity`: Severity of the patrol run. (String)
  - `return_value`: Return value of the patrol run. (Text)
  - `logs`: Logs associated with the patrol run. (Text)
  - `patrol_code`: Code associated with the patrol run. (Text)
  - `start_time`: Timestamp indicating when the patrol run started. (TIMESTAMP)
  - `end_time`: Timestamp indicating when the patrol run ended. (TIMESTAMP)
  - `exception`: Any exceptions raised during the patrol run. (Text)
- **Relationships**:
  - `patrol`: The `Patrol` object associated with this run.

## 5. PatrolSetting

This model represents settings associated with a patrol.

- **Table Name**: `patrol_settings`
- **Fields**:
  - `id`: Unique identifier for patrol settings. (Primary Key, Integer)
  - `assigned_to_person`: Identifier for the `Person` to whom this patrol is assigned. (Foreign Key to `people.id`)
  - `alerting`: A flag indicating if alerting is enabled. Default is `True`. (Boolean)
  - `silenced_until`: Timestamp indicating until when the alerts are silenced. (TIMESTAMP)
  - `patrol_id`: Identifier for the associated `Patrol`. (Foreign Key to `patrols.id`, Unique)
- **Relationships**:
  - `patrol`: The `Patrol` object associated with these settings.
  - `parameters`: A list of `PatrolParameter` objects associated with these settings.

## 6. PatrolParameter

This model represents a parameter associated with patrol settings.

- **Table Name**: `patrol_parameters`
- **Fields**:
  - `id`: Unique identifier for a patrol parameter. (Primary Key, Integer)
  - `parameter_id`: An identifier for the parameter. (Text)
  - `value`: Value of the parameter. (Text)
  - `type`: Type of the parameter. (String)
  - `is_active`: A flag indicating if the parameter is active. Default is `True`. (Boolean)
  - `setting_id`: Identifier for the associated `PatrolSetting`. (Foreign Key to `patrol_settings.id`)
- **Relationships**:
  - `setting`: The `PatrolSetting` object associated with this parameter.