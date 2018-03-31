Notes from the V2 user tests

## Test 4: Greg B + Ian, Tyler + Greg R + Vince
* This was our first real user test with multiple rooms running together
* Some stability issues from references to deleted/altered notes and instruments in the UI
  * Really only in border cases though (dragging out of bounds/extending out of bounds/deleting moving notes)
  * Performance on typical user interaction fine

### Observing Behavior:
* We never really saw this coming, but the test was pretty difficult because of user behavior
  * Some test subjects were more interested in finding bugs than creating music, which is somewhat helpful, but that's kind 
  of our job as developers. We'd rather see our user testers trying to collaborate and write music.
  * Some test subjects were... not working as a team well.
* Some updates were not obvious to users - but worked well once users knew they were there
  * Delete with delete key
  * Moving/extending notes
  * Shift + drag to create series of notes
  * Thumbs
* Having all chromatic grid instruments created some... chaotic results in some rooms

### Evaluating Updates
* UI
  * I think users liked the styling and the new note flexibility capabilities. They didn't instinctively realize that these 
  existed though, we need a better help/learning section.
  * Gifs of possible interactions.
* Setup
  * Needs to be compatible with more DAW versions.
  * Was really easy if the users had the right DAW/version. Greg B was making music in literally 30 seconds. For others it 
  was almost more confusing to have the non-working template open...

### Bugs:
* Templates don't work with all Ableton versions
* UI difficulty with referencing deleted/moved notes

### Additional Features:
* Possibly "suggest a key". This would be a little div that doesn't do anything, but displays a user-selected key suggestion. Maybe we could style the notes in this key differently on the instrument. Wouldn't lock anything in, but would help communication.
* A DAW file upload system for users to share a set configured with certain instruments/tracks. There's been a persistent difficulty with getting all users on the same page when somebody adds an instrument. Ex, P1 adds a track in their DAW, and a new track on the Zone. How do we make it easy for other users to make the same changes to their DAW to match the new instrument? A file upload seems like a pretty good idea if we can't talk to Ableton/FL/whatever directly.
* The templates need to be compatible with more versions of the Ableton (esp, drums not always showing up). Should get a Live demo version, all others should be compatible back to this.
* Error catching
* Low prio: velocity control, Greg R wanted sequencing (but I'm not sure we'd really do this)

## Test 5: John + Harrison
* After Test 4 went a little off the rails, Test 5 was actually really great

### Observing Behavior:
* Still some UI error trouble, but when users were principally focused on making music instead of seeking out edge cases, the application ran for long enough to get some good musical results
  * Harrison recorded his whole session and we have a lot of good audio from this one
* Overall it was just really cool to see two talented Ableton users playing with TBD. They got to making music really fast with minimal setup difficulty, worked well together, and were making legitimately interesting music (given the timeframe)
* It was surprising, but interesting (and I think really good), to see Harrison working a lot in Ableton while the sequencer was running. This is the behavior I was hoping for: users get MIDI from TBD, but they really realize the musical idea in their DAW with serious synthesis and effects that online DAWs don't have yet.
  * The downside with this is that while he was working in Ableton he wasn't really working with John
* Both said that they found the interface intuitive/pretty similar to standard DAW features, which is exactly what we were going for.
* John actually said he'd be interested in using the application when we're finished, which was cool
* Dave and I concurrently worked in another room for part of the session just for stress testing

### Bugs:
* Same UI edge cases as above
  * Crashed early once, then we were solid for about 20 minutes
* Bit of lag with lots of instruments/2 sessions at once
* Some jitter in timing with lots of user interaction 

### Additional Features:
* Same questions about how to get changes from one user DAW into another. Still think the best solution for this is something to let people share Ableton/DAW files.
  * Another possible solution, which is really crazy and we don't have time for, would be to look into embedding Xebra.js 
  Max objects that can directly interact with a TBD 2 MfL object.
* Instructions/help
  * Setup (esp MIDI channel and bus management when making a new track)
  * Demo of possible user interactions
* Saving sessions
* Something to suggest of assign "roles" (ex "I'm doing drums, you do the bass")