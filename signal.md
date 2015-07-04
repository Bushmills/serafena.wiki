mostly meant to provide an interface for a local "signal" script, which wants to take advantages of @group addressing or be ignorant of serafena installation specifics, like port.
The local script can then signal to localhost (no network needed) to signal to remote host (local script may not know/want to know how, but serafena knows)
