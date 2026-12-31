# Beacon · 信标四秩

**An interactive archive of four decades at Hohai University (1986–2026)**

Beacon is an interactive archive created for a web design competition celebrating the 40th anniversary of Hohai University’s College of Information Science and Engineering. Visitors can open historical records, compare photographs across decades, and leave a message for the anniversary.

[View the five-page English portfolio (PDF)](docs/Beacon-Competition-Edition.pdf) · [Browse the original Chinese interface](screenshots/)

![Homepage with six numbered archive folders](screenshots/homepage.png)

## Explore the archive

### Open a record

Six folders introduce the collection. In the reader, the selected cover stays visible beside a timeline. The 1986 entry traces the founding of the Department of Electronic Engineering.

![Archive reader with the 1986 milestone selected](screenshots/archive-reader.png)

### Compare two years

Each album has its own year selector. The photographs below were taken 37 years apart. Keeping their original proportions lets visitors see the entire group in each frame.

![Group photographs from 1986 and 2023 shown side by side](screenshots/year-comparison.png)

### Read the data

Visitors can switch topics to compare figures in a horizontal bar chart. The view below shows full-time faculty by academic rank.

![Data dashboard showing a horizontal bar chart](screenshots/data-view.png)

### Leave a message

The final section invites visitors to add their own anniversary wishes. The river is shown here before the first message arrives.

![Anniversary message scene with flowing lines and a dam](screenshots/message-river.png)

## Implementation

I used HTML, CSS, and JavaScript for the interactive exhibits, with Node.js and SQLite serving the archive records. On smaller screens, photos and text stack vertically for easier reading.

**Project contributor:** [Xingyu Chen](https://github.com/body-heat-98-7) · [LinkedIn](https://www.linkedin.com/in/xingyu-chen-33156b458/)

This repository contains the competition portfolio and screenshots only. The application source code is not published here.
