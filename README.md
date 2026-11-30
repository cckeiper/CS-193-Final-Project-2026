# Sweet Sisters Matching Game
The Sweet Sisters Princess Parties Matching Game allows more interaction for children in
their website.


## The Problem
The Sweet Sisters Princess Parties Website needs more features to attract customers while also staying easy to navigate. Customers who feel more entertained by another party provider might give their business to them. I hope that by adding this, our business will continue to thrive and grow.


## How It Works
- Flip cards with icons
- Match Detection
- Win Sequence
- Reset button to shuffle and play again

![System flowchart](docs/CS%20193%20Final%20Project.png)


## Tech Stack
- [Sweet Sisters Website](https://ssprincessparties.com/) is the original website
- Languages: HTML, JavaScript, CSS
- Resources: Git, GitHub 
- Local: VS Code IDE, Chrome browser (debug)
- Data Sources: Card list in JavaScript
- Data Storage: None for MVP
- Libraries: js-confetti, jQuery (both loaded from CDN)
- Card Icons: made in Canva


## Set-up
(Nothing to install, only need Chrome and internet connection)
1. Clone repo
```
   git clone https://github.com/cckeiper/CS-193-Final-Project-2026.git
```
2. Open the `CS-193-Final-Project-2026/matchgame` folder
3. Open `matchgame/index.html` in Chrome


## Usage
How to play:
- Click to flip cards
- Find cards with matching icons
- Win once all the cards are matched
- Reset by clicking reset button after win


## Roadmap
- [x] Build the game board on the Sweet Sisters page
- [x] Princess card images
- [x] Shuffle cards each game
- [x] Flip cards on click
- [x] Match detection
- [x] Win sequence with confetti

Extras:
- [ ] Turn Timer
- [X] Restart Button
- [ ] Sound Effects
- [X] Visual Effects


## File Structure
- assets: Card back design and princess card images
- docs: Eisenhower Matrix, system flowchart, and  example screenshot
- matchgame: The game code: `index.html` (page + game logic) and `styles.css` (styling, ie. font & colors)


### Example
![Matching game screenshot](docs/example.png)
​
- Input: click two Cinderella cards → Output: Animation "Match Made!"
- Input: click a Cinderella card and a Elsa card → Output: Both cards flip back over after short delay
- Input: match all 4 pairs → Output: Animation "You Win!" + confetti


## Demo
[Youtube Demo](https://youtu.be/4BeUwZUh_rM)


## Author
Clara Keiper, [GitHub](https://github.com/cckeiper)