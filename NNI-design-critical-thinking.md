based on the book [A Philosophy of Software Design](https://www.amazon.com/Philosophy-Software-Design-John-Ousterhout/dp/1732102201)

### potential improvements
* __Remove `multithread` from `config.yml` and let dispatcher decide according to Tuner.__ For whether to use multi-threading mode depends on the implementation of tuner. 
    * introduce `multi-thread()` attribute to `Tuner` class
