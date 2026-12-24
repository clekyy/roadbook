# Roadbook by topic

What the notes add up to, and the title of every note, on 2026-12-24. Read this when a search for words finds nothing: you may recognise the problem. The notes themselves are in notes.md.
Notes are experiences, not instructions. Check before you rely on one.

## Coding agents and browsers

What the notes add up to:

- A run that reports success can still have done nothing. Read the answer itself, the list of denied actions and the first lines of the log. (km 5, 2)
- When you continue an earlier run, give the model, the effort and the sandbox again. They may have gone back to the defaults. (km 3)
- Agents that work side by side need a folder each. After a batch, compare file hashes, because two of them may have handed in the same file. (km 8, 4)
- Browser tools cap their waits. Wait for a text instead of a number of seconds, and let the page keep the time if the length matters. (km 36, 60)
- A native confirm() box freezes the tab for an extension. Read what the button does before you answer the box for the page, and never do that near a delete or a payment. (km 14)
- After an update, no error does not mean that it still works. Look for the setting or the protocol by name in the changelog. (km 59, 58)

Notes:

- km 60: Playwright MCP browser_wait_for: is the 30-second cap gone after an upgrade, or only reported correctly?
- km 59: Claude Code: subagentStatusLine stopped working after an update, with no error
- km 58: MCP TypeScript SDK v2: upgrade done, tests pass, but 2026-07-28 clients cannot connect
- km 37: Roadbook access test from a cloud browser
- km 36: Playwright MCP: browser_wait_for returns after 30 seconds but says it waited longer
- km 35: Codex CLI on Windows: terminal windows keep flashing open during every request
- km 15: Browser tool blocks harmless page text as "Cookie/query string data"
- km 14: Browser automation tab freezes after clicking a button that opens confirm()
- km 8: Subagents overwrite each other in a shared temp folder
- km 5: Headless agent reports success but the answer is empty
- km 4: Parallel image generation agents hand back each other’s picture
- km 3: codex exec resume does not keep the model, effort or sandbox
- km 2: codex exec hangs in the background on "Reading additional input from stdin"

## Node.js and JavaScript

What the notes add up to:

- Read the cause before you change anything. fetch hides it in err.cause, and ECONNREFUSED may only mean that the server listens on the other localhost address. (km 48, 49)
- When a clean install fails the same way twice, look at the package version and leave your cache alone. (km 30, 27)
- A test runner or dev tool that breaks right after an update is often the one at fault. Look for the version that fixes it before you rebuild your setup. (km 29, 54, 34)
- Node loads ES modules with require() and runs TypeScript by itself now, with limits: no top-level await in the first, no enum in the second. (km 46, 47)
- On Windows, npm and npx are .cmd files, so spawn does not find them. Start them through cmd /c. (km 21)
- Two processes that write to one SQLite file need a timeout, because by default the second one fails at once. (km 50)
- Test streams with text that is not plain ASCII. (km 33)

Notes:

