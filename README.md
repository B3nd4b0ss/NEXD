<div align="center">

<img src="assets/logo.svg" width="96" height="96" alt="">

<h1>NEXD</h1>

<p>
<b>One desktop app for all your projects.</b><br>
Start their dev servers, commit and pull, run Docker and databases,<br>
and keep the tools they need up to date. For Windows and Linux, with an app for your Android phone.
</p>

<p>
<a href="https://github.com/B3nd4b0ss/NEXD/releases"><img src="https://img.shields.io/github/v/release/B3nd4b0ss/NEXD?include_prereleases&sort=date&display_name=release&label=latest&style=flat-square&color=6b5cf6" alt="Latest version"></a>
<a href="https://github.com/B3nd4b0ss/NEXD/releases"><img src="https://img.shields.io/github/downloads/B3nd4b0ss/NEXD/total?style=flat-square&color=2f6fd6&label=downloads" alt="Downloads"></a>
<img src="https://img.shields.io/badge/Windows%20%C2%B7%20Linux-555?style=flat-square" alt="Windows and Linux">
</p>

<p>
<a href="https://github.com/B3nd4b0ss/NEXD/releases/download/v0.0.6-beta/NEXD-0.0.6-beta-windows-setup.exe"><img src=".github/readme/download-windows.svg" height="56" alt="Download NEXD 0.0.6-beta for Windows"></a>&nbsp;&nbsp;
<a href="https://github.com/B3nd4b0ss/NEXD/releases/download/v0.0.6-beta/NEXD-0.0.6-beta-linux-x64.tar.gz"><img src=".github/readme/download-linux.svg" height="56" alt="Download NEXD 0.0.6-beta for Linux"></a>&nbsp;&nbsp;
<a href="https://github.com/B3nd4b0ss/NEXD/releases/download/v0.0.6-beta/NEXD-0.0.6-beta-android-arm64.apk"><img src=".github/readme/download-android.svg" height="56" alt="Download NEXD 0.0.6-beta for Android"></a>
</p>

<p><sub>Version <b>0.0.6-beta</b> (beta), 20 December 2026 &nbsp;·&nbsp; <a href="https://github.com/B3nd4b0ss/NEXD/releases/tag/v0.0.6-beta">Release notes</a> &nbsp;·&nbsp; <a href="https://github.com/B3nd4b0ss/NEXD/releases">All versions</a> &nbsp;·&nbsp; <a href="https://github.com/B3nd4b0ss/NEXD/releases/download/v0.0.6-beta/SHA256SUMS.txt">Checksums</a></sub></p>

</div>

<p align="center">
<picture>
<source media="(prefers-color-scheme: light)" srcset="screenshots/overview-light.png">
<img src="screenshots/overview.png" alt="NEXD's overview: what runs, what needs attention, the containers and the projects edited last" width="900">
</picture>
</p>

<br>

NEXD finds the projects in your workspace folders and knows what each one is: a Node.js app, Spring Boot, .NET, Python, Go, a Docker compose stack, or several of them linked together. You get one place for what you otherwise do in a handful of terminals.

<table>
<tr>
<td width="50%" valign="top">

### Run

Dev servers and scripts in their own terminals, with the address to open, groups that start an API before its frontend, and processes that restart when they crash or go on when NEXD quits.

</td>
<td width="50%" valign="top">

### Git

The everyday without the command line: changes and commits, branches, merges, tags, cherry-picks, stashes, blame, and getting out of a merge that stopped on conflicts. Pull requests on GitHub, GitLab, Gitea, Forgejo and Bitbucket, and GitHub Actions.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Docker

Containers and compose stacks per project, dev containers, and new containers from an image or a Dockerfile.

</td>
<td width="50%" valign="top">

### Databases

PostgreSQL, MySQL, MariaDB, MongoDB, Redis and SQLite, in Docker or on a server you connect. Browse and edit data, back up and restore, CSV in and out, migrations, and the connection wired into Spring Boot, ASP.NET Core or Django.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Tools

