# [fix] Respect ResultStatusMap response object for Ok and Created

| | |
|---|---|
| **Project** | [Ardalis.Result](https://github.com/ardalis/Result) (result pattern library for .NET, with ASP.NET Core integration) |
| **Pull request** | [ardalis/Result#262](https://github.com/ardalis/Result/pull/262) |
| **Type** | `fix` |
| **Stack** | C#, ASP.NET Core |
| **Status** | ✅ Merged |
| **Date** | 2026-11 |
| **Related issue** | [ardalis/Result#234](https://github.com/ardalis/Result/issues/234) |

## Problem

`ResultStatusMap` lets you configure, per status, which HTTP code is returned and what the response body looks like (via a response-object factory). That configuration was honoured for error statuses, but `Ok` and `Created` ignored it: they always returned the raw value, so a custom response shape (for example, a wrapper envelope) never applied to successful responses.

## How I found it

I picked issue #234 and asked the owner, Steve Smith (ardalis), whether he'd accept a PR for it before starting. He approved it.

## The fix

In `ActionResultExtensions.ToActionResult`, `Ok` and `Created` now use the configured response object when one is set, and fall back to the old behaviour otherwise:

```csharp
case ResultStatus.Ok:
    if (resultStatusOptions.GetResponseObject != null)
        return controller.StatusCode(statusCode, resultStatusOptions.GetResponseObject(controller, result));
    ...
case ResultStatus.Created:
    var createdValue = resultStatusOptions.GetResponseObject != null
        ? resultStatusOptions.GetResponseObject(controller, result)
        : result.GetValue();
```

`Created` keeps building the `Location` header exactly as before; only the body changed.

Tests added (xUnit):
- `Ok_UsesConfiguredResponseObject`
- `Ok_ForNonGenericResult_UsesConfiguredResponseObject`
- `Ok_WithoutConfiguredResponseObject_ReturnsValue`
- `Created_UsesConfiguredResponseObject`
- `Created_WithoutConfiguredResponseObject_ReturnsValue`

## Review

The PR waited about six weeks. Steve Smith merged `main` into the branch and merged it on Nov 24; the fix itself went in unchanged.

## What I learned

- **Opt-in behaviour must not change the default.** Every new path is gated on `GetResponseObject != null`, and the "without configured response object" tests prove existing users see no difference.
- **Cover both result shapes.** `Result` (no value) and `Result<T>` take different branches for `Ok`, so each got its own test.
- **Ask before you build.** Getting the owner's approval on the issue first meant the PR was wanted when it landed, even if the review took a while.
