# Remote Device Operations

## Work the device remotely first

- Inventory the remote routes before asking for any physical step. Check the native device commands, the vendor API, ADB or SSH access, file push and pull, and screenshot capture with remote input, in that order of reliability.

- Treat a route you have already proven in the same session as still available. Do not hand back an install, a settings toggle, or a reboot that a proven push, shell, or screenshot driving route can do.

- Drive the on-screen interface yourself from screenshots when a setting has no API or shell route. Capture the screen, act, and capture again to confirm the new state before moving on.

- Ask for a physical step only after the remote routes are tested and named as failed, and then ask for the smallest single step. Never ask the user to unplug and replug, install an app by hand, or hunt through settings while a remote route exists or remains untested.

- State plainly which step is physically impossible to do remotely, such as pressing a hardware button whose path differs from synthetic input, and keep every other step on your side.

## Verify each layer separately

- Verify reachability, installation, permission, service binding, the in-app toggle, and the end-to-end result as separate checks. Any one of them passing does not prove the next one works.

- Test the exact path the user will use. Synthetic key events and API calls can bypass the accessibility service, launcher, or permission layer that a physical button or remote press goes through, so a synthetic pass is not a working feature.

- Read a command success message, a fresh uptime value, or a reconnect as a signal to check, not as proof of a reboot or a fix. Sleep, wake, and process restart can produce the same signals.

- Trust the user screen over an indirect signal when they conflict. Stop arguing from the log, name what the signal may actually mean, and recheck the rendered state by screenshot or a direct state read.

- Confirm a reboot or a settings change from the rendered screen and a state value that only the real event changes, and report which check proved it.

## Keep the whole queue moving

- Keep an explicit list of every open request in a multi-step device session, with its state, and update it as each item finishes, blocks, or changes.

- Start independent items in parallel instead of reporting them as next. A status message that names pending work without starting it is a stall, and the user should never have to repeat an earlier request to restart it.

- Report status only from a live check made for that message. Name what is verified, what is still running, and what is blocked with its blocker, instead of repeating the last summary.

- Verify a backup or export by the finished file itself, such as its presence, size, and a read back of its contents, before calling it done. A started backup is not a finished one.

- End a turn with pending items only when each one is running, scheduled, or blocked on a named input. Say which of those applies to each item.

## Prove the backup before any clear or reset

- Treat cache clear, data clear, reset, and uninstall as destructive until proven otherwise on that device. A label that says cache only does not prove app data, settings, or logins survive.

- Inventory what the clear can touch before running it. List the affected apps, their settings, backups, and signed in state, and name what will be lost if the clear reaches further than its label.

- Verify a restorable backup exists before the clear, at the exact path the app restores from, with a finished file you have read back. A backup feature, a started backup, or a file in the wrong folder is not a restore path.

- Stop when no verified backup or restore path exists and get one first, or get the user to explicitly accept the named loss. Never report data untouched from the clear label alone.

- Check every affected app after the clear, including its settings and signed in state, before reporting the result. Test the path a household member would use, such as the physical home button, not only your synthetic route.

## Replicate a configuration exactly

- Inventory every visible element of the source before changing the target. Cover colors, labels and where they sit, dynamic values, session or background shading, line values, and clutter that should not carry over.

- Read exact values from the source native controls first, such as a color picker, settings panel, export, or config file. Do not sample a downloaded image or screenshot when the source can state the exact value.

- Prefer a native import, export, template, API, or config route over screenshot driving a desktop app. When desktop driving fails repeatedly, on clipboard, downloads, or refused input, switch route instead of looping the same clicks.

- Compare source and target side by side from rendered screenshots and list every remaining gap before calling the replica done. Never call it verified, final, or identical while a named element still differs.

- Save over the same template or profile the user named instead of leaving a second copy, and verify exactly one remains. Remove fake, duplicate, or clutter elements the user rejects instead of layering over them.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a wired or local network route over a cloud relay when the device offers both, because local access keeps working when the vendor cloud or the account session drops.

- Check the vendor documentation for a documented remote management or developer mode before building a screenshot driving workaround, and keep the workaround labeled as one when you use it.
