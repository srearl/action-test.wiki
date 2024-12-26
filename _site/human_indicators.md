# Human Indicators
CAP LTER

description

|  |
|:---|
| The presence of features or characteristics that are reflective of human presence or activity at the study plot. |

columns

| column_name | description |
|:---|:---|
| human_survey_id | NA |
| survey_id | foreign key references sampling_events table |
| vegetation_rope_length | s2015 changed name from rope_length, length of the plants intersecting the transect rope in centimeters |
| human_presence_of_path | s2015 column name changed from path, changed data type from varchar |
| human_footprints | s2015 column name changed from footprints |
| human_bike_tracks | s2015 column name changed from bike_tracks |
| human_off_road_vehicle | s2015 column name changed from off_road_vehicle |
| human_small_litter | s2015 column name changed from small_litter |
| human_dumped_trash_bags | s2015 column name changed from dumped_trash_bags |
| human_abandoned_vehicles | s2015 column name changed from abandoned_vehicles |
| human_graffiti | s2015 column name changed from graffiti |
| human_injured_plants | s2015 column name changed from injured_plants |
| human_informal_play | s2015 column name changed from informal_play |
| human_informal_recreation | s2015 column name changed from informal_recreation |
| human_informal_living | s2015 column name changed from informal_living |
| human_sports_equipment | s2015 column name changed from sports_equipment |
| human_number_cars | Number of cars visible within x meters of the plot |
| human_number_motorcycles | s2015 column name changed from number_motorcycles |
| human_number_bycicles | s2015 column name changed from number_bycicles |
| human_number_houses | s2015 column name changed from number_houses |
| human_number_rvs | s2015 column name changed from number_rv |
| human_social_class | s2015 column name changed from social_class_plot |
| appears_maintained | data juggle in s2015 to fix split data between survey years 2000 and 2010, changed name from well_maintained |
| appears_professional | data juggle in s2015 to fix split data between survey years 2000 and 2010, changed name from professionally |
| appears_healthy | data juggle in s2015 to fix split data between survey years 2000 and 2010, changed name from healthy |
| appears_injured | data juggle in s2015 to fix split data between survey years 2000 and 2010, changed name from injury |
| presence_of_open_ground | s2015 changed column name from cover_open_ground and data from char(3) |
| presence_of_trees | s2015 changed column name from cover_trees and data from char(3) |
| presence_of_shrubs | s2015 changed column name from cover_shrubs and data from char(3) |
| presence_of_cacti_succ | s2015 changed column name from cover_cacti_succ and data from char(3) |
| presence_of_lawn | s2015 changed column name from cover_lawn and data from char(3) |
| presence_of_herbacous_ground | s2015 changed column name from cover_herbacous_ground and data from char(3) |
| presence_of_other | s2015 changed column name from cover_other and data from char(3) |
| presence_of_hand_water | s2015 changed column names, merged data from split data where the same from s2000 to s2010 |
| presence_of_drip_water | s2015 changed column names, merged data from split data where the same from s2000 to s2010 |
| presence_of_overhead_water | s2015 changed column names, merged data from split data where the same from s2000 to s2010 |
| presence_of_flood_water | s2015 changed column names, merged data from split data where the same from s2000 to s2010 |
| presence_of_subterranean_water | s2015 changed column names, merged data from split data where the same from s2000 to s2010 |
| presence_of_no_water | s2015 changed column names, merged data from split data where the same from s2000 to s2010 |
| presence_of_pervious_irrigation | s2015 changed column names, merged data from split data where the same from s2000 to s2010 |
| weather_on_the_day | s2015 changed column name from todays_weather |
| weather_recent_rain_notes | s2015 changed column name from recent_rain, data type from varchar(100) |
| general_description | s2015 changed column name from description, data type from varchar(250) |
| timestamp_val | NA |
| street_address | NA |
| residence_type | moved from the HIP table as of the 2023 survey so (historically) applies only to parcels |

constraints

| conname | condef |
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
