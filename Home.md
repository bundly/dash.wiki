# Hackathon Project Features

* Collection of info from PRs, discord, etc (searchable)
* Calendar events for Today pinned on top (easy access- no tab switching)
* Post daily stand up notes from the Boxie daily-work-tracker itself
* Suggest the open issues/PRs assigned to us, when we type in the Boxie daily-goals area

# Tech Stack

* React - SSR
* Passport 
* Apollo


# Building: 
- take a look at your PRs/issues, etc & creates a structure of what you should be posted on your standup notes
    - generates standup notes
    - todo-list: automatically posts your todo list to standup // priorities of task
- search feature:
    - search for a topic on discord/github/note taking app
    - search for mlh related stuff (github is down, trending stuff) 
- calender events for the day on dashboard
    - one place for all!
- etc:
    - graphs to visualise progress

# Workflow
```markdown
Auth --> Dashboard --> Search all info (github + discord) 🔥🔥
                   --> Create stand up notes 🔥🔥
                       --> Add todos/ work tracker 🔥
                          --> Today's progress (GUI thingy)
                   --> G.Cal events for today
                   --> Pin imp channels and view its messages (monitor the messages) [Monitor section]
                      --> PR changes and github notfis 
                   --> Total shoutouts & leaderboard of top(optional)
```

# Features explanation

## Github Assistant

* Users receive notifications for conversations in repositories they watch including:

  - Issues and their comments
  - Pull Requests and their comments
  - Comments on any commits
  - Notifications are also sent for conversations in unwatched repositories when the user is involved including:
  - @mentions
    - Issue assignments
    - Commits the user authors or commits
    - Any discussion in which the user actively participates

* Help in easily searching through the universal search menu [Github Data Dump]