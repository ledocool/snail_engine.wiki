After a small discussion following systems were considered vital for the engine. Thus these systems are to be implemented: Note that abstraction libraries should be used to part with particular system's fidelities in order to produce code that behaves nicely both on windows and linux.

* **Graphics system**
Purpose of this system would be to encapsulate inconvenient for every day use fairly low-level functions of Vulkan (current selected api) into something more human-friendly. Instead of operating with lines and points you should be able to ask this system to draw a triangle or render a polygon (no matter if on 2d plane or in 3d space).
This system also should have subsystem responsible for creation of window context and keeping it safe.

* **Sound system**
Purpose of sound system would be to ease playback of sound and music. Just as graphics system this must have high-level functions that just play sound at given volume on selected channel. Would be nice if this subsystem could gobble up something beside wav.

* **Input**
Purpose of this one is clear. At any given time it should yield pressed buttons and mouse pointer coordinates. (Gamepad support isn't planned yet, though I know that SDL2 which I'm going to use has it build in.)

* **State manager**
This. Game is a finite state machine. We need to support that by creating a state manager.
http://gamedevgeek.com/tutorials/managing-game-states-in-c/

* **Event pipeline**
We'd need a way to connect this systems. Main idea is that events have buffering which works when all the systems are running in different threads. If they are not, event manager would work as fancy callback.

Managers
* **Graphics manager**
A manager that would allocate space for sprites and graphics. It should keep info on all allocated graphics and destroy them once no longer needed.

* **Sound manager**
A manager that would allocate space for sound. It would keep info on all sounds and destroy them when no longer needed.

* **General memory manager**
Something that would substitute malloc. It's purpose is to keep memory in check, allocate memory for the game and give chunks of it when requested.