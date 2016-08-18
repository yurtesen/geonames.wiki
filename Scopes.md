The scopes are very useful to craft queries with ease. However there are some important aspects to be beware of when using them.

# Scopes Using Table Joins
Many of the scopes use table joins to fetch relevant data from other tables. Often we need extra information such as administrative region of a city etc.

## How To Avoid Certain Problems
When a table join is made, eloquent does not automatically assign aliases (AFAIK). This normally causes _'is ambiguous'_ errors if tables have fields with same names. Therefore the scopes in geonames package try to add meaningful aliases to tables.

As a rule of thumb, the table name is snake-case of the scop name. Eg. `GeonamesGeoname::CountryInfo()` scope joins _geonames_country_infos_ table as _country_info_

After using ->CountryInfo() scope. If you want to access to 'currency_code' field in the _'geonames_country_infos'_ table, for field name, you must use _'country_info.currency_code'_

```PHP
->addSelect(
    'country_info.currency_code as country_info_currency_code'
);
```

I recommend using the snake-case convention for defining an alias for the field as well. Otherwise you may end up with same named fields in results.

You may have to use the alias when using other functions also. Such as `->orderBy()`

```PHP
>>> GeonamesGeoname::city('Tur%')->admin1()->countryInfo()->orderBy('population')->get();
Illuminate\Database\QueryException with message 'SQLSTATE[23000]: Integrity constraint violation: 
1052 Column 'population' in order clause is ambiguous (SQL: ...)'
>>>
```

This happens because both _'geonames_geonames'_ and  _'geonames_country_infos'_ tables cointain a _'population'_ field. Therefore you have to tell exactly which one to use. You have two choices, either use `->orderBy('geonames_geonames.population')` or `->orderBy('country_info.population')`