There are a few configuration options worth mentioning.

The configuration options:

| Option     | Default                        | Description                              |
|------------|--------------------------------|------------------------------------------|
|keepTxt     |true                            |Do NOT delete extracted .txt files        |
|storagePath |storage_path().'/meta/geonames' |Storage path for downloaded files         |
|ignoreTables|array('geonames_alternate_names)|Do NOT import/skip tables in this array() |
|countries   |array()                         |Import only countries with given ISO codes|