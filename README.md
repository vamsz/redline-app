<img src="logo.svg" width="72" alt="">

# REDline

REDline keeps the data of your hardware tests in one place on your own Windows PC: drones, rocket motors, vehicles, ships, avionics and test benches. Drop a log file or connect an app, see it as plots in seconds, check it against limits, compare runs, and ask about it in plain language.

## Download

**[Download REDline-Setup.exe](https://github.com/vamsz/redline-app/releases/latest/download/REDline-Setup.exe)** (about 1.4 GB)

REDline is made by Hexagon Systems. It is **closed, proprietary software: not open source, not MIT.** It is **free for 3 months on each PC**. After that you need a paid licence: write to vamsipreetham1802@gmail.com or WhatsApp +918688471588. Your data stays yours, and you can save it at any time. See the [licence](LICENSE.md).

**[User manual](https://vamsz.github.io/redline-app/)**: every feature with pictures, and [how a team works together](https://vamsz.github.io/redline-app/#team).

## What you need

- Windows 10 or 11, 64-bit
- 16 GB of memory (8 GB is enough to try it)
- 12 GB of free disk space, plus room for your recordings
- Internet and an administrator **once**, only if the Windows Subsystem for Linux is not switched on yet. The setup does it for you and may ask for one restart.

You do not need Docker or anything else.

## Install

1. Open `REDline-Setup.exe`.
2. **Windows shows a blue warning: "Windows protected your PC", "Unknown publisher".** This is expected. REDline is a new program and Hexagon Systems has not bought a Windows signing certificate yet, so Windows does not know us. It does not mean that something was found in the file.
   - Press **More info**, then **Run anyway**.
   - Your browser may say the file "isn't commonly downloaded": choose **Keep**.
   - Company PC and no **Run anyway**? Your IT department has to allow it.
   - Only download REDline from this page. To be sure the file is ours, compare its SHA-256 with the one in the [release notes](https://github.com/vamsz/redline-app/releases/latest):
   ```powershell
   Get-FileHash .\REDline-Setup.exe
   ```
3. Choose whether only you or also others in your network will use it. The install takes about 5 minutes.
4. The last page shows the first user name and password. Sign in and choose your own.

## Who is the admin?

**Whoever installs REDline is the admin of that copy, and of no other.** The setup makes an account named `admin` with a random password, shows it once on its last page, and REDline asks for a new password and your own name at the first sign-in. Or press **Create account**: the first account on your own PC is its admin. Every copy has its own people and data. We have no account in it.

**In an organisation:**

1. Choose one PC that stays on as the **main PC**. The person who will look after REDline installs it there and is the admin.
2. **People → Open REDline to my team**.
3. In the same network the others install REDline, choose **Join a team**, pick your PC and make an account. (Not in their list? **Make a code** and send it.) They come in as **Analyst**.
4. On the **People** page, give each person the role they need, and make a second person Org Admin in case you are away.
5. Invite people to the programs they work on. Only an Org Admin sees programs they are not in.

**Forgot the admin password?** On the PC REDline is installed on, right-click its icon beside the clock and choose **Forgot the admin password…**. Anyone using that Windows account can do this, so lock the PC.

More in the manual: [Who is the admin, and how an organisation sets REDline up](https://vamsz.github.io/redline-app/#organisation).

## Updates

REDline looks here for a new version when it starts and every hour, and offers it: **Restart now**, **Tonight** or **Later**. It downloads only what changed, saves your data first, and goes back to the old version by itself if the new one does not start. Every update is signed; anything else is refused. [What changed](CHANGES.md).

## Tell us what you think

Use **Feedback** inside REDline, or open an [issue](https://github.com/vamsz/redline-app/issues/new/choose) here. **Issues are public.** Please leave out names, test data and secrets.

## What leaves your PC

Your test data stays on your PC. REDline goes to the internet only for:

- the update check and download, from this page (nothing about you or your data is sent)
- things you switch on yourself: your own AI key at another company (your questions and the data they are about go there), Google's satellite map, and the team tools you connect
- feedback you send

There is no tracking.

## Terms

See [LICENSE.md](LICENSE.md). REDline contains open-source software: [notices](THIRD-PARTY-NOTICES.txt). This page holds the program only, not its source code.
