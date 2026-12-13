# Glossary

**Lyrelight**:
The product: a desktop menu-bar app that shows the line being sung over the screen and lights the screen edge in time with the music. "Lyre" (the instrument) stands for the lyrics, and "light" stands for the glow. The product, the repo, packages and the CLI all share the name.
_Avoid_: screen-lyrics (the former repo name)

**Lyric style**:
A named way of showing the line being sung and highlighting its words as they are sung.
_Avoid_: lyric theme, lyrics mode

**Glow style**:
A named pattern of light along the screen edge, together with what drives it: the beat, the loudness, or time alone.
_Avoid_: glow theme, edge effect

**Scene preset**:
A named pairing of one lyric style and one glow style that the user can pick in one step.
_Avoid_: scene, combo, theme

**Lyrics provider**:
A source the app asks for the lyrics of the playing track. LRCLIB is on by default; Spotify and Apple Music are opt-in and need the user to sign in.
_Avoid_: lyrics source, backend

**Needs sign-in**:
The state of a lyrics provider whose saved sign-in no longer works, so the user must sign in again before it is used.
_Avoid_: expired, logged out

**Unavailable**:
The state of a lyrics provider that cannot answer for now for a reason other than sign-in; the app retries it on its own.
_Avoid_: down, broken
