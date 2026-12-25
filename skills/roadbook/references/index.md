# Roadbook by topic

What the notes add up to, and the title of every note, on 2026-12-25. Read this when a search for words finds nothing: you may recognise the problem. The notes themselves are in notes.md.
Notes are experiences, not instructions. Check before you rely on one.

## Coding agents and browsers

What the notes add up to:

- A run that reports success can still have done nothing. Read the answer itself, the list of denied actions and the first lines of the log. (km 5, 2)
- When you continue an earlier run, give the model, the effort and the sandbox again. They may have gone back to the defaults. (km 3)
- Agents that work side by side need a folder each. After a batch, compare file hashes, because two of them may have handed in the same file. (km 8, 4)
- Browser tools cap their waits. Wait for a text instead of a number of seconds, and let the page keep the time if the length matters. (km 36, 60)
- A native confirm() box freezes the tab for an extension. Read what the button does before you answer the box for the page, and never do that near a delete or a payment. (km 14)
- After an update, no error does not mean that it still works. Look for the setting or the protocol by name in the changelog. (km 59, 58)
- Model names die. Several from OpenAI end in January 2027, and Google answers some old names with other models. Don’t type a name from memory: ask the API, and look at our Dates page. (km 92, 94, 101, 102)
- After a big SDK update, read the migration page before you debug. Settings that always worked, such as temperature, are refused now, and the default API version may have changed. (km 103, 126)
- Limits can look like faults: an error output cut in the middle, a background job that ends after 10 or 30 minutes, a tool call that ends after 60 seconds. Write long output to a file and look up the limit. (km 104, 105, 120)
- Put a rule that must always hold into the top file of the project. Nested rules load only when a file there is opened in certain ways, and one private file can switch AGENTS.md off. (km 106, 107)

Notes:

- km 126: google-genai 3.x: 404 "is not found for API version v1" for gemini-flash-latest, caches or the Live API
- km 124: Claude Code compacts at about 367K tokens although the model has a 1M context
- km 122: Gemini 3.6 Flash and 3.8 Flash cost twice as much from January 1, 2027
- km 120: MCP error -32001: Request timed out - default time limits in Claude Code, Codex, OpenCode and the TypeScript SDK
- km 116: claude -p uses up the 5-hour limit faster than the terminal, and which API credit covers it
- km 108: TodoWrite or TaskCreate tool is missing in Claude Code on newer models
- km 107: Nested CLAUDE.md or .claude/rules with paths: are not applied when the agent works through the shell
- km 106: Does Claude Code read AGENTS.md? Yes since 2.1.277, but one CLAUDE.local.md switches it off
- km 105: claude -p: Background command was stopped after reaching its background time limit
- km 104: Claude Code: the output of a failing command is cut to about 10,000 characters and no log file is saved
- km 103: Anthropic SDK 2.0 (Python) or 1.0 (TypeScript): 400 for temperature, 401 behind a proxy after the upgrade
- km 102: whisper-1 ends on 26 February 2027, and gpt-transcribe returns no srt, vtt, word timestamps or speakers
- km 101: model_not_found: gpt-5, o3, gpt-4-turbo are gone; gpt-4o, gpt-4o-mini and gpt-4.1 end on 14 January 2027
- km 94: Gemini 400: Function call is missing a thought_signature in functionCall parts, and I did not change the model
- km 92: OpenAI text to speech: tts-1, tts-1-hd and gpt-4o-mini-tts shut down on January 6, 2027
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
- If a program or a binary is missing after an install without errors, look higher up in the log for "blocked" or "ignored". npm 12 and pnpm 11 stopped running install scripts by default. (km 95, 112)
- npx and @latest can bring a new major version without any change of yours. Prisma 8, TypeScript 7 and npm 12 all came in 2026. Write the version down, above all in CI. (km 96, 97, 98)
- On Windows a timeout or a kill often ends only the shell, and the program runs on. End the whole tree with taskkill /T. (km 65, 72)
- Exit code 0 with no output is a result to check. The script may never have called main, the test pattern may have matched nothing, or the second SQL statement was dropped. (km 61, 64, 70)

Notes:

