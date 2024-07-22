## 24.08.0

- Fix regression in schema upgrade/downgrade [#7068](https://github.com/getredash/redash/pull/7068)
- Add option to toggle sort on pie charts [#7055](https://github.com/getredash/redash/pull/7055)
- Make Redash FIPS compatible [#7049](https://github.com/getredash/redash/pull/7049)

## 24.07.0

- PostgreSQL
  - Only list tables where schema has `USAGE` permission [#7000](https://github.com/getredash/redash/pull/7000)
- Update to Python 3.10 [#6991](https://github.com/getredash/redash/pull/6991)
- Map() implementation fix for chart labels

## 24.06.0

- Slack alert links are clickable

## 23.12.1

- Update query hash with parameters applied [#6683](https://github.com/getredash/redash/pull/6683)

## 23.12.0

- Add support for a default alert template [#5996](https://github.com/getredash/redash/pull/5996)
- Allow RSA key used for JWT to be specified as a file path [#6271](https://github.com/getredash/redash/pull/6271)
- Allow the X and Y tick format to be customized using a [D3 format string](https://redash.io/help/user-guide/visualizations/formatting-axis/) [#6370](https://github.com/getredash/redash/pull/6370)
- Add 'click' functionality for Chart visualization
- New alert destinations: Microsoft Teams, Datadog, Asana, Webex
- Add unarchive button to dashboard
- Add fork dashboard function
- Default to last used datasource