# Memory Game

## Overview

- A single React App that is built with React js library (^16.8)
- Use [react hooks](https://reactjs.org/docs/hooks-intro.html) for state management
- Use [bootstrap](https://getbootstrap.com/docs/4.3/getting-started/introduction/) for base css
- Use [facebook/create-react-app](https://github.com/facebook/create-react-app) as base react app and build system

## Dependencies

- [react ^16.8](https://reactjs.org/)
- [facebook/create-react-app](https://github.com/facebook/create-react-app)
- [bootstrap](https://getbootstrap.com/docs/4.3/getting-started/introduction/)
- [reactstrap/reactstrap](https://reactstrap.github.io/)
- [fkhadra/react-toastify](https://fkhadra.github.io/react-toastify/)
- [FortAwesome/react-fontawesome](https://github.com/FortAwesome/react-fontawesome)
- [jest-dom](https://github.com/gnapse/jest-dom)
- [react-testing-library](https://github.com/kentcdodds/react-testing-library)
- [etc](https://github.com/mnishiguchi/memory_game_2019/blob/master/package.json)

## App File Structure

```bash
./src
├── assets
│   └── logo.png
├── components
│   ├── App.js               # App
│   ├── AppLayout.js         # Presentational component that wraps App's content
│   ├── Board.js             # Grid of cards
│   └── Timer.js             # Keeps time
├── data
│   └── availableSymbols.js  # Symbols that are used for cards
├── index.js                 # Mounts App on public/index.html
└── lib
    ├── padNumber.js         # Converts number to 0-padded string
    ├── shuffleArray.js      # Shuffles array
    ├── useCountdownTimer.js # Custom react hook that counts down
    └── useInterval.js       # Custom react hook that handles interval
```

## Components

### App

- represents a memory game app
- orchestrates game plays

| state       | data type        | description                              |
| ----------- | ---------------- | ---------------------------------------- |
| isPlaying   | boolean          | true if game is being played             |
| isCompleted | boolean          | true if game is completed                |
| cards       | array of objects | cards in the board for a given game play |
| score       | number           | current score for a given game play      |
| firstCard   | object           | first selected card for a given turn     |

### AppLayout

- mark up for layout and notification

### Board

- represents a grid of cards
- renders each card based on its properties
- export a factory function `createCards` that returns an array of shuffled Card objects

### Timer

- represents a countdown timer
- exposes public functions `count` and `resetCount` to a parent component through `ref`
- accepts a render prop `renderTime` so that a parent component can determine what to render using the current count value

| props        | data type | description                                                    |
| ------------ | --------- | -------------------------------------------------------------- |
| initialCount | number    | initial seconds for the timer                                  |
| isTicking    | boolean   | true if the timer is ticking                                   |
| onZero       | function  | callback that is fired when count turns 0                      |
| renderTime   | function  | render prop that renders current count in the specified format |

| state | data type | description                   |
| ----- | --------- | ----------------------------- |
| count | number    | current seconds for the timer |


## Some Problems Solved

- intuitive function names
- give uuid for each card
- partial application with flipCard function
- use setTimeout to make some component rendering human-visible
- abstract timer logic as a react hook
