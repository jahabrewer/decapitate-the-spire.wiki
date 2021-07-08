### Why is this Python instead of Java like the original game? Wouldn't it be easier to clone then?

Probably so. My motivation for this project was **to consume it from some ML library, and Python is dominant there**. I figured (correctly) that it would be easier to debug problems between an ML consumer and this project if they were both in the same language.

That said, there absolutely are drawbacks that really make me question that decision. More on those below.

### Why is almost everything in one file?

Yeah, I hate that everything's in `game.py`. In the original game's code there's little isolation between classes; everything touches everything. I wanted to stray from the original game's code as little as possible to avoid functional differences.

This means that there are **circular dependencies between classes**. Because Java handles imports differently from Python, the original game's code could do that. My clone in Python could not.

I'm a Python novice, so maybe I missed a way out of this. If you have an idea, I'd _love_ to hear it.

### What's this `ctx` thing that's in literally almost every method?

I hate this too. The original game's code uses statics liberally, especially this big thing named `CardCrawlGame` (in this code it kinda sorta has an analogue named `game.CCG`). Python doesn't do statics like Java (see a theme emerging?). I might have been able to get around this if I completely restructured everything, but I thought the more pragmatic choice was to emulate Java statics by **passing a single context object to every object**.

I also figured it would be easier to run the game in parallel if it wasn't relying on anything static-like. Of course, Python is... unique in its ~lack of~ approach to multitasking.

One day™ I'd like to totally restructure this project, but again, for now I'm sticking very close to the original game's code.

### Is there any code that significantly diverges from the original game?

Yes. I found the code for determining monster moves in the original game to be a good candidate for redesigning. Why? It's well contained and something that I had to spend a _lot_ of time with while implementing monsters. It was a good time investment.

The original game's code uses `int`s to identify monster moves and it's a bit fragile and repetitive. Or, at least, you have to be meticulous and it's not obvious when you've gotten it right.

See `game.Move`. It _is_ a little sloppy where it interfaces with the old `EnemyMoveInfo`--I think it still keeps move indexes around somewhere, but they aren't used.