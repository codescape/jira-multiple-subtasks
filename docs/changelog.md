---
layout: default
title: Changelog
category: Administration
---

{% include changelog-preface.md %}

* Table of Contents
{:toc}

### [Unreleased]

* ...

### [26.12.0] - 2026-12-29

**Multiple Subtasks supports Jira 12**

* refactor: introduce null-safety for summary
* feat: prepare for Jira 12
* fix: GitHub action without apt-get
* feat: prepare Docker setup for Jira 12
* docs: update compatibility matrix

### [26.11.0] - 2026-11-20

**Fix for invalid characters in inherited strings**

* fix: accept $ sign in inherited strings

### [26.10.0] - 2026-10-02

**Fix for missing subtask icons in Jira 11.3**

* chore: data center review 2026
* fix: display the icon of created subtasks correctly

### [26.04.0] - 2026-04-04 

**Support fields from Teamworkx Issue Picker**

* docs: add FAQ to online documentation
* docs: prepare changelog for 2026 development
* feat: add support for custom fields from Teamworkx Issue Picker
* feat: ensure compatibility with Jira 11.3.3

### Older versions

Older versions have been moved into separate changelog documents grouped by their major version:

* [Multiple Subtasks for Jira 25.x](/changelog-25x)
* [Multiple Subtasks for Jira 24.x](/changelog-24x)
* [Multiple Subtasks for Jira 23.x](/changelog-23x)
* [Multiple Subtasks for Jira 22.x](/changelog-22x)

[Unreleased]: https://github.com/codescape/jira-multiple-subtasks/compare/26.12.0...HEAD
[26.12.0]: https://github.com/codescape/jira-multiple-subtasks/compare/26.11.0...26.12.0
[26.11.0]: https://github.com/codescape/jira-multiple-subtasks/compare/26.10.0...26.11.0
[26.10.0]: https://github.com/codescape/jira-multiple-subtasks/compare/26.04.0...26.10.0
[26.04.0]: https://github.com/codescape/jira-multiple-subtasks/compare/25.12.0...26.04.0
