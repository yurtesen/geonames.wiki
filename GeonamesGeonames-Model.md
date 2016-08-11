This is the model for the main table of Geonames. It includes all the cities, regions, countries, continents and everything else. **You need to add your own indices to database based on your usage patterns.**

# Table Structure

The table structure is mostly based on the information from geonames site with minimal set of indices.

| Field           | Type             | Null | Key | Default | Extra |
|-----------------|------------------|------|-----|---------|-------|
| geoname_id      | int(10) unsigned | NO   | PRI | NULL    |       |
| name            | varchar(200)     | NO   |     | NULL    |       |
| ascii_name      | varchar(200)     | YES  |     | NULL    |       |
| alternate_names | varchar(10000)   | YES  |     | NULL    |       |
| latitude        | decimal(7,5)     | NO   |     | NULL    |       |
| longitude       | decimal(8,5)     | NO   |     | NULL    |       |
| feature_class   | char(1)          | YES  |     | NULL    |       |
| feature_code    | varchar(10)      | YES  |     | NULL    |       |
| country_code    | char(2)          | NO   |     | NULL    |       |
| cc2             | varchar(60)      | YES  |     | NULL    |       |
| admin1_code     | varchar(20)      | YES  |     | NULL    |       |
| admin2_code     | varchar(80)      | YES  |     | NULL    |       |
| admin3_code     | varchar(20)      | YES  |     | NULL    |       |
| admin4_code     | varchar(20)      | YES  |     | NULL    |       |
| population      | int(10) unsigned | YES  |     | NULL    |       |
| elevation       | int(11)          | YES  |     | NULL    |       |
| dem             | int(11)          | YES  |     | NULL    |       |
| timezone_id     | varchar(40)      | YES  | MUL | NULL    |       |
| modified_at     | date             | NO   |     | NULL    |       |

# Relations

The model provides few relations for easy data access. Please remember to read the documentation and API examples for Eloquent relationships.

## alternateName

This relation assumes that you have imported alternatenames table which is not imported by default. Because the main GeonamesGeoname model already has a bunch of alternate names listed in `alternate_names` column separated by comma.

```PHP
>>> GeonamesGeoname::City('Turku')->first()->alternateName;
=> Yurtesen\Geonames\Models\GeonamesAlternateName {#858
     alternate_name_id: 11321790,
     geoname_id: 633679,
     iso_language: "ur",
     alternate_name: "ترکو",
     isPreferredName: 0,
     isShortName: 0,
     isColloquial: 0,
     isHistoric: 1,
   }
>>>
```

## timeZone

This relation returns the timeZone information about the location. Notice that the `timezone_id` in GeonamesGeoname model is a text field which has the timezone text, eg. "Europe/Helsinki".

```PHP
>>> GeonamesGeoname::City('Turku')->first()->timeZone;
=> Yurtesen\Geonames\Models\GeonamesTimezone {#861
     timezone_id: "Europe/Helsinki",
     country_code: "FI",
     gmt_offset: "2.0",
     dst_offset: "3.0",
     raw_offset: "2.0",
   }
>>>
```