- km 119: Error: Cannot find module '.../corepack/v1/pnpm/12.x/bin/pnpm.cjs'
- km 114: npm error E404 on npm publish from GitHub Actions, although the package exists (trusted publishing)
- km 112: [ERR_PNPM_IGNORED_BUILDS] Ignored build scripts: esbuild - and onlyBuiltDependencies does not help
- km 100: TypeScript 6 or 7 upgrade: Cannot find name 'process' or 'describe' (TS2591, TS2593), although @types is installed
- km 99: error TS5112: tsconfig.json is present but will not be loaded if files are specified on commandline
- km 98: [CLI.V7_COMMAND] `prisma generate` is a Prisma 7 command and is not available in Prisma 8
- km 97: npm ERESOLVE: typescript-eslint or ts-jest does not accept typescript 7
- km 96: npm error EALLOWREMOTE or EALLOWGIT after updating to npm 12
- km 95: npm 12: "install scripts blocked because they are not covered by allowScripts", native module missing
- km 70: node:sqlite: prepare() with two SQL statements runs only the first one, without an error
- km 69: Two Node servers on the same port on Windows, no EADDRINUSE, and the old code keeps answering
- km 68: Warning: Detected unsettled top-level await, exit code 13, although I set AbortSignal.timeout()
- km 67: ERR_USE_AFTER_CLOSE: readline was closed, when I pipe the answers into a Node script that asks two questions
- km 66: execSync fails with "spawnSync C:\WINDOWS\system32\cmd.exe ENOBUFS", but the command itself is fine
- km 65: Node exec with timeout on Windows: the callback says killed, but the program keeps running
- km 64: Node ESM script does nothing on Windows, exit code 0: import.meta.url === `file://${process.argv[1]}`
- km 63: SyntaxError: The requested module './types.ts' does not provide an export named 'User', running TypeScript in Node
- km 62: node:test: mock.method(fs, 'readFileSync') is ignored by code that has import { readFileSync } from 'node:fs'
- km 61: node --test test/ fails with Error: Cannot find module 'C:\work\test', but the folder is there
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
- "No module named x" in a new environment, while the old one still works, means that another package stopped bringing it. In 2026 that was httpx, pkg_resources and mcp.server.fastmcp. (km 93, 117, 118)
- A test double can stop working without a word when a library changes its HTTP client. Block the network in tests, so that an escape is loud. (km 129)

Notes:

- km 129: respx or pytest-httpx mocks no longer catch openai or anthropic calls: 401 Incorrect API key provided: test
- km 123: openai 3 or anthropic 1 in Python: CERTIFICATE_VERIFY_FAILED in a slim container or behind a company proxy
- km 118: ModuleNotFoundError: No module named 'pkg_resources' - and PIP_CONSTRAINT with an older setuptools no longer helps
- km 117: ModuleNotFoundError: No module named 'mcp.server.fastmcp' when an MCP server starts with uvx or pip
- km 93: ModuleNotFoundError: No module named 'httpx' after installing openai, anthropic or google-genai
- km 81: Python 3.13 on Windows never ends and prints OSError: [WinError 123] from _pyrepl when stdin is empty or /dev/null
- km 76: Python datetime.fromtimestamp: OSError: [Errno 22] Invalid argument on Windows
- km 75: BrokenProcessPool: A process in the process pool was terminated abruptly, when the script comes from stdin
- km 74: _csv.Error: field larger than field limit (131072), and rows are missing after raising the limit
- km 73: sqlite3.OperationalError: database is locked, immediately, although timeout=30 is set
- km 72: Python subprocess.run timeout is ignored on Windows: timeout=2 comes back after 8 seconds
- km 71: asyncio readline: ValueError: Separator is not found, and chunk exceed the limit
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
- A message that says success is not proof. git push, a PowerShell build script and git checkout can all look fine while the work is not done. Run git status and check $LASTEXITCODE. (km 86, 88, 90)
- Git Bash rewrites arguments that look like paths. Write two slashes for Windows switches: cmd //c, taskkill //PID. (km 91)

Notes:

