Below is basic information about the models

| Name                | Key       |Relations                                  | Scopes                 |
|---------------------|-----------|-------------------------------------------|------------------------|
|GeonamesGeoname      |geoname_id |alternateName, timeZone,country            |admin1,city,countryInfo |
|GeonamesAlternateName|geoname_id |geoname                                    |                        |
|GeonamesCountryInfo  |iso        |timezone,continent                         |                        |
|GeonamesFeatureCode  |code       |                                           |                        |
|GeonamesLanguageCode |iso_639_3  |                                           |                        |
|GeonamesTimezone     |timezone_id|                                           |                        |
|GeonamesHierarchy    |parent_id  |                                           |                        |
|GeonamesAdmin1Code   |geoname_id |geoname,hierarchies                        |                        |
|GeonamesAdmin2Code   |geoname_id |geoname,hierarchies                      