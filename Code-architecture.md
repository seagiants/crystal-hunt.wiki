The organization of code follows a strongly opiniated pattern: the top level feature of the game have their own directory in order to encapsulate the code relative to it.

At the first level, we should visualize those main features:

```
src/
  cards/
  map/
  ...
```

In each directory there is a mix of generic modules (that will be present in every feature directory) and specific ones. Furthermore, every feature directory must include a tests directory.

All in all, here an outline for the `cards` directory:

```
__tests__                         <== where tests live
cardLogic.ts                      <== game logic relative to the card feature ; <feature>Logic.ts
cardStateHandling.ts              <== state getters and setters ; <feature>StateHandling.ts
CardBoard.tsx                     <== the feature component ; end with .tsx
Card.ts                           <== where we described interfaces and model relative functions
```