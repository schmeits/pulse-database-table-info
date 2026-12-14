# Changelog

All notable changes to `pulse-database-table-info` will be documented in this file.

## 1.8.0 - 2026-12-14

Vereist nu PHP 8.2 of hoger. Getest tegen Laravel 12 en 13 (PHP 8.3/8.4); Laravel 10 en 11 vallen uit de testmatrix. Dev-tooling bijgewerkt naar Pest 3/4 en Larastan 3.

## Unreleased - 2026-12-14

- CI: Laravel 10 and 11 are no longer tested. Composer refuses every release of them because of security advisories, so the test matrix could not install. Tests now run on PHP 8.3 and 8.4 against Laravel 12 and 13.
- CI: all GitHub Actions are pinned to a full commit SHA, which the repository now requires. Before this every workflow failed at startup.
- Dependabot groups its updates per ecosystem into one pull request.
- Development dependencies moved to Pest 3/4, Larastan 3 and Testbench 10/11.

## 1.7.2 - 2025-04-22

Feature: Based on the PR #14 from @adriaanzon I added the precision of the table size to the config file so you can modify that to fit your needs in your projects

## 1.7.1 - 2024-11-04

Fix: Result size being null (reported by @dmitry-buzzwoo)

## 1.7.0 - 2024-06-20

- Using full \\Illuminate\\Support\\Number namespace in blade template (suggested by @sunmingyang)
- Upgraded pulse version to ^1.1
- Added tests

## 1.6.0 - 2024-04-09

Added support for Laravel 11

## 1.5.0 - 2024-01-26

- Added the possibility to ignore databases

## 1.4.5 - 2024-01-26

- Readme and screenshots updated

## 1.4.4 - 2024-01-26

- Typo

## 1.4.3 - 2024-01-26

- Internal refactoring

## 1.4.2 - 2024-01-26

- More replaces

## 1.4.1 - 2024-01-26

- Bugfix renamed view

## 1.4.0 - 2024-01-26

- Renamed package

## 1.3.2 - 2024-01-26

- Fixed bug in view

## 1.3.1 - 2024-01-26

- Bug fixed in the return collection

## 1.3.0 - 2024-01-26

- Added rowcount to the table

## 1.2.0 - 2024-01-26

- Fixed a bug when there is no recording in the system yet

## 1.1.0 - 2024-01-26

- Default sorting set to size

## 1.0.0 - 2024-01-25

- Initial release