Which JDK, Node.js, Python, Maven or Gradle a project uses, installing the ones that are missing, and the default version on your PATH.

</td>
<td width="50%" valign="top">

### Environment

Environment variables per project, in profiles, with secrets in the system keychain instead of a file.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Tickets and notes

Tickets, notes and saved commands per project, kept on your computer.

</td>
<td width="50%" valign="top">

### Web servers

Nginx and Apache, the system's, in Docker or NEXD's own: sites from a form, HTTPS with a local certificate or Let's Encrypt, a project served at `name.localhost`, and their logs.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Yours alone

Nothing leaves your computer except what you ask for, like pushing to Git. Tokens and passwords stay in the system keychain, never in a file.

</td>
</tr>
</table>

## What it looks like

<table>
<tr>
<td width="50%" valign="top"><img src="screenshots/projects.png" alt="The projects, each with its languages, its Git status and a button that starts it"><br><sub><b>Projects</b>: what each one is, its Git status, and one button to start it</sub></td>
<td width="50%" valign="top"><img src="screenshots/run.png" alt="A dev server's output next to the project's scripts"><br><sub><b>Run</b>: a project's scripts, and the dev server in its own terminal</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screenshots/git.png" alt="The changed files and the diff of one, with a tick for each part"><br><sub><b>Git</b>: changes, down to the part of a file that goes into the commit</sub></td>
<td width="50%" valign="top"><img src="screenshots/git-history.png" alt="The history of a branch"><br><sub><b>History</b>: commits and branches</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screenshots/docker.png" alt="Containers, grouped by compose project, with CPU and memory"><br><sub><b>Docker</b>: containers and compose stacks</sub></td>
<td width="50%" valign="top"><img src="screenshots/databases.png" alt="A PostgreSQL database with its connection, tables and a query"><br><sub><b>Databases</b>: the connection, the tables and a query</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screenshots/webservers.png" alt="An Nginx server with its sites"><br><sub><b>Web servers</b>: Nginx and Apache, their sites and what they do right now</sub></td>
<td width="50%" valign="top"><img src="screenshots/tickets.png" alt="Tickets of all projects, one of them open"><br><sub><b>Tickets</b>: bugs, features and tasks of all projects</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screenshots/tools.png" alt="The installed languages and tools with their versions"><br><sub><b>Tools</b>: what is installed, in which version, and what is missing</sub></td>
<td width="50%" valign="top"><img src="screenshots/new-project.png" alt="The page that makes a new project"><br><sub><b>New project</b>: from a template, a repository or a folder</sub></td>
</tr>
</table>

## Install

