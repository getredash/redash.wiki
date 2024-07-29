## 24.08.0

- Fix regression in schema upgrade/downgrade [#7068](https://github.com/getredash/redash/pull/7068)
- Add option to toggle sort on pie charts [#7055](https://github.com/getredash/redash/pull/7055)
- Make Redash FIPS compatible [#7049](https://github.com/getredash/redash/pull/7049)
- Athena
  - Support Arbitrary Catalog ID [#7059](https://github.com/getredash/redash/pull/7059)
- Add new text pattern parameter type [#7025](https://github.com/getredash/redash/pull/7025)
- Add ability to fix table columns in place [#7019](https://github.com/getredash/redash/pull/7019)

## 24.07.0

- Update to Python 3.10 [#6991](https://github.com/getredash/redash/pull/6991)
- Map() implementation fix for chart labels
- PostgreSQL
  - Only list tables where schema has `USAGE` permission [#7000](https://github.com/getredash/redash/pull/7000)

## 24.06.0

_broken_

## 24.05.0

_broken_

## 24.04.0

_broken_

## 24.03.0

- Publish preview Docker image when release candidate is tagged [#6787](https://github.com/getredash/redash/pull/6787) [#6789](https://github.com/getredash/redash/pull/6787)

## 24.02.0

- Converted `text` columns to `jsonb` [#6687](https://github.com/getredash/redash/pull/6687) [#6713](https://github.com/getredash/redash/pull/6713)
- Update query hash with parameters applied [#6683](https://github.com/getredash/redash/pull/6683)

## 24.01.0

- Prometheus:
  - Add ssl support [#6657](https://github.com/getredash/redash/pull/6657)
- Influxdb
  - Add v2 query runner [#6646](https://github.com/getredash/redash/pull/6683)

## 23.12.0

- Add unarchive button to dashboard
- Add fork dashboard function
- Default to last used datasource
- Regression fix
  - Revert "Switch from numeral to numbro)" [#6595](https://github.com/getredash/redash/pull/6595)

## 23.11.0

- Add query Runner for Yandex Disk
- New connection options for MySQL [#6538](https://github.com/getredash/redash/pull/6538)
- Regression fix
  - Revert "Render counter widgets using relative font size" [#6566](https://github.com/getredash/redash/pull/#6566)

## 23.10.0

- Avoid updating query result for archived queries [#6488](https://github.com/getredash/redash/pull/6488)
- Add Tinybird query runner [#5616](https://github.com/getredash/redash/pull/#5616)

## 23.09.0

- Allow the X and Y tick format to be customized using a [D3 format string](https://redash.io/help/user-guide/visualizations/formatting-axis/) [#6370](https://github.com/getredash/redash/pull/6370)
- Add support for a default alert template [#5996](https://github.com/getredash/redash/pull/5996)
- New alert destination: Asana [#5753](https://github.com/getredash/redash/pull/5753]
- Fix query refresh if name contain control characters [#5602](https://github.com/getredash/redash/pull/5602)
- Allow RSA key used for JWT to be specified as a file path [#6271](https://github.com/getredash/redash/pull/6271)
- Add 'click' functionality for Chart visualization

