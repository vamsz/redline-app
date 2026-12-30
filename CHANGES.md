# What changed in REDline

## 31 December 2026: a clearer manual

- The [user manual](https://vamsz.github.io/redline-app/) has new pictures and steps for signing in, choosing your name, joining a team from the list, invitations and the free 3 months.
- The logo and the name on the first pages belong together now: same height, same weight, no wide gap.
- When a PC runs out of memory during an install or update, the setup says so, and what to close.

## 31 December 2026: joining a team is easy

- **Nobody stays "admin".** After the first sign-in REDline asks for your own name and user name. Copies that are in use ask once too.
- **Create account right after installing.** The first account made on your own PC is its admin, and the setup's `admin` is switched off. Everyone after that starts as Analyst.
- **Teams in this network.** "Join a team" lists the team PCs on the same Wi-Fi. Pick one, compare the check number with your admin, create your account. The code still works, for networks that keep PCs apart.
- **Create account stays** when you open REDline to your team; before, it disappeared. Whoever joins is an Analyst and sees no program. Do not want that? Switch it off on the People page and send codes.
- **Invitations.** An admin or a program's lead invites a person to a program (Program → Settings → Members). They get it on their home page and in the bell, and see the program and its files only after they accept.
- **Your name is taken?** The newcomer is asked for another one; whoever was there first notices nothing.
- The bell tells admins who joined, and who accepted or declined.
- The sign-in page, the first screen and the joining page have one look: the logo no longer jumps. "All ways to start" is now **Back to home page**.

## 31 December 2026, morning: everybody has their own name

- **Settings → Your name:** change the name your team sees, at any time. You still sign in with the same user name.
- The person who set REDline up was "Org Admin" to everybody. REDline now asks for a real name where you open it to your team, and before you copy a program to a team.
- Two people in one team cannot take the same name any more. Where it still happens, REDline shows the tag name behind it.
- A tag in a message shows the person's name (**@Ravi Kumar**), not the short sign-in name.
- Joining a team with a sign such as ( or ! in your name said that the password was wrong. It now says what is wrong.
- "Opening REDline to your team" now says how long it takes.

## 31 December 2026: free for 3 months, then a licence

- REDline is now free for 3 months on each PC. If you already use it, your 3 months begin on the day you install this update.
- In the last 14 days REDline shows how many days are left. After that it asks for a licence. Write to vamsipreetham1802@gmail.com or WhatsApp +918688471588.
- Your data is never locked away: when the time is over you can still save every program as a file, and a recording that is running is finished first.
- A small note with the first day stays on the PC when REDline is removed. Nothing about you or your PC is sent to us. See the licence, point 2.
- REDline now looks for a new version every hour, not once a day. Before, a copy that stayed open could miss an update until the next day.
- REDline installs on Windows PCs with the strict FIPS security setting.
- A full disk during an update can no longer damage the file with your keys.
- A request with an impossible number gets a clear answer, not "internal server error".

## 30 December 2026, evening: nothing you typed is lost

- When your sign-in ends while you are typing, the page and your text stay. Sign in again in the small window and carry on. Someone else cannot save your text under their name.
- A ninth channel no longer pushes the first one out of the plot: REDline says that 8 is the most and keeps what you chose.
- Changing tabs on a workbook link keeps the channels you ticked.
- Error messages name the field as you see it ("Offset (s)"), not by its name in the code.
- A request with an impossible time or number gets a clear answer, not "internal server error".
- Very large TDMS files are read in pieces. A 125 MB file needed 2.4 GB of memory before, now about 30 MB.

## 30 December 2026: security update

Please install this one, above all if your team opens REDline over the network.
- The web server inside REDline is replaced by the current version (nginx 1.30.9). The old one had published security holes.
- Three building blocks that read recordings and sign data (pyo3, serde_json, curve25519-dalek) are updated for the same reason.
- Uploading a file whose run name holds an invisible zero character no longer ends in "internal server error".
- We searched REDline, its history and its download for keys and passwords: none of ours is in there. Every installed copy makes its own.

Nothing changes in how you work, and your data stays as it is.

## 30 December 2026: about a hundred fixes

Six test rounds on one day: security, several people at once, files and live data, the numbers, the Windows program, and every screen used carelessly. Team mode was tried between two separate machines.

**Please check your results if you use one of these.** Older versions showed them wrong. Runs already imported keep the old values until you choose **Re-parse** (run → Details):
- CSV files whose time is in minutes or hours, or has the date and the clock in two columns, or numbers written like `1.234,5`
- TDMS files with interleaved recordings or scaled whole numbers; HDF5, netCDF and MATLAB files with time in minutes, milliseconds or "days since…", or packed values
- NMEA logs that run over midnight (one second was a day late); MDF4 files with value tables or repeated names

**Numbers and verdicts**
- A requirement stays **failed** when a later log simply does not hold its channels. It went back to "in progress".
- Checks without data are no longer counted as passed; the debrief says "not judged".
- The last sample of a recording counts for rate limits.
- A failed limit shows the digits that made it fail, not "max 50 (limit ≤ 50)".
- Spectra were too low at high frequencies in very fast recordings.
- Static fire reads kg, g and lbf as what they are, and refuses a channel that is not a force.
- Live alarms of a limit that counts only in a condition ("only in hover") follow that condition.
- A sea-trial certificate says "not validated" until someone has validated it.
- Remaining battery range, mean wind direction, rolling means across a gap, and dates in time zones east of UTC are right.

**Several people at once**
- Tags, notes, workbooks and procedures: a colleague's change is no longer overwritten without a word.
- A test point cannot be signed off while a limit that was just added is still being checked.
- Deleting something while a colleague works on it no longer fails halfway or takes a file that is still needed.
- What colleagues write, find or upload shows by itself.
- @mentions work for names such as `neil.o'brien` and for names added by editing a message.
- Changing a limit no longer sends old critical findings to your chat again, or holds up a colleague's upload.
- Someone whose access was taken away while REDline is open reads that, instead of empty lists.

**Who sees what**
- A vehicle used in two programs no longer shows one program's run names and settings to the other.
- Marked runs: their names and results stay out of webhooks, AI agent reports, comments, evidence packs and copies for people who are not cleared for them. A replay is marked like its source.
- Someone who made their own account sees no vehicles until they are added to a program. External viewers do not see the members.
- One person trying wrong team codes no longer locks out a colleague with a good one.
- A program file (.redline) made to do harm is refused.

**Files and live data**
- Two pumps that both have a "Pressure" on an OPC UA server are two channels. One odd message no longer stops an MQTT or OPC UA feed.
- Copying a program to a team takes its formulas and ICDs along.
- The same file sent from two windows arrives whole. A file of zeros is refused. Large CSV files need far less memory in the Mapping Wizard.
- A damaged DBC, UFF or Parquet file is named in plain words.

**Windows program**
- Updates install for Windows users whose name is written in Hindi and other scripts.
- Company proxy: the team's main PC starts, and colleagues can open it.
- PC names with more than 15 letters work in a team. A name with `_` or `ü` is refused with the reason, because nobody could sign in.
- A first install that was cut off starts again and still shows the password.
- Undoing an update is safe with a full disk or a power cut. REDline's engine survives an update of WSL.
- Another program on REDline's port is named. Backups go on after the PC's clock was wrong.
- PCs with an ARM processor are told at once that REDline needs Intel or AMD.

**Screens**
- A form that is refused keeps what you typed. Leaving a report, schedule or procedure with unsaved changes asks first.
- After the PC slept, REDline signs you in again by itself, without losing what you were typing.
- "REDline does not answer" is no longer shown as "not found".
- Negative limits can be typed in a step. A limit without a channel is refused, not dropped.
- Esc closes every dialog, rows open with the keyboard, long names wrap, Play at the end starts again.

## 30 December 2026: admin access, sign-in and team fixes

**Admin access**
- The only admin forgot the password? There is a way back now: on the PC REDline is installed on, right-click its icon beside the clock and choose **Forgot the admin password…**. It makes a password that works once. Lock your PC when you leave it: whoever uses your Windows account can do this too.
- No admin left at all (switched off or changed to another role)? The same menu makes `admin` an admin again.
- An admin whose rights were taken away lost them only after up to five minutes. For everything that makes or removes admins it is now at once, so there is always one left.

**Signing in**
- The sign-in and create-account pages look like REDline's first screen, light or dark, and every one of them leads back to it. Before, you could end up on a page with only "Sign in", without **Join a team** and **Feedback**.
- **Create account** no longer disappears when the first screen opens while REDline is still starting.
- The first page of a new person opens whole. Parts of it could fail at the very first sign-in.
- Two accounts with the same e-mail address: the second one now reads what is wrong.

**Working as a team**
- The main PC got a new Windows name: REDline changes its own address the next time it starts. Before, nobody could open it any more, not even on that PC. The others need a new code; their accounts stay.
- After switching to a team, the window could open some seconds too early and say "REDline does not answer". It waits now.
- An update on a PC that joined a team no longer leaves its own REDline running and using memory.
- A damaged program file is refused. Some could be copied in and then broke that program's pages.

**Updates and dates**
- An update needs 4 GB of free disk space, not 12.
- A date at the very end of the calendar (year 9999) in a bench booking or a calibration certificate is refused. One could stop the whole list from opening for everybody.
- Adding a person or giving a new password while the sign-in server restarts says so, instead of "internal server error".

**Checked before this release:** every part of the server with thousands of wrong inputs, and every page as admin, lead, engineer and analyst.

## 30 December 2026: team mode

- Work as a team without a server: one PC is the main PC, the others join it with a code.
- Copy a program from your own REDline into the team's.
- Connect GitHub in the Feedback window and see the answers there.
