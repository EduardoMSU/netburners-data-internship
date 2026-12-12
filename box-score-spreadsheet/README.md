# 📊 Basketball Data Spreadsheet (Sample)
 
The box score workbook I keep for the Wichita Falls NetBurners. This sample uses **made-up teams and players**. Real team data stays with the team.
 
**[⬇ Download the sample workbook](Basketball_Data_Spreadsheet_Sample.xlsx)** (opens in Excel or Google Sheets)
 
## What's inside
 
| Tab | What it shows |
|---|---|
| **About** | How the workbook works and every formula it uses |
| **Template** | A blank game tab: duplicate it for each new game |
| **11-14, 11-21, 12-5** | Our box score for each game |
| **LYNX 11-14** | The opponent's box score for the same game |
 
Blue cells are stats typed in during or after the game. Everything in black is calculated by formulas.
 
## The stats
 
**Box score:** 2-point, 3-point and free throw attempts and makes, offensive and defensive rebounds, assists, turnovers, steals, blocks, fouls, minutes, and the league's **3D bonus point**.
 
**Efficiency (calculated):**
- **True Shooting % (TS%)** = Points ÷ (2 × (FGA + 0.44 × FTA)). Shooting efficiency that counts 3s and free throws.
- **Effective FG % (eFG%)** = (FGM + 0.5 × 3PM) ÷ FGA. Gives extra credit for 3-pointers.
- **Turnover Rate** = TOV ÷ (FGA + 0.44 × FTA + TOV). How often a player's possessions end in a turnover.
- **Free Throw Rate** = FTA ÷ FGA. How often a player gets to the line.
 
**Per-minute stats and z-scores:**
Starters and bench players play very different minutes, so raw totals aren't a fair comparison. Each stat is divided by minutes played, then turned into a **z-score**: how many standard deviations a player is above or below the team average for that game.
 
Z-scores are color-coded: **green = above team average, red = below** (turnovers are flipped, because fewer is better).
 
## How I use it
 
The per-minute z-scores show who was most effective for the minutes they played, not just who scored the most. That feeds the **most effective player** updates I give the media at the end of each quarter and the **Player of the Game**.
 
![Sample box score](google-sheets-screenshot.png)
 