Download the build for your system with the buttons at the top, or from the [releases](https://github.com/B3nd4b0ss/NEXD/releases).

**Windows 10 and 11.** Run `NEXD-0.0.6-beta-windows-setup.exe`. It installs for your user only (no administrator rights) in `%LOCALAPPDATA%\Programs\NEXD`. The builds are not code-signed yet, so SmartScreen asks once: **More info → Run anyway**.

**Linux (x64, Ubuntu 22.04 or newer).** Unpack `NEXD-0.0.6-beta-linux-x64.tar.gz` where you want to keep it and run `./install-launcher.sh` once, which adds NEXD to the application menu. On Debian and Ubuntu it needs:

```bash
sudo apt install libgtk-3-0 libayatana-appindicator3-1 libsecret-tools libglib2.0-bin xdg-utils
```

**Android phone (Android 11 or newer), the app for NEXD on your computer.** Download `NEXD-0.0.6-beta-android-arm64.apk` on the phone (`-android-arm.apk` for an older phone) and open it; Android asks once whether your browser may install apps. Then in NEXD on the computer: **Settings → Remote access**, switch it on and **Pair a phone**, and scan the code with the app. The phone talks to your computer and nothing else: no account, no server in between.

**macOS.** Not supported.

NEXD needs Git, and for the rest whatever your projects use (Node.js, a JDK, Docker…): its Tools page shows what is missing and installs it.

## Updates

NEXD looks for a new release when it starts and every six hours, and installs it when you say so. The phone app does the same, and installs updates by itself once you allowed it to (Android asks the first time). Every release is signed: NEXD checks the signature and the checksum of what it downloads, and refuses anything that does not match. **Settings → Updates → Betas too** gets you the versions before a release.

## What's new

<details open>
<summary><b>0.0.6-beta</b> &nbsp;·&nbsp; 20 December 2026 &nbsp;·&nbsp; beta</summary>

- Projects: a folder shown as one project (such as `Schule`) also shows the folders inside it that are no programming project: a school module with only documents, or cloud-init files. They stand next to the projects of the same folder, marked "Folder", and open like a project. "Show the folders that are not projects too", on the folder's Projects tab and for each folder under Settings → Folders with projects, switches it; it is on for folders shown as one, off for those whose projects are shown separately. The phone app shows them too.
- Phone app: a long press on a command also switches "Restart when it crashes", "Keep running when NEXD quits" and "Start with NEXD" ("Control"). With "Shell", the line in "Run a command" can be saved as a command of the project, and a saved one deleted.
- Phone app: a run's output can be searched, and fills the screen when the phone is turned sideways.
- Phone app: ports you add for a project on the computer (its Settings tab → "Ports for the phone"), such as a database tool in a container, open on the phone like the websites its runs serve. They can only be added on the computer, and stay out of the settings export.
- Web servers: a server's head shows the errors of its last hour (errors in its logs, requests that failed with a 5xx; a page that is not there does not count) and the certificates that run out within three weeks. Where its configuration has nginx's `stub_status` or Apache's `server-status` (Debian and Ubuntu switch that on), it also shows what the server does right now: connections or busy workers, and requests a second.
- Web servers: a path of a site ("Other paths") can serve a folder of its own, such as `/docs`, next to paths that are passed on. With Apache the longest path that fits a request now takes it, whatever the order in the form, as with nginx.
- Web servers on Linux: a site's form says when the server's user cannot read the site's folder (home folders are closed to others since Ubuntu 21.04, which ends in "403 Forbidden"), and "Let it read" gives that user alone what is missing, with `setfacl`, shown before it runs. Where SELinux is on (Fedora, RHEL and their like), it says the commands a reverse proxy or a folder outside `/var/www` needs.
- Web servers: "Errors only" also finds the errors in an access log written as JSON.
- Web servers: "Show connections and requests" adds a status page to a server whose configuration has none: a file of its own, on a port from 8099 up that answers this computer only. "Remove the status page" takes it out again. Not for a server in Docker.
- Web servers: a site can have further names ("Further names" in its form), such as `www.example.com` next to `example.com`. Its certificate is for all of them, a local one as well as Let's Encrypt's, and a name added later gets a new certificate; the names that need it go into the hosts file.
- Phone app: a ticket's description is shown as Markdown, as on the computer. Links open in the phone's browser; pictures in it are not loaded, only named.
- Linux: on a screen at 200%, the window opened at half its size (Settings → "Window opens" → as a window).
- Web servers on Linux: NEXD's own Nginx starts on Ubuntu 22.04 and Debian also when the system's Nginx has modules switched on, which Ubuntu 22.04's has from the start.
- Web servers on Linux: the logs of a stopped server in Docker are kept from growing too, as those of a running one.
- Tools: the version of Debian's and Ubuntu's Maven is shown without stray characters.
- Tickets, on the computer and in the phone app: the boxes of a task list (`- [ ]`) can be seen in the dark theme.

<sub><a href="https://github.com/B3nd4b0ss/NEXD/releases/tag/v0.0.6-beta">Downloads and checksums of 0.0.6-beta</a></sub>
</details>

<details>
<summary><b>0.0.5-beta</b> &nbsp;·&nbsp; 7 December 2026 &nbsp;·&nbsp; beta</summary>

- Remote access and NEXD's phone app (Android, new): Settings → Remote access lets a phone connect to this computer, off unless you switch it on. A phone is paired once with a QR code and a password, and logs in with a key of its own and your fingerprint after that; it shows the projects, what runs and its output as it comes, each project's Git status and the containers. A phone set to "Control" (Settings → Remote access) also starts and stops projects, commands, run groups and maintenance tasks, types into a run, and opens the websites runs serve, carried through its connection to the phone's own `localhost`; the app tells about crashes, finished tasks and websites that are up, also while it is closed if it stays connected. Git works from the phone too: diffs, history, branches and pull requests with their checks, and with "Control" commit, push, pull, branches, stash and the ways out of a conflict; files that may hold secrets (`.env`, keys) never go to the phone. Docker and ports too: containers with their live logs, start, stop and restart, compose projects up and down, a project's databases, and what listens on which port, with freeing one. The app is in every release (Settings → Remote access → "Get the phone app"), and keeps itself up to date: it installs an update only when it is signed with NEXD's release key. No account and no server in between: the phone reaches the computer on the same network or through your own VPN. The app is built from `mobile/` (see the README).
- Remote access away from home: Settings → Remote access listens on every address ticked there, such as the local network's and a VPN's (WireGuard, Headscale or Tailscale, which NEXD marks as "VPN"). The phone learns them all, tries them at once and takes the first that answers, so it finds the computer at home and away, and a session goes on from one network to the other. The README says how to set up WireGuard or Headscale for it.
- NEXD on a server without a screen: `nexd --headless` starts it without a window or tray, with the phone app as the way in, and the Linux bundle has a systemd service for it (`nexd-headless.service`). Files in `~/.nexd` do what Settings does with a window: switch remote access on with its password and addresses, hand out a pairing code with a QR code for the terminal, set a phone's level, remove a phone, and set where projects are. The phones still hear of failed checks of your pull requests.
- Phone app: a project's tickets, with their descriptions, labels, linked issues and pictures; with "Control" new tickets, a change of status, kind or priority with one tap, and deleting one. A linked issue follows, as when the ticket is changed in NEXD.
- Phone app: a new level, "Shell", which Settings → Remote access asks about before it gives it to a phone. Such a phone runs any command line in a project's folder, and opens terminals there (any shell on Windows, WSL included), sized to the phone's screen, with Esc, Tab, Ctrl and the arrows above its keyboard. They belong to the phone's session and end with it, and Settings → Remote access shows how many each phone has open.
- Web servers (new page, next to Databases): Nginx and Apache on this computer, with how each runs, its version, ports, sites and logs. On Linux the system's server, run by systemd: start, stop, restart, reload (running requests finish first) and start at boot, with root asked for by the system's own password dialog (pkexec), never by NEXD. On Windows Apache as a Windows service (and Apache without one can become one), and nginx, which has none, as a process that NEXD starts and that goes on when NEXD quits, started again with NEXD if you like. Apache without a service runs that way too, and is reloaded and stopped through the events its main process waits for: `httpd -k restart` and `-k shutdown` only reach a service, and without one say "No installed service named "Apache2.4"". Servers of XAMPP, WampServer, Laragon, Scoop and Chocolatey are found where those put them, and can be left alone. Before a start, a restart or a reload the server's own test checks the configuration (`nginx -t`, `apachectl configtest`): one that fails it is never loaded, and the page says why in the server's words. What needs root or administrator rights is shown in full first (Settings → Administrator rights). The error and access logs that the configuration names, systemd's journal, and the output of what NEXD runs are there live, with search and "Errors only".
- Web servers: installing them. On Windows nginx from nginx.org (its PGP signature checked with nginx's own keys, built into NEXD) and Apache from Apache Lounge (its SHA-256 checked, and the Visual C++ runtime it needs brought by winget), into folders that keep their names, so an update ("Update to …" on the page) keeps the configuration, pages and logs. On Linux the distribution's package (apt, dnf, pacman, zypper), the commands shown first.
- Web servers: sites. New ones in a form (files, with a single-page app's fallback; PHP through PHP-FPM, or php-cgi that NEXD keeps running on Windows; a reverse proxy with WebSockets; a redirect), changed in it again, switched off and on (Debian's sites-enabled, or the file renamed `.off`), deleted. Every change, also a file saved in the editor, is tested with the server's own test and read by the server; when either refuses it, every file goes back and the page shows the server's message with the line. On Linux all of it is one script run as root, shown first. A history keeps each change, and each one made by hand, with what it changed and a way back.
- Web servers with projects: "Serve with Nginx" or "Serve with Apache" on a project's Overview makes a site from what the project is (its `public/` folder for PHP, `dist/` or `build/` for a built frontend, a folder with an `index.html` as it is, otherwise a proxy to its dev server, on the port it sets or its framework's), at `<name>.localhost`, shown in the site form before anything is written. A linked project gets one address: its frontend at `/` and its backend at the path the frontend's dev server passes on (`/api`, read from `vite.config` or Angular's `proxy.conf.json`, with the path taken off where it does that), so there is no CORS to set up. Any site can pass paths elsewhere like that ("Other paths" in the form). The site's address shows on the project's card and page, the project's ▶ and run groups start its server when that needs no rights, a site follows its dev server when that answers on another port (or the page offers the change, where it needs rights), and hiding a project switches its sites off.
- Web servers: HTTPS (the HTTPS tab of a site's form). A local certificate for names such as `shop.localhost` comes from a certificate authority NEXD makes on this computer, as mkcert does; "Trust it" puts that authority into your Windows certificates (Windows asks once; for every user of the computer with administrator rights), or on Linux into the system's trust store and the stores of Firefox and Chrome, and takes it out again. A public name gets its certificate from Let's Encrypt, through a client of NEXD's own on Linux and Windows alike: Let's Encrypt checks the site over HTTP on port 80, which passes the check to NEXD, and until then the site has a placeholder. Certificates of your own work too: NEXD checks that the key belongs to the certificate and that it is for the site's name. With them: HTTP to HTTPS, HSTS, modern or compatible protocols, HTTP/2, and HTTP/3 where nginx was built with it. NEXD renews its own certificates and Let's Encrypt's a month before they run out, by itself where that needs no password, and tells you otherwise (Settings → Notifications). The Certificates panel shows each one, from whom and until when. Keys are never kept in a server's history.
- Web servers: the rest of the configuration. In a site's form: who may in (addresses, passwords kept as hashes in a file both servers read, a limit of requests a second with nginx), security headers, CORS, gzip (and brotli where the server has it), files kept by browsers for a month, answers kept by the proxy, how long an answer may take, pages of your own for 404 and server errors, and more backends behind one site (in turn, the least busy, or each client always the same one), a backend that fails left out for a while. Modules a site needs are switched on with it (Debian's links with what they depend on, such as mod_ssl's socache_shmcb). For the server as a whole (the server's menu): worker processes and connections, keep-alive, timeouts, the largest request, the version left out of answers, the access log's format (with how long each request took, or JSON with nginx), and Apache's MPM and the addresses it listens on, each changed on the line where it is. Its modules, each with a line on what it is for, switched on and off. nginx passes TCP and UDP ports on as they are (a database, anything that is not HTTP), in a panel of their own. Every file of the configuration is listed and opens in the editor, which colours nginx's and Apache's directives and completes them as they are typed (Tab takes the first).
- Web servers: NEXD's own and in Docker ("+" on the Web servers page). On Linux, NEXD's own Nginx or Apache runs the system's program as you, with its configuration, logs and sites in `~/.nexd/servers`: no root and no password for anything, on ports from 1024 up, next to the system's server, which stays as it is. In Docker, the official image runs as a container of NEXD's (`nexd-nginx`, `nexd-apache`) with its configuration and logs in that folder: its sites serve folders of this computer and pass requests to dev servers on this computer's localhost, PHP aside, and the container is made anew when a site needs a port or a folder it does not have. Both have the same pages as any server (sites, HTTPS, settings, modules, logs, history), "Serve with…" on a project and its ▶, and can be removed again.
- Web servers: the hosts file and the firewall follow the sites. A site named like `shop.test` (any name that leads nowhere public, but not `*.localhost`, which browsers send to this computer by themselves) goes into the hosts file, in a block of NEXD's own between two lines that say so; nothing else in the file changes. "In the hosts file" in a site's form says otherwise for one site (on for `shop.localhost`, for programs other than browsers). A site open to the network gets its ports opened in the firewall: one rule of NEXD's in Windows Defender Firewall, for private networks only; an application profile of NEXD's with ufw, or a service of NEXD's with firewalld, whichever is on. Both go again with the site. Both need root or administrator rights, so after a change of sites NEXD shows what it would do and asks once for both; "Later" leaves them, and the Web servers page says what is missing, with a button.
- Web servers: a site's form says what already has its port (another web server, a project's run, a container, a program) with "Stop" where NEXD can stop it, and "Use 8080" for a free one instead. On Windows it says when the port is Windows' own (HTTP.sys, shown as the process "System"), and for which service.
- Web servers: notifications (Settings → Notifications → "A web server needs you") when a server fails or stops by itself, when it does not start with a project's ▶ or with NEXD, and when a site could not follow its dev server to another port. Nothing is said about what NEXD itself just did to a server. NEXD looks at the servers every three minutes while one runs that would stop unnoticed otherwise (systemd, a Windows service, a container); one NEXD runs as a process is said as a run that crashed, as before.
- Web servers: the logs of a server NEXD runs itself (a process, NEXD's own, one in Docker) no longer grow without end: once one is bigger than 10 MB it is copied to `.1` (three are kept) and emptied, when the server starts and every hour. A container empties its own while it runs.
- Web servers: a site's form has "For the project", for sites made on the Web servers page too. A project that is shown again (Settings) switches on again the sites that hiding it switched off, and no others.
- Updates from local releases: `dart run tool/release.dart local` builds the Windows installer, the Linux bundle (in Docker on Windows) and the phone app from the working tree, signs them with the release key as a release is, and puts them in `~/.nexd-local-releases`. NEXD updates from there with Settings → Updates → Source "Local releases" (a folder, or the address of `… local serve` on another computer), and the phone app from a paired computer's NEXD, through its connection to it (its Settings → Updates → "Updates from"). Everything else is as with a release from GitHub: the same signature check, checksums and installer.
- Phone app: an update it had downloaded is no longer installed after a newer one was found: it downloads the newer one. It installed the older one under the newer one's name.
- Git tab, Changes: a changed file can be committed in part. Its diff shows each part with a tick of its own; an unticked part stays out of the commit and stays a change. It works with "Amend", next to whole files, and for files that are not UTF-8. Not yet for projects inside WSL.
- Git tab, Changes: the diff of the open file follows the file: it showed what the file was when it was opened, until another file was clicked.
- German: the names of the suggested commands ("Run", "Test", "Spring Boot app"…) are translated. A main command, a run group or "Start with NEXD" set on one of them stays as it is, whatever the language.
- German: what NEXD itself writes into the output of a run or a job ("Exited with code 1", "Waiting for PostgreSQL to accept connections…", which version of Java it uses) was in English. So were the state of Docker and of a database's container ("Docker ist missing"), "container …" as the owner of a port, the name a connected database server gets ("PostgreSQL on dieser Computer"), "3 keys" and "empty" on a server's databases, a changed file's state in the Git tab ("modified", "untracked"), some descriptions of templates and tools, and the titles "Pull …" and "Push …" of a subtree.
- Dependencies: also checks Gradle projects, subprojects included. Gradle cannot list what is outdated by itself, so NEXD has the Gradle Versions Plugin do it for that one run, without changing a file of the project. A pre-release is only offered to a project that is on one already.
- Dependencies: a check that fails says what the tool said ("npm error code ECONNREFUSED"). For npm, pnpm and pip it said how reading the answer failed ("FormatException: Unexpected character").
- Gitea and Forgejo: a repository nothing was pushed to yet, or was a moment ago, no longer fails with "type 'Null' is not a subtype of type 'List'" on its pull requests. The server answers with nothing where a list is empty.
- New project: its repository can be created on GitLab, Gitea or Forgejo too, on any host connected under Settings → Other Git hosts. NEXD asks the host first whether it still accepts the token, and creates nothing when it does not.
- Other Git hosts: two hosts on one server at different ports (a Gitea on `:3000`, a GitLab on `:8443`) can both be connected. The second was refused as "connected already".
- Projects: "Add an existing folder" and the refresh shortcut wait until the list has been read anew, also when it was being read at that moment. They went on at once then: the page of the new project opened before the project was on the list, and "Projects are up to date" came before they were.
- Databases: a query on a SQLite file that fails at once (a typo in the SQL) no longer goes into NEXD's log as an error of its own. The page showed why all along.

<sub><a href="https://github.com/B3nd4b0ss/NEXD/releases/tag/v0.0.5-beta">Downloads and checksums of 0.0.5-beta</a></sub>
</details>

<details>
<summary><b>0.0.3-beta</b> &nbsp;·&nbsp; 13 November 2026 &nbsp;·&nbsp; beta</summary>

- Keyboard shortcuts work again after the keyboard focus went to nothing in particular: after setting a shortcut in Settings, or when what had the focus went away while NEXD was in the background. A Shift, Alt or Win key whose release Windows did not pass on (Alt+Tab, Win+Shift+S) no longer stops them either.
- Projects: "Link with the other … projects" on a project in a folder links the folder's projects into one again. It did nothing.
- Dependencies: also checks Dart and Flutter (pub), Rust (Cargo), .NET (NuGet, with known vulnerabilities), PHP (Composer, with known vulnerabilities), Ruby (Bundler), Maven and Deno projects. Ruby and Deno projects get maintenance tasks to install, check and update.
- New project: with a new GitHub repository, NEXD checks first that GitHub still accepts your sign-in, and creates nothing when it does not. A project whose creation fails or is stopped no longer leaves its folder behind.
- Settings → GitHub: a sign-in that was revoked or deleted on GitHub says so, with a way to sign in again. A token found in the keychain without its account name (after reinstalling) gets the name from GitHub instead of showing "Connected as @".

<sub><a href="https://github.com/B3nd4b0ss/NEXD/releases/tag/v0.0.3-beta">Downloads and checksums of 0.0.3-beta</a></sub>
</details>

<details>
<summary><b>0.0.2-beta</b> &nbsp;·&nbsp; 12 November 2026 &nbsp;·&nbsp; beta</summary>

- Windows: typing into a terminal works again. Letters and other characters did not arrive, only keys like Enter, Backspace and the arrows.
- Git tab: a tag made in the Branches view shows up right away. It showed only after the next commit.

<sub><a href="https://github.com/B3nd4b0ss/NEXD/releases/tag/v0.0.2-beta">Downloads and checksums of 0.0.2-beta</a></sub>
</details>

<details>
<summary><b>0.0.1-beta</b> &nbsp;·&nbsp; 12 November 2026 &nbsp;·&nbsp; beta</summary>

The first beta of NEXD: create, run and maintain all your projects (dev servers, Git, Docker, databases) on Windows and Linux.

<sub><a href="https://github.com/B3nd4b0ss/NEXD/releases/tag/v0.0.1-beta">Downloads and checksums of 0.0.1-beta</a></sub>
</details>

## Problems and ideas

In NEXD: **Settings → About → Report a problem** (or the Logs page). It opens an issue here with your version, your system and the end of NEXD's log, with tokens, passwords and your home folder taken out. You can also [open an issue](https://github.com/B3nd4b0ss/NEXD/issues/new) yourself.

## Your data

Everything NEXD keeps is in `~/.nexd` (`%USERPROFILE%\.nexd` on Windows), and tokens and passwords in the system keychain. **Settings → Move to another computer** exports your settings to a file for the next one.

---

<sub>© 2026 Ben Grob. NEXD is not open source; the builds here are free to use.</sub>
