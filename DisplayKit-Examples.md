# DisplayKit Examples

The [DisplayKit examples project](https://github.com/northwood-studios/LabAPI/tree/public-beta/LabApi.Examples/DisplayKit/DisplayKitExamples)
showcases some common use-cases of the UI framework.

Each example can be enabled or disabled.
They are CustomEventsHandlers that extra cleanup logic.

Check out the `UI` folder for example code.

# Welcome

File: `WelcomeUI.cs`

A simple text element is shown in the middle of the screen to each joining player separately.

![Welcome.png](Images/Examples/Welcome.png)

# Health UI

File: `PlayerHealthUI.cs`

`HealthUIManager` manages instances of the above element container.

The bar is green above 60%, yellow above 30% and red otherwise.

![100.png](Images/Examples/100.png)

![50.png](Images/Examples/50.png)

![20.png](Images/Examples/20.png)

# Announcement

File: `AnnouncementUI.cs`

Announcements are shown to every player when someone joins and when the round starts.

<details>
<summary>Player joined announcement</summary>

![Joined.png](Images/Examples/Joined.png)

</details>

<details>
<summary>Round started announcement</summary>

![Started.png](Images/Examples/Started.png)

</details>

# Scoreboard

File: `ScoreboardUI.cs`

`ṠcoreboardEntry` contains the elements of one row, and `ScoreData` stores a players score.

Each player gets 1 XP every 0.5 seconds. 

![Scoreboard.png](Images/Examples/Scoreboard.png)