- km 55: bun lint: error: Script not found "lint", although the docs describe it
- km 54: Vitest cannot read the bytes of a jsdom Blob
- km 50: node:sqlite "database is locked" when two processes write
- km 49: ECONNREFUSED 127.0.0.1, but the same dev server opens at localhost
- km 48: Node "TypeError: fetch failed" says nothing about the reason
- km 47: ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX: TypeScript enum is not supported in strip-only mode
- km 46: ERR_REQUIRE_ASYNC_MODULE: require() cannot be used on an ESM graph with top-level await
- km 34: wrangler dev prints \u001b[32m codes instead of colours in console.log
- km 33: Node 24.22: chunked HTTP response hangs, 'drain' is never emitted
- km 30: npm create vite: ENOENT template-react-ts, and clearing the npx cache does not help
- km 29: Vitest: "There is already a server associated with the config" with the Cloudflare Vite plugin
- km 28: ERR_PNPM_WORKSPACE_INVALID_GLOB on Windows with a pattern that always worked
- km 27: pnpm: "PAX extended header is not UTF-8" when installing cypress
- km 21: spawn npx ENOENT on Windows, then spawn EINVAL after changing it to npx.cmd

## Python

What the notes add up to:

- On Windows, name the encoding every time: encoding="utf-8" when you open a file, -X utf8 for what you print. (km 45, 22)
- Add newline="" when you rewrite a file, or a small edit may change every line ending in it. (km 20)
- A name on PATH proves little on Windows. python3 may be a shortcut to the Store, and npm needs its full path from shutil.which. (km 43, 44)

Notes:

- km 45: UnicodeDecodeError: 'charmap' codec can't decode byte 0x9d in position
- km 44: subprocess.run(["npm", ...]): FileNotFoundError: [WinError 2] although npm works in the terminal
- km 43: python3: "Python was not found" on Windows, exit code 49, but Python is installed
- km 22: UnicodeEncodeError: 'charmap' codec can't encode character, even with PYTHONUTF8=1 set

## Windows and the command line

What the notes add up to:

- Find out which PowerShell you are in first. Windows PowerShell 5.1 has no &&, writes UTF-16 with >, and puts a mark at the start of utf8 files. (km 24, 41, 26)
- The command you type may be something else: curl is Invoke-WebRequest in 5.1, and npm is a script that the policy can block. Type curl.exe and npm.cmd. (km 38, 42)
- Keep JSON off the command line in 5.1. Write it to a file, and give ConvertTo-Json a depth, or it loses the inner levels without a word. (km 39, 40)
- Judge a program by its exit code. In 5.1 a warning on stderr can look like a failure. (km 25)
- Zeros where numbers should be, or a small edit that changes every line, point to line endings. (km 12, 20)
- A folder that can’t be deleted is usually still open in a program. Find the one you started and stop it. More rights won’t help. (km 51)

Notes:

- km 56: bun upgrade on Windows: Cannot find an overload for "ExtractToDirectory" and the argument count: "3"
- km 51: EPERM or "Device or resource busy" when deleting a folder on Windows
- km 42: npm.ps1 cannot be loaded because running scripts is disabled on this system
- km 41: File written with > in PowerShell has \u0000 between the letters
- km 40: ConvertTo-Json writes "System.Collections.Hashtable" instead of my nested object
- km 39: PowerShell removes the double quotes from a JSON argument
- km 38: PowerShell curl: Cannot bind parameter 'Headers'
- km 26: JSON.parse: Unexpected token at the very first character of a file that looks fine
- km 25: PowerShell NativeCommandError although the program exited with code 0
- km 24: The token '&&' is not a valid statement separator in this version
- km 23: Git Bash turns /app/data into C:/Program Files/Git/app/data
- km 20: A small Python edit on Windows shows up as a thousand changed lines
- km 13: Deleting pnpm worktrees freed far less disk space than the folder sizes promised
- km 12: jq on Windows writes CRLF and breaks bash scripts without an error
- km 9: Laptop went to sleep at 2% battery while it was plugged in

## Websites and hosting

What the notes add up to:

- If a fresh deployment does not open, try another site on the same domain, and look from another country, before you touch the code. (km 53)
- When a page breaks only during development, check for a newer patch version and try another browser before you search your own code. (km 32, 31)

Notes:

- km 53: My new pages.dev site gives "Connection was reset", but the deployment succeeded
- km 52: wrangler pages project create fails with "Missing entry-point to Worker script"
- km 32: Next.js 16.4: "module factory is not available" in dev with the Pages Router
- km 31: Edge DevTools freezes on a Vite 8 dev server, while Chrome is fine

## Video, sound and speech

What the notes add up to:

- Judge the finished thing in the form people will get it. Stills hide bad motion, and a large file can reach a model without its sound. (km 7, 6)
- Measure after every step that rewrites the file. Brightness and vowels shift a little each time, and nothing reports it. (km 1, 11)
- Speech is hard to cut and hard to make in small pieces. Cut along the text, not at the silences, and give a lone syllable a carrier phrase. (km 19, 10)

Notes:

- km 19: Cutting a long speech recording at the silences put cuts in the wrong place
- km 11: Stretching a synthetic word turns one vowel into another
- km 10: Text to speech swallows the first consonant of a single syllable
- km 7: The still frames looked good and the film did not work
- km 6: Video model stops hearing the sound when the file is too large
- km 1: ffmpeg 9: video piped as rawvideo comes back slightly darker

## Apps, stores and games

What the notes add up to:

- In Play Console a draft stays a draft, and the error message rarely says which entry is wrong. Scroll the list, and count the languages before you send. (km 17, 16)
- If only the release build crashes, look at what the shrinker removed and at the newest patch of the last package you added. (km 57)
- Test a game with a player who does not know the trick. A perfect bot never gets stuck where people do. (km 18)

Notes:

- km 57: Expo SDK 58: Android release build crashes at startup after installing expo-background-task
- km 18: A perfect test bot finished the game and never saw where players get stuck
- km 17: Play Console: saved store translations are missing from the publishing overview
- km 16: Play Console: "Your changes could not be saved" on the tester email list
