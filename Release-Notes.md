## 24.08.0

- Fix regression in schema upgrade/downgrade [#7068](https://github.com/getredash/redash/pull/7068)
- Add option to toggle sort on pie charts [#7055](https://github.com/getredash/redash/pull/7055)
- Make Redash FIPS Compliant by adding useforsecurity=False flag to md5 hashes [#7049](https://github.com/getredash/redash/pull/7049)

## 24.07.0

- PG: Only list tables where schema has USAGE permission
- Update to Python 3.10
- Map() implementation fix for chart labels

## 24.06.0

- Slack alert links are clickable

## 23.12.1

- Update query hash with parameters applied

## 23.12.0

- Add support for a default alert template
- Allow RSA key used for JWT to be specified as a file path
- Allow the X and Y tick format to be customized using a D3 format string
- Add 'click' functionality for Chart visualization
- New alert destinations: Microsoft Teams, Datadog, Asana, Webex
- Add unarchive button to dashboard
- Add fork dashboard function
- Default to last used datasource