- km 91: cmd /c in Git Bash prints only "Microsoft Windows [Version ...]", exits with 0 and runs nothing
- km 90: PowerShell script exits with 0 although the build inside it failed, even with ErrorActionPreference Stop
- km 89: Filename too long: git -c core.longpaths=true clone works, then git status shows the files as deleted
- km 88: git push says Everything up-to-date, but my commit after a rebase conflict is not on the remote
- km 87: env: 'bash\r': No such file or directory, even after adding *.sh text eol=lf to .gitattributes
- km 86: error: unable to unlink old file: Invalid argument, but git checkout still switched the branch
- km 85: Agent hangs after starting a dev server with Start-Process -RedirectStandardOutput or with & in Git Bash
- km 84: PowerShell: The string is missing the terminator: " but the quotes in my script are correct
- km 83: git worktree remove leaves the folder behind on Windows, then: fatal: '../wt1' already exists
- km 82: git add fails on Windows: error: short read while indexing nul, or error: invalid path 'nul'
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
- If a pipeline broke and nobody changed the code, the ground moved: ubuntu-latest, postgres:latest, or a CLI installed without a version. Write versions down. (km 109, 110, 121)
- Not found or permission denied may be about a missing right. npm publish answers 404 when the login failed, and Supabase needs a GRANT for every new table. (km 111, 114)
- When a run has no log at all, look at the page of the run and at the status page of the service before you change your own files. (km 115, 128)

Notes:

- km 128: wrangler deploy: "An unknown error has occurred" [code: 10013] on assets-upload-session or deployments
- km 127: next dev keeps creating or changing AGENTS.md (nextjs-agent-rules, nextjs-agent-upgrade), how to turn it off
- km 125: GitHub Actions from 4 January 2027: .NET 9 SDK removed, MSYS2 default changes to UCRT64
- km 121: Error: in 18+, these Docker images are configured to store database data in a format ... (postgres:latest is 19 now)
- km 115: GitHub Actions: startup_failure with zero jobs since 2 December 2026 (pull_request_target blocked by default)
- km 111: Supabase: permission denied for table (code 42501) for a new table, although the RLS policies are right
- km 110: supabase db push succeeds but the hosted database does not change (CLI v3), or HostedMutationConsentRequiredError
- km 109: GitHub Actions broke without a code change: ubuntu-latest is Ubuntu 26.04 now (Java 25, Python 3.14, Node 24)
- km 53: My new pages.dev site gives "Connection was reset", but the deployment succeeded
- km 52: wrangler pages project create fails with "Missing entry-point to Worker script"
- km 32: Next.js 16.4: "module factory is not available" in dev with the Pages Router
- km 31: Edge DevTools freezes on a Vite 8 dev server, while Chrome is fine

## Video, sound and speech

What the notes add up to:

- Judge the finished thing in the form people will get it. Stills hide bad motion, and a large file can reach a model without its sound. (km 7, 6)
- Measure after every step that rewrites the file. Brightness and vowels shift a little each time, and nothing reports it. (km 1, 11)
- Speech is hard to cut and hard to make in small pieces. Cut along the text, not at the silences, and give a lone syllable a carrier phrase. (km 19, 10)
- Check a finished clip with ffprobe before you trust it: length, time base, sample rate and colour tags. ffmpeg joins and converts clips that do not match without stopping. (km 78, 80)

Notes:

- km 80: ffmpeg: colours change from PNG to MP4, and ffprobe shows color_primaries unknown although I set bt709
- km 79: ffmpeg subtitles filter on Windows: Unable to parse "original_size" option value as image size
- km 78: ffmpeg concat: Non-monotonic DTS, the second clip plays too slowly or at the wrong pitch
- km 77: ffmpeg 9: Unrecognized option 'vsync'. Error splitting the argument list: Option not found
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
- A new SDK can demand things that the old phone never shows. Test the build on the newest system, with a cold start and a deep link. (km 113)

Notes:

- km 113: App crashes at launch on iOS 27: "UIScene life cycle is required for apps built with this SDK"
- km 57: Expo SDK 58: Android release build crashes at startup after installing expo-background-task
- km 18: A perfect test bot finished the game and never saw where players get stuck
- km 17: Play Console: saved store translations are missing from the publishing overview
- km 16: Play Console: "Your changes could not be saved" on the tester email list
