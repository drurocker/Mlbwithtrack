# CKK Portfolio Builder v13.6

Adds DFS Logbook tracking:
- Lock/select the lineup(s) you played
- Enter entries played and entry fee
- Total amount played is calculated automatically
- Save a written log of what you played
- Enter winnings later
- Tracks ROI, profit/loss, cash rate, slate size, strategy, and lineup metrics in local SQLite database

Run:
```powershell
python -m pip install -r requirements.txt
python -m streamlit run app.py
```


## v13.6 additions
- Slate date is saved automatically with every decision
- Slate month/day grouping for history
- Slate type detection/input: Main, Early, Night, Turbo, Showdown, Secondary, Other
- History table now tracks slate date, month, day, type, slate size, amount played, entries, and results
- Monthly performance summary
