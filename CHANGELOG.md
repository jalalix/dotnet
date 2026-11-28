# Release Notes
All notable changes to this package will be documented in this file.

## 0.2.2
- Corrected the MIT license copyright holder and year

## 0.2.1
- Include README in the NuGet package

## 0.2.0
- Added `normalizeQueryDate` for loose query/form inputs (sentinels, unix s/ms, Jalali vs Gregorian auto-detect by year band; default `1…1899`, overridable via `jalaliYearMin` / `jalaliYearMax`)
- `fromPersian` also converts Arabic-Indic digits (`٠-٩`)
- `parseJalali` accepts `.` as a date separator

## 0.1.1
- Rename namespace from `Jalalix` to `JalaliX`

## 0.1.0
- Initial commit
