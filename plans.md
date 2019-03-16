# plans

- as of 20190316112406

## language / framework

- javascript (babel)
- react 16.8
- bootstrap 4 for base styles
- create-react-app for base app
- surge for deployment

## components

```
App
├── TimeRemaining
├── Score
├── StartButton
├── StopButton
└── Board
    ├── Card
    ├── Card
    :
    └── Card
```

```yml
App:
  description: represents the game app; orchestrate the game play
  props: []
TimeRemaining:
  description: displays remaining time
  props:
    - value:number
Score:
  description: displays current score
  props:
    - value:number
StartButton:
  description: start a game
  props:
    - startGame:function
StopButton:
  description: stop a game
  props:
    - stopGame:function
Board:
  description: a container of the cards
  props:
    - cards:array<object>
Card:
  description: a card that can be flipped or taken
  props:
    - id:string
    - symbol:string
    - status:number
    - value:number
```

```yml
# store
- distinctCards # array<object> - 8 pieces
- board # array<object> - 8 * 2 pieces
- time # default 30 seconds
- score # default 0
- isPlaying # boolean
- isCompleted # boolean
- ranking # array:object - past scores sorderd by score 
```