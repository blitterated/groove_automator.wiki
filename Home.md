### TODO:

* ☑️ Reindent as single commit
* ☑️ Line 5: Change `pattern.each_char.map {|c| c}` to `pattern.chars`
* ☑️ Line 5: Remove any `|` chars from the param's string value
* ☑️ Lines 74-86: Refactor to `generate_measures`
* ☑️ Validate total_measures is not `nil`. It will cause an infinite loop with a range
* ☑️ Use Gem file and folder structure
* ☑️ Add other fields to URL with URL encoding: 
    * ☑️ `Title=Modulation%20Etude%20%232.1&`
    * ☑️ `Author=Stick%20Twisters&`
    * ☑️ `Comments=A%20destra&`
* ☑️ Add toms
* ☑️ Add stickings
* ☑️ Add bundler
* ☑️ Ruby app structure
* ☑️ Make GrooveBag a module so it can be included in Pry
* ☑️ Rename `GrooveScribeGlyphs` to `ABCGlyphs`
    * ☑️ Rename class and refactor references
    * ☑️ Rename `groovescribe_glyphs.rb` to `abc_glyphs.rb`
    * ☑️ Refactor references to `groovescribe_glyphs.rb`
* ☑️ Debug 9/4 issue
    * 👁 copy/pasta bug used time signature bottom number for both top and bottom in calculation of total subdivisions
* ☑️ `load` vs `require` in `.pryrc`
    * ℹ️ Mooted by Pry's `reset` command.
* Set up Gemfile for development
* RSpec and tests
* Refactor `:kd`, `:sn`, `:hh` references as types of PatternLine
* DSL for Groove:
    * Option 1: add method to Groove
        * `groove.instead do |g| <clone>`
        * `groove.alter! do |g| <no clone>`
        * Method name ideas: `but()`, `but_with()`
    * Option 2: build a method like `tap()` and use a block
        * Put method in a Module and `include` it in `Groove` in `lib/gs_groove_automator.rb`
        * Put all the other `Groove` modifying methods in the same module as `private`
        * Name method `instead()`, so usage will be `a_groove.instead do |altered_groove|...`
    * Refactor `Groove#remove_kick_on_snare()` into DSL
* Multi-level patterns: apply a pattern to a pattern
    * Might actually be applying an orchestration to a rhythm
* Copy groove to clipboard
* GUI with Ruby


------------------------------------------------------------


### GrooveScribe TODOS

* ☑️ Make it display more than 32 bars
* Number the bars

