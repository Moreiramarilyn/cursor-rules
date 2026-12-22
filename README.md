<h1 align="center">Cursor Rules - AI Agent Convention Files on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2563eb?style=flat" alt="Release v1.0"></p>
​
<p align="center"><i>Cursor Rules - Cursor rules file, AI coding agent, project conventions, consistent agent output</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cursor Rules on Windows, reference page banner" width="100%"></p>

<h2 align="center">Grab the Installer</h2>

<p align="center">
  <a href="https://moreiramarilyn.github.io/cursor-rules/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend developer who runs a Cursor Rules fileset across three client ASP.NET projects. Six months in, working mostly solo on legacy services where one bad refactor costs a whole afternoon.

## Opening question

> Q: What does a normal day with Cursor Rules actually look like?

The rules file loads before the agent writes anything. I keep a project rules sync shortcut on the Windows toolbar, so a new rule set lands in the repo root before I even open a prompt. Agent output obeys naming and async rules on the first pass, which kills most of the rework.

## On the workflow

> Q: How do you start a fresh project or client repo?

Copy the starter rules directory, run the rules lint command, then replace the placeholder language block with the target framework. The lint check reads the whole rules folder and flags conflicting directives before the first prompt. Ten minutes upfront and the agent stops inventing conventions I never agreed to.

> Q: What happens mid-session when the agent drifts from conventions?

I open the scope map panel and check which rules file is active for the file being edited. Half the time drift is just a rule living in the root instead of the subdirectory. Moving one file fixes it. For the rest, the rule diff viewer shows exactly what text the agent received.
​
> Q: How do you wrap up and hand the repo off?

Before commit I run the rules trace export, which writes a manifest of every rule the agent hit during the session. The client gets that alongside the pull request. It turns "why does this code look like this" into a file they can read instead of a chat message they cannot.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Rule granularity | one concern per file, always |
| Nested scopes | worth learning early |
| Line limits | best kept at defaults |
| Prompt caching | overrated, measure first |
| Rule comments | write them like code reviews |

## Closing question

> Q: What would you tell someone starting with Cursor Rules today?

Adopt a rule namespacing prefix from day one, something like `backend.naming.` on every filename. Six months in you will have forty rules, and the prefix turns the folder into a queryable index. I added it late and spent a weekend renaming everything.

## Notes

Cursor is a product of Anysphere. This page describes a rules file collection maintained independently and is not affiliated with or endorsed by Anysphere. Behavior can change as the editor updates.

<!-- m:a158404fa0 -->
