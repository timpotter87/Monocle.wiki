Only supports mysql and pgsql.

Run light cleanup (sightings, fort_sightings, mystery_sightings, raids) runs every minute. Heavy cleanup (spawnpoints) runs every hour.
# Commands

```
    # Help
    python3.6 cleanup.py -h
    
    # Show cron commands
    python3.6 cleanup.py -sh
    
    # Set cron
    python3.6 cleanup.py -sc
    
    # Unset cron
    python3.6 cleanup.py -uc
    
    # Run light cleanup once (sightings, fort_sightings, mystery_sightings, raids)
    python3.6 cleanup.py --light
    
    # Run heavy cleanup once (spawnpoints)
    python3.6 cleanup.py --heavy
```

# Windows
_Tested using windows 10_
## Open "Task Scheduler"
From the drop down menu "Action", select "Create Task..."
## Under "General" Tab:
  1. Name: cleanup.py --light

  `select`

  2. Run whether user is logged on or not
  3. Check Do not store password.
  43. Run with highest privileges
  5. Hidden
## Under "Triggers" tab:
  1. Create New trigger One time
  2. Advanced settings: Repeat task every: "**1 minute**" for a duration of "**indefinitely**"
  
## Under "Actions" tab:
  1. Create New action
  2. Action: **Start a program**
  3. Program/Script: **C:\Python36\python.exe** (or wherever your py -3 exe is)
  4. Add arguments **"C:\Monocle\cleanup.py" --light** (or wherever your Monocle/cleanup.py is. Quotes around path needed here only.)
  5. Start in: **C:\Monocle** (or wherever your Monocle directory is

 ` Repeat these steps for --heavy & --swapin, change **Repeat task every: 1 hour**_`

# Log
Cleanup logs will be recorded in logs/cron.log