The `Listen Lexicon node` allows to create custom category of terms for the `Listen node` in order to expand the pattern matching.

In order to use it chain one or more `Listen Lexicon node` before a `Listen node`.

For example in order to detect a _car_ entity in a sentence, define a lexicon _Car_ with the following terms
```
lamborghini
ferrari
fiat
audi
bmw
toyota
chrisler
```
At this point the listen node it's able to use rules like
```
1. "drive[verb]" "[car]->my_car"
2. "my" "car[noun]" "is" "[car]->my_car" 
```
And this will match sentences like
```
"my car is a Lamborghini"
// MATCH, msg.chat('my_car') = "Lamborghini"
"my car is a toyota"
// MATCH, msg.chat('my_car') = "toyota"
"I am driving a Fiat"
// MATCH, msg.chat('my_car') = "Fiat"
"I am driving a Chevrolet"
// NO MATCH
```
 