# [fix] Fix launcher crash when selecting an already-exited process

| | |
|---|---|
| **Project** | [Reloaded-II](https://github.com/Reloaded-Project/Reloaded-II) (universal .NET mod loader for games) |
| **Pull request** | [Reloaded-Project/Reloaded-II#960](https://github.com/Reloaded-Project/Reloaded-II/pull/960) |
| **Type** | `fix` |
| **Stack** | C#, .NET, WPF |
| **Status** | ✅ Merged |
| **Date** | 2026-12 |
| **Related issue** | [Reloaded-Project/Reloaded-II#959](https://github.com/Reloaded-Project/Reloaded-II/issues/959) |

## Problem

The launcher lists running game processes. If you clicked a process that had already exited but was still shown in the list, the launcher crashed. Opening the process page sets `Process.EnableRaisingEvents = true` so it can react when the game closes, and .NET throws `InvalidOperationException` when you do that on a process that has already exited.

## How I found it

This was my first open-source contribution. I was looking for a smaller C#/.NET project I actually use, found issue #959, and talked the approach through with the repo owner before opening the PR.

## The fix

Two layers, so the crash is handled whether the process dies before or after the click:

**1. Don't open the page for a process that's already gone** (`ApplicationPage.xaml.cs`):

```csharp
if (HasExitedSafe(process))
    return;

private static bool HasExitedSafe(Process process)
{
    try { return process.HasExited; }
    catch (InvalidOperationException) { return true; }
    catch (System.ComponentModel.Win32Exception) { return false; }
}
```

`HasExited` can itself throw: `InvalidOperationException` when there is no process associated (treated as exited), and `Win32Exception` when access to the process is denied (treated as still running, so the existing flow handles it).

**2. Survive the race where it exits right after the check** (`ReloadedAppViewModel.cs`): the `Exited` handler is attached first, then `EnableRaisingEvents` is set inside a `try`. If that throws, the handler is detached and the launcher goes back to the application summary page instead of crashing.

## Review

Owner wanted only fix, so tests were reverted

## What I learned

- **Check for the state, and still handle the race.** A `HasExited` check alone isn't enough: the process can exit between the check and `EnableRaisingEvents`. You need both the guard and the `try`/`catch`.
- **Read which exceptions a "simple" property can throw.** `Process.HasExited` looks like a plain bool but throws two different exceptions that mean opposite things here.
- **Undo partial setup on failure.** The event handler is attached before the risky call, so it has to be detached again if the call fails.
- **Talk to the maintainer first.** Agreeing on the approach up front made the review straightforward.
