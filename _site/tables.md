# tables


### table: cv_parcel_landscape_type

*description: cv_parcel_landscape_type*

|  |
|:---|
| human_indicators_parcels controlled vocabulary look up table, expanded structure to add context for the research controls description |

*columns: cv_parcel_landscape_type*

|  |  |
|:---|:---|
| cv_landsc_type_id | NA |
| cv_landsc_type_code | changed in the s2015, no longer the primary key for the table |
| cv_landsc_type_description | added in s2015 |
| timestamp_val | NA |

*constraints: cv_parcel_landscape_type*

|  |  |
|:---|:---|
| check_human_abandoned_vehicles | CHECK (human_abandoned_vehicles::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_bike_tracks | CHECK (human_bike_tracks::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_dumped_trash_bags | CHECK (human_dumped_trash_bags::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_footprints | CHECK (human_footprints::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_graffiti | CHECK (human_graffiti::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_informal_living | CHECK (human_informal_living::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_informal_play | CHECK (human_informal_play::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_informal_recreation | CHECK (human_informal_recreation::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_injured_plants | CHECK (human_injured_plants::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_off_road_vehicle | CHECK (human_off_road_vehicle::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_small_litter | CHECK (human_small_litter::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_sports_equipment | CHECK (human_sports_equipment::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| human_indicators_human_survey_id_pkey | PRIMARY KEY (human_survey_id) |
| unique_human_indicators_survey_id | UNIQUE (survey_id) |
| human_indicators_survey_id_fkey | FOREIGN KEY (survey_id) REFERENCES survey200.sampling_events(survey_id) |

### table: cv_parcel_lawn_health

*description: cv_parcel_lawn_health*

|  |
|:---|
| human_indicators_parcels controlled vocabulary look up table, expanded structure to add context for the research controls description |

*columns: cv_parcel_lawn_health*

|  |  |
|:---|:---|
| cv_lawn_health_id | NA |
| cv_lawn_health_code | changed in the s2015, no longer the primary key for the table |
| cv_lawn_health_description | added in s2015 |
| timestamp_val | NA |

*constraints: cv_parcel_lawn_health*

|  |  |
|:---|:---|
| check_human_abandoned_vehicles | CHECK (human_abandoned_vehicles::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_bike_tracks | CHECK (human_bike_tracks::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_dumped_trash_bags | CHECK (human_dumped_trash_bags::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_footprints | CHECK (human_footprints::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_graffiti | CHECK (human_graffiti::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_informal_living | CHECK (human_informal_living::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_informal_play | CHECK (human_informal_play::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_informal_recreation | CHECK (human_informal_recreation::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_injured_plants | CHECK (human_injured_plants::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_off_road_vehicle | CHECK (human_off_road_vehicle::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_small_litter | CHECK (human_small_litter::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_sports_equipment | CHECK (human_sports_equipment::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| human_indicators_human_survey_id_pkey | PRIMARY KEY (human_survey_id) |
| unique_human_indicators_survey_id | UNIQUE (survey_id) |
| human_indicators_survey_id_fkey | FOREIGN KEY (survey_id) REFERENCES survey200.sampling_events(survey_id) |

### table: cv_parcel_lawn_quality

*description: cv_parcel_lawn_quality*

|  |
|:---|
| human_indicators_parcels controlled vocabulary look up table, expanded structure to add context for the research controls description |

*columns: cv_parcel_lawn_quality*

|  |  |
|:---|:---|
| cv_lawn_quality_id | NA |
| cv_lawn_quality_code | changed in the s2015, no longer the primary key for the table |
| cv_lawn_quality_description | added in s2015 |
| timestamp_val | NA |

*constraints: cv_parcel_lawn_quality*

|  |  |
|:---|:---|
| check_human_abandoned_vehicles | CHECK (human_abandoned_vehicles::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_bike_tracks | CHECK (human_bike_tracks::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_dumped_trash_bags | CHECK (human_dumped_trash_bags::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_footprints | CHECK (human_footprints::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_graffiti | CHECK (human_graffiti::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_informal_living | CHECK (human_informal_living::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_informal_play | CHECK (human_informal_play::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_informal_recreation | CHECK (human_informal_recreation::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_injured_plants | CHECK (human_injured_plants::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_off_road_vehicle | CHECK (human_off_road_vehicle::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_small_litter | CHECK (human_small_litter::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| check_human_sports_equipment | CHECK (human_sports_equipment::text = ANY (ARRAY\[‘none’::character varying::text, ‘some’::character varying::text, ‘many’::character varying::text\])) |
| human_indicators_human_survey_id_pkey | PRIMARY KEY (human_survey_id) |
| unique_human_indicators_survey_id | UNIQUE (survey_id) |
| human_indicators_survey_id_fkey | FOREIGN KEY (survey_id) REFERENCES survey200.sampling_events(survey_id) |

description

columns

constraints
