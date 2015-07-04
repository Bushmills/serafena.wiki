mostly meant to provide an interface for a local "signal" script, which wants to take advantage of @group addressing or to be ignorant of serafena installation specifics, like port.
The local script can then signal to localhost (no network needed) to signal to remote host (local script may not know/want to know how, but serafena knows)  
services don't need this - they can signal; they don't need to signal their intention to signal.
