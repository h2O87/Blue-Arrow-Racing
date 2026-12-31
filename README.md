# Blue Arrow race team website

## Put it online free (GitHub Pages)
1. Make a free account at github.com.
2. Create a new **public** repository, for example `blue-arrow`.
3. Choose **Add file > Upload files**. Select every file in this folder (there are no subfolders) and commit.
4. Open **Settings > Pages**. Under Branch pick `main` and `/ (root)`, then Save.
5. After a few minutes the site is at `https://YOURNAME.github.io/blue-arrow/`.

Everything in the repository is public. Leave out phone numbers and home addresses.

## Update it
Edit the files in GitHub's website (open the file, click the pencil, commit) or in Excel, then upload again. Keep the first row of each file as it is.

| To change | Edit |
|---|---|
| Team name, home marina, urgent notice, series title, number of discards | `settings.csv` |
| Races | `schedule.csv` |
| This season's results | `standings.csv` (the section stays hidden until you enter the first race) |
| Past seasons | copy the finished `standings.csv` to a new file such as `results-2027.csv`, add a line for it in `past-results.csv`, then empty `standings.csv` back to its first row |
| Gallery pictures | upload the picture beside the other files, then add a line to `photos.csv` |
| Big picture on the main page | `main_photo` in `settings.csv` |

- Dates: `2027-05-05` or `5/5/2027`. Use `end_date` only for multi-day events.
- `dock_time` is when crew should arrive, `leave_time` is when the boat leaves, `start_time` is the race start. Any can be blank.
- `status`: type `Cancelled` or `Postponed` and that race is skipped by "Up next".
- Type `Tentative` to show a race as a maybe (outlined on the calendar). Clear it once you commit.
- Put quotes around any text that contains a comma: `"Bring gloves, tape"`.
- Results: enter finishing places, or DNF / DNS. Points, discards and places are calculated. Add columns R7, R8 as needed. Put `yes` under `ours` for your boat.
- To enter official points for a code, write `9/DNC`. Use `-` for a race before a boat joined the series.
- A blank result scores as DNC, so add a race column only once it is sailed.
- `notice` puts a red banner at the top, for example `Tonight's race is cancelled`. Clear it to remove the banner.
- `results_link` and `schedule_link` are the links shown beside standings and schedule. Clear one to hide it.
- `season_opens` is the month the calendar shows until races are posted.
- `example-schedule.csv` and `example-standings.csv` show filled-in files to copy the format from. The site does not read them.
- The countdown uses the first race in `schedule.csv` that has a `start_time`. It skips meetings and tentative or cancelled races, and moves to the next race once one starts.
- `season.ics` and the `race-DATE.ics` files are for Apple Calendar. If you change a race in `schedule.csv`, the site builds that calendar entry itself. That can be less reliable on iPhones, so ask for new files after a big schedule change.
- Photos: use JPG, ideally under 1 MB each. File names must match exactly, including capitals.

To preview on your computer, run `python3 -m http.server` in this folder and open http://localhost:8000. Double-clicking index.html will not load the data.
